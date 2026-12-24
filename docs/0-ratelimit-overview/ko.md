---
x-title: x-cmd/ratelimit — 개요
x-desc: Cloudflare, Aliyun, Tencent Cloud, GitHub, Vercel, BandwagonHost의 API 속도 제한(rate limit)과 할당량 상한 레퍼런스입니다. 데이터 활용법, YAML 스키마 읽는 법, 벤더별 문서 구성을 안내합니다. **프로젝트에 종속되지 않으며, 검증 여부를 표시합니다.**
x-sidebar: x-cmd/ratelimit 개요
x-keywords: ratelimit, rate limit, 속도 제한, api 할당량, qps, rpm, x-cmd/ratelimit, 벤더 api, github rate limit, cloudflare rate limit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'x-cmd/ratelimit — 벤더 API 속도 제한'
      inLanguage: 'ko'
      about: '벤더 API 속도 제한 레퍼런스'
---

# x-cmd/ratelimit — 개요

팀에서 가장 많이 사용하는 서비스들의 API 속도 제한(rate limit)과 할당량 상한을 정리한 레퍼런스입니다. 속도 제한이 무엇인지 이미 알고 있고 파라미터만 확인하려는 엔지니어를 위해 만들었습니다. 자세한 내용은 벤더별 문서를 참고하거나, 기계가 읽을 수 있는 버전인 `data/<vendor>.yaml`로 바로 이동하십시오.

이 페이지는 한 장짜리 요약입니다. 아래 문서들은 데이터가 *어떻게* 구조화되어 있는지, 각 벤더의 속도 제한이 *어떤* 모습인지, 클라이언트 코드에서 속도 제한을 *어떻게* 처리하는지(백오프, 헤더 파싱, 폴백 전략)를 더 깊이 다룹니다.

## 이 저장소는 무엇인가

- **엔지니어를 위한 빠른 레퍼런스입니다.** "Cloudflare의 사용자별 API 할당량"이나 "GitHub의 2차 속도 제한 발동 조건"을 찾으러 오셨을 것입니다. 구조화된 데이터는 `data/<vendor>.yaml`에 있고, 벤더별 문서는 `docs/`에 있습니다.
- **업스트림에서 갱신할 수 있습니다.** 각 YAML에는 `verified` 플래그와 `docs_source` URL이 있습니다. 향후 워크플로 작업이 공식 문서를 주기적으로 다시 가져와 YAML과 비교하고, 업스트림 수치가 바뀌면 PR을 생성할 예정입니다.
- **이중 라이선스입니다.** 코드, 문서, 스크립트는 Apache 2.0(`LICENSE`)을 따릅니다. `data/` 아래의 데이터 표는 CC-BY-4.0(`LICENSE-data`)을 따르며, 저작자 표시가 필요하고 상업적 이용이 가능합니다.

## 다루는 벤더

| 벤더 | 범위 | 상태 | 문서 |
| --- | --- | --- | --- |
| **GitHub** | REST + GraphQL + Actions + 2차 제한 + **5가지 다운로드 전략 (release / HTML / archive / raw / CDN)** | 2024-11 검증 | [`2-github`](./2-github.en.md) |
| Cloudflare | REST API + 제품별 HTTP 상한 | 미검증 | [`3-cloudflare`](./3-cloudflare.en.md) |
| 阿里云 (Aliyun) | OpenAPI 제품별 QPS | 미검증 | [`4-aliyun`](./4-aliyun.en.md) |
| 腾讯云 (Tencent Cloud) | Cloud API 3.0 | 미검증 | [`5-tencent`](./5-tencent.en.md) |
| Vercel | Function / Edge + REST API | 미검증 | [`6-vercel`](./6-vercel.en.md) |
| BandwagonHost | VPS 수준 상한 | 미검증 | [`7-bandwagonhost`](./7-bandwagonhost.en.md) |
| 벤더 공통 | HTTP 속도 제한 헤더, 백오프 | 해당 없음 | [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) |

## 활용 방법

### YAML 직접 조회

YAML 데이터가 신뢰할 수 있는 원본(source of truth)입니다.

```sh
# Cloudflare per-user REST API quota
yq '.plans[].api_rate_limit' data/cloudflare.yaml

# GitHub REST authenticated quota
yq '.plans[] | select(.name == "Authenticated via PAT (REST)") | .api_rate_limit' data/github.yaml

# All vendors' header conventions at a glance
yq '.header_conventions' data/*.yaml
```

`yq`는 편리하지만 필수는 아닙니다. YAML은 Python, Ruby 또는 `awk`로도 잘 파싱됩니다.

### 벤더별 문서 상세 분석

각 벤더 문서는 해당 벤더에 특화된 실전 패턴(헤더 의미, 오류 코드 규칙, 주의할 점)을 다룹니다.

- [`2-github`](./2-github.en.md) — REST + GraphQL + Actions + Search + 2차 속도 제한, 헤더 의미.
- [`3-cloudflare`](./3-cloudflare.en.md) — REST 할당량, `cf-mitigated`와 429의 차이.
- [`4-aliyun`](./4-aliyun.en.md) — 오픈 API 사용자별 QPS, `Throttling.*` 오류 코드 체계.
- [`5-tencent`](./5-tencent.en.md) — Cloud API 3.0, `X-RateLimit-*` 헤더, `DescribeApiRateLimit`.
- [`6-vercel`](./6-vercel.en.md) — Function / Edge Function 할당량, REST API 기본 1 RPS, RFC 9745 헤더.
- [`7-bandwagonhost`](./7-bandwagonhost.en.md) — VPS 25번 포트 차단, 대역폭 상한, 연결 제한.
- [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) — 벤더별 HTTP 속도 제한 헤더 규칙과 벤더별 문서 상호 참조.

## 검증 상태

CI 스크레이퍼가 구축되기 전까지 모든 YAML에는 `verified` 플래그가 있습니다. `github.yaml`은 검증되었으며(2024-11), 나머지는 `verified: false` 상태로 첫 스크레이퍼 실행을 기다리고 있습니다. 팀이 직접 교차 확인한 뒤 플래그를 변경합니다.

## 다음에 읽을 문서

- [`RATELIMIT-RESEARCH.md`](../../RATELIMIT-RESEARCH.md) — 작업 노트. 팀이 검증한 항목과 아직 남은 항목이 정리되어 있습니다.
- [`SKILL.md`](../../SKILL.md) — AI 에이전트용 레시피.
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — 새 벤더를 추가하거나 기존 항목을 수정하는 기여 방법.

## 출처

이 문서는 문서 1–7에 각각 나열된 벤더별 출처를 참조합니다. 벤더 공통 표준은 다음과 같습니다.

- IETF RFC 9745 (RateLimit-* 헤더 초안, 2024년 확정):
  <https://datatracker.ietf.org/doc/rfc9745/>
- RFC 6585 (Retry-After의 출처):
  <https://datatracker.ietf.org/doc/html/rfc6585>
