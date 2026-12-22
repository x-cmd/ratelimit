---
x-title: Cloudflare 속도 제한(rate limit) — token당 5분에 1200회 + 상태 코드 × cf-mitigated 매트릭스
x-desc: "Cloudflare 속도 제한: REST API token당 5분에 1200회 + 제품별 HTTP 상한(Workers/KV/R2/D1). (상태 코드, cf-mitigated 헤더) 조합 읽는 법: 429 + Retry-After = 속도 제한, 403 + cf-mitigated = WAF / Bot 차단."
x-sidebar: Cloudflare 속도 제한
x-keywords: cloudflare, rate limit, ratelimit, 속도 제한, qps, api 할당량, workers, free tier, cf-mitigated, retry-after, 429, 403
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Cloudflare 속도 제한'
      inLanguage: 'ko'
      about: 'Cloudflare API 및 제품별 속도 제한'
---

# Cloudflare 속도 제한(rate limit) — 빠른 참조 (상태 코드 + cf-mitigated)

---

## 1. REST API 할당량

| 요금제 | 할당량 |
| --- | --- |
| Free | 5분당 1200 req / API token |
| Pro | 5분당 1200 req / API token |
| Business | 5분당 1200 req / API token |
| Enterprise | 맞춤 설정 |

**단위는 Cloudflare 계정이 아니라 API token입니다**:

- **API token**은 [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)에서 생성하며, 대부분의 스크립트와 curl 호출이 이것을 사용합니다. token마다 범위를 지정하고(예: "이 token은 DNS 읽기 전용, 저 token은 Workers 쓰기"), 개별적으로 폐기하거나 읽기 전용으로 만들 수 있습니다.
- token 1개 = 독립 할당량 1개입니다. token 2개 = 할당량 풀 2개입니다.
- CI 작업마다 별도의 token을 부여하면 폭주하는 작업 하나가 전체를 마비시키지 않습니다.
- Global API Key(레거시, 2024년 이전 연동)는 하나의 공유 키입니다. 레거시 CI가 429를 받는 이유가 바로 이것입니다.

