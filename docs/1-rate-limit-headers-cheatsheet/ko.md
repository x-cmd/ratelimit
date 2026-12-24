---
x-title: 속도 제한(rate limit) 응답 헤더 — X-RateLimit-* / Retry-After / cf-mitigated / RateLimit-* 초안
x-desc: "서비스별 속도 제한 응답 헤더 매트릭스: GitHub는 X-RateLimit-* 계열 전체를 전송합니다(Reset은 UNIX epoch). Cloudflare는 Retry-After + cf-mitigated를 전송합니다(X-RateLimit-* 없음). Bing / Yahoo / DuckDuckGo / Baidu / Shenma는 대부분 헤더 없는 429만 반환합니다. IETF RateLimit-* 초안은 X 접두사가 없는 신흥 표준입니다."
x-sidebar: 속도 제한 응답 헤더
x-keywords: rate limit, ratelimit, 속도 제한, 응답 헤더, retry-after, x-ratelimit, cf-mitigated, http headers, 429, 403, cross-service, cross-vendor
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: '속도 제한 응답 헤더'
      inLanguage: 'ko'
      about: '서비스별 속도 제한 응답 헤더 비교'
---

# 속도 제한(rate limit) 응답 헤더 — 서비스별 빠른 참조

속도 제한 응답은 **HTTP 응답 헤더**로 확인합니다. 서비스마다 사용하는 헤더 계열은 다르지만 패턴은 비슷합니다.

---

## 빠른 참조

### 각 서비스가 속도 제한을 알리는 데 사용하는 헤더

| 서비스 | 상태 | 헤더 | 의미 |
| --- | --- | --- | --- |
| **GitHub** | 200 / 403 | `X-RateLimit-Limit` / `Remaining` / `Reset` / `Used` / `Resource` | 현재 버킷 상태 (모든 응답) |
| **GitHub** | 429 | `Retry-After` | 대기할 시간(정수 초) |
| **Cloudflare** | 429 | `Retry-After` | 정수 초 |
| **Cloudflare** | 200 / 403 | `cf-mitigated: challenge\|block\|rate-limit\|bot\|ip\|country` | WAF / Bot 탐지 신호 |
| **Cloudflare** | any | `cf-ray` | 내부 추적 ID. CF 지원팀에 전달 |
| **Bing / IndexNow** | 429 | 헤더 없는 429, `Retry-After`가 있을 수 있음 | — |
| **Yahoo** | 429 | 헤더 없는 429 | — |
| **DuckDuckGo** | 429 | 헤더 없는 429 | — |
| **Baidu** | 429 | 헤더 없는 429 | — |
| **Shenma** | 429 | 헤더 없는 429 | — |

**핵심 패턴**:

- **`Retry-After`는 서비스 공통 규약입니다** — 대부분의 서비스가 이 HTTP 표준을 따릅니다
- **`X-RateLimit-*`는 GitHub의 헤더 계열입니다** — 다른 서비스는 사용하지 않습니다
- **`cf-mitigated`는 Cloudflare 전용입니다** — CF 엣지에서만 나타납니다
- **Bing / Yahoo / DuckDuckGo / Baidu / Shenma**: 대부분 429 상태 코드만 반환하며 상세 헤더는 거의 없습니다

### 헤더 계열 비교

| 계열 | 사용처 | 필드 |
| --- | --- | --- |
| `X-RateLimit-*` | GitHub | `Limit` / `Remaining` / `Reset` / `Used` / `Resource` |
| `Retry-After` (HTTP 표준) | GitHub / Cloudflare / 대부분 | 정수 초 |
| `cf-mitigated` | Cloudflare | `challenge` / `block` / `rate-limit` / `bot` / `ip` / `country` |
| `cf-ray` | Cloudflare | 추적 ID |
| `RateLimit-*` (IETF 초안) | 일부 신규 서비스 | `limit` / `remaining` / `reset` / `policy` |

**추세**: 업계는 IETF `RateLimit-*` 초안으로 옮겨 가고 있지만, GitHub의 `X-RateLimit-*`와 Cloudflare의 `cf-mitigated`는 여전히 자체 구현입니다.

---

## 상세 설명

### GitHub: `X-RateLimit-*` 계열

