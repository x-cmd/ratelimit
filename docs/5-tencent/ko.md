---
x-title: Tencent Cloud API 3.0 속도 제한(rate limit) — 기본 20 QPS와 X-RateLimit-* 헤더
x-desc: Tencent Cloud API 3.0의 사용자별 기본 20 QPS, `X-RateLimit-Limit / Remaining / Window` 헤더(중국 클라우드 업체 중 IETF `RateLimit-*` 초안에 가장 가까움), 프로그래밍 방식으로 할당량을 조회하는 `DescribeApiRateLimit`.
x-sidebar: Tencent Cloud 속도 제한
x-keywords: tencent, ratelimit, 속도 제한, qps, cloud api 3.0, x-ratelimit-limit, x-ratelimit-remaining, describleapiratelimit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Tencent Cloud API 3.0 속도 제한'
      inLanguage: 'ko'
      about: 'Tencent Cloud API 3.0 속도 제한과 응답 헤더'
---

# Tencent Cloud API 3.0 속도 제한(rate limit)

Tencent Cloud의 Cloud API 3.0은 "기본 20 QPS + 표준 `X-RateLimit-*` 헤더" 방식을 따릅니다. 중국 클라우드 업체 중에서 **IETF `RateLimit-*` 초안에 가장 가까운 방식**입니다. 클라이언트 코드는 Aliyun보다 깔끔하고, Cloudflare보다 표준화되어 있습니다.

## 기본 전역 제한

| 필드 | 값 | 범위 |
| --- | --- | --- |
| 기본 QPS | **20** | 사용자별, API별 |
| 기간 | 1초 | 슬라이딩 |
| 계정 수준 합계 | 1,000 QPS | 모든 API 합산 (일반적) |

20 QPS는 Aliyun의 100 QPS보다 빡빡합니다. **기본 가정은 20이어야 하며**, 100이나 200 같은 낙관적인 값을 가정해서는 안 됩니다.

## 제품별 제한 (CI 검증 대기)

| 제품 | 기본 제한 | 비고 |
| --- | --- | --- |
| CVM (Cloud Virtual Machine) | 보통 50–100 QPS | 인스턴스 / 리전에 따라 다름 |
| CDB (Cloud Database) | 보통 50 QPS | 쓰기 작업은 더 낮음 |
| COS (Object Storage) | 더 높음 | 별도의 SDK 경로 |
| CDN | 엔드포인트에 따라 다름 | refresh / prefetch에는 일일 상한 있음 |
| VPC | 보통 50 QPS | |

구체적인 수치는 `data/tencent.yaml`을 `DescribeApiRateLimit`과 대조해 검증해야 합니다.

## 응답 헤더 (IETF `RateLimit-*` 초안에 가장 가까움)

Tencent Cloud API는 대부분의 엔드포인트에서 다음을 반환합니다.

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 18
X-RateLimit-Window: 1
Retry-After: 1
```

- `X-RateLimit-Limit` — 현재 기간의 상한 (20)
- `X-RateLimit-Remaining` — 기간 내 남은 호출 수
- `X-RateLimit-Window` — 기간 길이(초)
- `Retry-After` — 백오프 시간(초), 429에만 포함

이름은 RFC 9745의 `RateLimit-Limit / Remaining / Reset`과 거의 같고 `X-` 접두사만 붙어 있습니다.

## `DescribeApiRateLimit`: 프로그래밍 방식 할당량 조회

Tencent Cloud는 각 API에 대해 **계정의 실제 할당량 설정을 읽을 수 있는** `DescribeApiRateLimit`을 제공합니다. 다음과 같은 경우에 유용합니다.

- 출시 전: 사용할 모든 API를 조회해 실제 제한을 확인합니다(기본값 20이라고 가정하지 않습니다)
- 모니터링: `DescribeApiRateLimit`을 주기적으로 실행해 계정 수준과 API 수준의 할당량을 추적합니다

```sh
tccli cam DescribeApiRateLimit \
  --ApiName "DescribeInstances"
```

응답 예시:

```json
{
  "ApiName": "DescribeInstances",
  "MaxRequestNum": 20,
  "Strategy": "RegionLevel",
  "WindowSeconds": 1
}
```

## 클라이언트 구현 참고 사항

```python
import time
import requests

def call_tencent(url, headers, max_retries=5):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", "1"))
        # Tencent Cloud's Retry-After is integer seconds
        time.sleep(retry_after)
    raise RateLimitExceeded()
```

참고 사항 세 가지:

1. **`Retry-After`는 정수 초이며**, HTTP-date 문자열이 아닙니다.
2. **기간은 1초입니다.** 요청이 한 번 실패하면 보통 1초만 대기해도 충분합니다. Tencent에는 지수 백오프가 필요 없으며, 단순한 대기 + 재시도로 잘 동작합니다.
3. **예산 추적에는 `X-RateLimit-Remaining`을 사용하십시오.** 할당량을 알아보려고 일부러 재시도하지 마십시오. 실패한 요청도 할당량 1단위를 소모합니다.

## Aliyun / Cloudflare / GitHub와의 주요 차이

| 필드 | Cloudflare | GitHub | Aliyun | Tencent |
| --- | --- | --- | --- | --- |
| 기본 QPS | 1200/5min | 5000/hr | 100/sec | **20/sec** |
| HTTP 상태 | 429 | 429 | 400/403 | 429 |
| 오류 상세 | `Retry-After` | `X-RateLimit-*` | `Code` 필드 | `X-RateLimit-*` |
| 헤더 형식 | 자체 방식 | 초안 전체 | 없음 | **초안에 가장 가까움** |

## 참고 링크

- API 속도 제한 일반 문서: <https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>

구체적인 수치는 CI 스크레이퍼가 `data/tencent.yaml`에 기록해야 합니다.

## 출처

- Cloud API 3.0 속도 제한 일반 문서:
  <https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit` API 레퍼런스:
  <https://cloud.tencent.com/document/api/306/7234>
- 제품별 속도 제한(각 제품의 API 문서에서 "API 호출 제한" 또는 "사용 제한"을 확인하십시오. Tencent Cloud 문서에서는 보통 调用限制 / 使用限制로 표기합니다):
  - CVM: <https://cloud.tencent.com/document/product/213>
  - CDB: <https://cloud.tencent.com/document/product/236>
  - COS: <https://cloud.tencent.com/document/product/436>
  - VPC: <https://cloud.tencent.com/document/product/215>