출처: [developers.cloudflare.com/fundamentals/api/reference/limits/](https://developers.cloudflare.com/fundamentals/api/reference/limits/)

---

## 2. 제품별 HTTP 상한 (REST API 할당량과 별개)

| 제품 | Free | Pro | Business |
| --- | --- | --- | --- |
| HTTP 요청 / zone / 일 | 100K | 10M / 월 | 100M / 월 |
| Workers 요청 / 일 | 100K | 1M / 월 | 20M / 월 |
| Pages 요청 | 무제한 (대역폭 상한) | 무제한 (대역폭 상한) | 무제한 (대역폭 상한) |
| KV 읽기 / 일 | 100K | 10M | 100M |
| KV 쓰기 / 일 | 1K | 1M | 10M |
| KV 삭제 / 일 | 1K | 1M | 10M |
| R2 작업 / 월 | 10M (Class A) | 50M | 맞춤 설정 |
| D1 읽기 / 일 | 5M | 5B rows / 월 | 맞춤 설정 |

Workers / KV / R2 / D1은 제품별 카운터이며 REST API 할당량과 **별개**입니다. Workers를 소진해도 API 할당량에는 영향이 없습니다. Enterprise는 모두 맞춤 설정이므로 영업팀에 문의하십시오.

출처: [Workers](https://developers.cloudflare.com/workers/platform/limits/) · [KV](https://developers.cloudflare.com/kv/platform/limits/) · [R2](https://developers.cloudflare.com/r2/platform/limits/) · [D1](https://developers.cloudflare.com/d1/platform/limits/)

---

## 3. 주요 응답 헤더

| 헤더 | 의미 | 포함 시점 |
| --- | --- | --- |
| `Retry-After` | 정수 초. 재시도 전에 이 시간만큼 대기 | 429일 때 |
| `cf-mitigated` | 5절 참고 | 각종 WAF / 할당량 상황 |
| `cf-ray` | CF 내부 추적 ID. CF 지원팀에 문의할 때 전달 | 모든 오류 |
| `cf-cache-status` | 캐시 적중 / 미적중 | 모든 응답 |

Cloudflare는 GitHub처럼 `X-RateLimit-*` / `X-RateLimit-Reset`을 보내지 **않습니다**. **429 + `Retry-After`가 신뢰할 수 있는 유일한 속도 제한 신호입니다**.

서비스 간 비교는 [1-rate-limit-headers-cheatsheet](1-rate-limit-headers-cheatsheet) §1을 참고하십시오.

---

## 4. 클라이언트 처리

```python
import time
import random

def call_cloudflare(url, token, max_retries=5):
    for attempt in range(max_retries):
        r = requests.get(url, headers={"Authorization": f"Bearer {token}"})

        if r.status_code == 429:
            # Rate limit — honor Retry-After, back off
            wait = int(r.headers.get("Retry-After", "60"))
            time.sleep(wait + random.uniform(0, 5))
            continue

        if "cf-mitigated" in r.headers:
            # WAF / Bot — don't auto-retry; change pattern or IP
            raise AbuseDetected(r.headers["cf-mitigated"])

        return r

    raise RateLimitExceeded()
```

요점:

1. **`429`: `Retry-After`를 엄격히 준수하십시오** — 그 시간 전에는 재시도하지 마십시오.
2. **`cf-mitigated`가 있으면 자동 재시도하지 마십시오** — WAF는 패턴을 매칭하므로 같은 패턴은 똑같이 차단됩니다.
3. **`429`: jitter를 넣은 지수 백오프** — thundering herd를 방지합니다.
4. **여러 token으로 CI 격리** — token마다 독립된 할당량 풀을 가집니다.
5. **`cf-mitigated` 비율을 모니터링하십시오** — 급증하면 할당량 문제가 아니라 클라이언트 패턴이나 IP 평판이 바뀐 것입니다.

---

## 5. status × cf-mitigated — 응답 읽는 법

| HTTP 상태 | `cf-mitigated` | 의미 | 해결 방법 |
| --- | --- | --- | --- |
| `429` | (없음) | **REST API 할당량** (token당 5분에 1200회) | 속도 줄이기 + `Retry-After` |
| `429` | `rate-limit` | **zone 수준 속도 제한 규칙** | 속도 줄이기 + `Retry-After` |
| `403` | `challenge` | **WAF 챌린지** | 챌린지 해결 / 패턴 변경 |
| `403` | `block` | **WAF 직접 차단** | 요청 주기 + UA / IP 변경 |
| `403` | `bot` | **Bot Management 발동** | `block`과 동일 |
| `403` | `ip` | **IP 기반 규칙** | IP 교체 |
| `403` | `country` | **국가 기반 규칙** | IP 교체 |
| `200` | `challenge` | **JS 챌린지 페이지** (HTML) | 헤드리스 브라우저에서 JS 실행 |

**각 응답의 의미**:

- **`429` + (없음)** — 실제 REST API 할당량에 도달했습니다. 자세한 해결 방법은 4절에 있습니다.
- **`429` + `rate-limit`** — 계정 할당량이 아니라 zone 수준의 속도 제한 규칙입니다.
- **`403` + `challenge`** — WAF 챌린지(CAPTCHA / JS)입니다. 해결하거나 클라이언트 패턴을 바꾸십시오.
- **`403` + `block`** — WAF 직접 차단이며 복구 경로가 없습니다. 반드시 패턴이나 IP를 바꿔야 합니다.
- **`403` + `bot`** — Bot Management(Cloudflare의 안티봇 제품으로 WAF보다 공격적)가 발동했습니다(Enterprise / Super Bot Fight Mode 필요).
- **`403` + `ip` / `country`** — IP / 국가 규칙이 발동했습니다. IP / egress를 교체하십시오.
- **`200` + `challenge`** — Bot Management의 JS 챌린지 페이지(JS가 내장된 HTML)입니다. 헤드리스 브라우저는 실행할 수 있지만 `curl` / `requests`는 실행할 수 없습니다.

**Cloudflare가 차단하는 이유**: Cloudflare가 특정 사용자를 괴롭히려는 것이 아닙니다. **Cloudflare는 의심스러운 트래픽으로부터 자사 고객(Cloudflare를 사용하는 웹사이트)을 보호합니다.** 웹사이트 고객은 자신의 사이트가 "실제 사람에게만" 서비스되도록 하려고 비용을 지불합니다. WAF / Bot Management는 그 가치를 지킵니다. 호출하는 클라이언트인 여러분이 차단되는 것은 클라이언트 패턴이 Cloudflare가 웹사이트 고객을 위해 설정한 보호 계층을 건드렸기 때문입니다. 이를 이해하면 "속도를 줄이고 + UA를 바꾸고 + IP를 바꾸는 것"은 우회책이 아니라 Cloudflare가 유도하도록 시스템을 설계한 행동임을 알 수 있습니다.

**발동 조건**(휴리스틱이며, CF는 정확한 임계값을 공개하지 않습니다):

- **User-Agent** — `python-requests/2.31.0`, `curl/8.4.0` 등은 그대로 드러나는 신호입니다. 실제 브라우저는 `Mozilla/5.0 ...`을 보냅니다.
- **요청 주기** — 사람 같은 jitter 없이 정확히 1초 간격인 경우.
- **IP당 QPS** — 같은 엔드포인트에 높은 QPS가 지속되는 경우.
- **헤드리스 브라우저 핑거프린트** — 누락된 플러그인, 누락된 글꼴, 비정상적인 canvas / WebGL.
- **IP 평판** — 데이터센터 IP, Tor 출구 노드, 이력이 나쁜 주거용 프록시.

**`challenge`와 `block`의 차이**:

- **`challenge`** — Cloudflare가 CAPTCHA나 JS 챌린지를 제시합니다. **해결하면 보통 계속 진행할 수 있습니다.**
- **`block`** — Cloudflare가 바로 차단하며 복구 경로가 없습니다. **반드시 클라이언트 패턴이나 IP를 바꿔야 합니다.**

**JS 챌린지 페이지**: Cloudflare는 겉보기에는 정상이지만 JS 챌린지가 내장된 HTML을 `200 OK`로 반환합니다. 클라이언트는 JS를 실행해 쿠키(`cf_clearance`)를 계산해야 이후 요청이 통과됩니다. 헤드리스 브라우저(puppeteer / playwright)는 JS 엔진이 내장되어 있어 실행할 수 있습니다. `curl` / `requests`는 JS 엔진이 없어 기본적으로 실행할 수 없습니다. `cloudscraper` / `undetected-chromedriver`를 사용하거나 포기하십시오.

---