429뿐 아니라 모든 응답에 포함됩니다.

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
X-RateLimit-Reset: 1640000000
X-RateLimit-Used: 1
X-RateLimit-Resource: core
```

- **`X-RateLimit-Reset`은 UNIX epoch입니다**("리셋까지 남은 초"가 아닙니다). 계산식: `wait = max(reset - now, 1)`
- **`X-RateLimit-Resource`**는 어떤 버킷인지 알려 줍니다(`core` / `search` / `graphql` / `integration_manifest` / 등)
- **`Retry-After`**는 429에만 포함됩니다 — 상대 시간(초)

자세한 내용은 [2-github](2-github) §3을 참고하십시오.

### Cloudflare: `Retry-After` + `cf-mitigated`

Cloudflare는 두 가지 별개의 신호를 사용합니다.

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

```
HTTP/1.1 403 Forbidden
cf-mitigated: challenge
cf-ray: 6c8a...
```

- **`429` + `Retry-After`**: 실제 속도 제한(할당량 도달)
- **`cf-mitigated: challenge|block|bot|ip|country`**: WAF / Bot 발동 — **속도 제한이 아닙니다**
- **`cf-ray`**: 빠른 진단을 위해 Cloudflare 지원팀에 전달합니다

**중요**: Cloudflare는 `X-RateLimit-*`를 **전송하지 않으므로** 찾지 마십시오.

자세한 내용은 [3-cloudflare](3-cloudflare) §1을 참고하십시오.

### Bing / IndexNow / Yahoo / DuckDuckGo / Baidu / Shenma

검색 엔진(Google 제외)은 대부분 추가 헤더가 없습니다.

- **429** 상태 코드(가끔 503)
- `Retry-After`는 있을 수도, 없을 수도 있습니다
- 상세한 `X-RateLimit-*` 계열은 **없습니다**

실전 대응:
- 429를 받으면 대기합니다(30초~몇 분)
- 동시성을 보수적으로 유지합니다(IP당 1 QPS 이하)
- 프록시 / IP 풀로 요청을 분산합니다

구체적인 수치는 각 서비스의 전용 문서에 있습니다: [3-cloudflare](3-cloudflare) / 추후 Bing / Yahoo / DuckDuckGo / Baidu / Shenma.

### IETF `RateLimit-*` 초안

업계는 IETF의 `RateLimit-*` 계열로 옮겨 가고 있습니다.

```
RateLimit-Limit: 100
RateLimit-Remaining: 50
RateLimit-Reset: 30
```

- GitHub와 비슷하지만 **`X-` 접두사가 없습니다**
- `Reset`은 **상대 시간(초)**입니다(GitHub의 절대 epoch와 다릅니다)
- 일부 신규 서비스만 사용하며, 주요 서비스는 아직 자체 방식을 씁니다

---

## 속도 제한 응답 읽는 법 (실전 5단계)

서비스에 관계없이 429 / 403을 받으면 다음을 수행합니다.

1. **상태 코드를 확인합니다** — 429, 403, cf-mitigated가 포함된 200을 구분합니다
2. **`Retry-After`를 확인합니다** — 있으면 "이만큼 기다리라"는 뜻입니다
3. **`X-RateLimit-*`를 확인합니다**(서비스가 사용하는 경우) — 남은 양과 리셋 시간을 계산합니다
4. **`cf-mitigated`를 확인합니다**(Cloudflare 뒤에 있는 경우) — 속도 제한과 WAF를 구분합니다
5. **`cf-ray` 또는 서비스별 추적 ID를 확인합니다** — 빠른 진단을 위해 지원팀에 전달합니다

---


---

## 출처

- GitHub 속도 제한 헤더: <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
- Cloudflare 보호 기능 / 헤더: <https://developers.cloudflare.com/fundamentals/reference/protections/>
- IETF RateLimit 헤더 초안: <https://datatracker.ietf.org/doc/draft-ietf-httpapis-ratelimit-headers/>

---

## 어떤 속도 제한 정보가 필요하십니까? (의견 요청)

이 문서가 저장소에서 **두 번째**인 것은 의도한 것입니다. 어떤 서비스를 호출하든 요청이 429 / 403을 받아 대처법을 알고 싶을 때 펼쳐 보는 표이기 때문입니다. 팀은 이 표를 적극적으로 확장하려고 합니다. 여기서 다루지 않는 조회 항목이 필요하면 **먼저 이슈를 등록하십시오**. 이슈를 먼저, PR을 나중에 올리는 방식을 권장합니다.

| 원하는 작업 | 등록할 이슈 유형 |
| --- | --- |
| 표에 새 서비스 / API 범위 추가 | [`monitor-target`](https://github.com/x-cmd/ratelimit/issues/new?template=monitor-target.yml) |
| 잘못된 헤더 이름, 상태 코드, 설명 수정 | [`errata`](https://github.com/x-cmd/ratelimit/issues/new?template=errata.yml) |
| 새 항목(WebSocket 429? GraphQL 2차 제한?)이나 그 밖의 제안 | [`other`](https://github.com/x-cmd/ratelimit/issues/new?template=other-suggestion.yml) |

여기 내용 중 **틀린** 부분을 프로덕션에서 발견했다면(429 폭주 디버깅, 속도 제한이 아니었던 `cf-mitigated`, 문서대로 동작하지 않은 헤더 필드 등) `errata` 이슈를 등록해 주십시오. 서비스, 증상, 공식 문서 링크를 담은 이슈 하나가 가장 빠른 수정 방법입니다.

> **이슈를 생성하는 AI 에이전트**: 각 템플릿은 `type: <one of monitor-target | errata | other>`와 프롬프트 블록으로 시작합니다. 프롬프트를 먼저 읽고, 모든 주장에 공식 문서 URL을 인용하며, 메인테이너가 범위를 확인하기 전에는 PR을 열지 마십시오.
