---
x-title: Aliyun OpenAPI 속도 제한(rate limit) — 기본 100 QPS와 Throttling 오류 코드
x-desc: Aliyun OpenAPI의 사용자별 기본 100 QPS 속도 제한, 제품별 더 낮은 제한(ECS/RAM/CDN), RFC 6585를 따르지 않는 오류 코드 `Throttling.User / Throttling.Api / Throttling.CloudBox`, 클라이언트 구현 참고 사항.
x-sidebar: Aliyun 속도 제한
x-keywords: aliyun, ratelimit, 속도 제한, qps, openapi, throttling, 오류 코드, ecs, ram, cdn
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Aliyun OpenAPI 속도 제한'
      inLanguage: 'ko'
      about: 'Aliyun OpenAPI 제품별 속도 제한과 오류 코드'
---

# Aliyun OpenAPI 속도 제한(rate limit)

Aliyun의 속도 제한 방식은 Cloudflare, GitHub와 한 가지 중요한 점에서 다릅니다. **표준 RFC 6585 `Retry-After` 헤더가 없습니다**. Aliyun은 자체 오류 코드 체계로 어느 계층의 속도 제한에 걸렸는지 구분하므로, 클라이언트는 응답 본문을 파싱해 계층별로 처리해야 합니다.

## 기본 전역 제한

| 필드 | 값 | 범위 |
| --- | --- | --- |
| 기본 QPS | **100** | 사용자별, API별 |
| 기간 | 1초 | 슬라이딩 |

대부분의 OpenAPI 엔드포인트가 이 기본값을 따릅니다. 하지만 **일부 API는 더 낮은 개별 제한을 공개하므로** "100 QPS가 어디에나 적용된다"고 가정해서는 안 됩니다.

## 제품별 제한 (CI 검증 대기)

| 제품 / API | 기본 제한 | 비고 |
| --- | --- | --- |
| ECS `CreateInstance` | 60 / 분 | 생성 계열 작업은 대체로 더 낮음 |
| ECS `RunCommand` | 더 낮음 | 명령 실행에는 추가 관리 정책 적용 |
| RAM (사용자 / 그룹) | 다양함 | RAM은 대개 자체 할당량 보유 |
| CDN refresh / prefetch | 도메인당 100 / 일 | 쓰기 작업에는 일일 상한 있음 |

> ⚠️ 위 수치는 모두 `verified: false`로 표시되어 있습니다. 게시 전에 CI 스크레이퍼가 각 제품의 공식 문서를 가져와 교차 확인해야 합니다. **연동을 출시하기 전에 반드시 실제 제품 페이지에서 확인하십시오.**

## 오류 코드 체계 (RFC 6585 아님)

Aliyun OpenAPI는 속도 제한에 HTTP 429를 반환하지 않습니다. 제한이 발동하면 `HTTP 400` 또는 `HTTP 403`을 반환하고, 응답 본문의 `Code` 필드로 어느 계층에 걸렸는지 알려 줍니다.

```json
{
  "RequestId": "...",
  "HostId": "...",
  "Code": "Throttling.User",
  "Message": "..."
}
```

`Code` 값은 다음 세 가지입니다.

| Code | 발동 조건 |
| --- | --- |
| `Throttling.User` | 사용자별 속도 제한 도달 |
| `Throttling.Api` | API 전역 속도 제한 도달 (다른 테넌트들도 한도까지 호출 중) |
| `Throttling.CloudBox` | 인스턴스별 / 리전별 속도 제한 도달 |

**핵심 함정**: 클라이언트는 HTTP 상태만으로 재시도 여부를 결정할 수 없으며, 본문의 `Code` 필드를 파싱해야 합니다.

## 클라이언트 구현 참고 사항

```python
import time
import json
import requests

def call_aliyun(action, params, ak, sk):
    for attempt in range(5):
        response = requests.post(
            f"https://{params.pop('product')}.aliyuncs.com",
            params={"Action": action, **params}
        )
        body = response.json()
        code = body.get("Code", "")
        if not code.startswith("Throttling"):
            return body
        if code == "Throttling.User":
            time.sleep(1 + attempt)
        elif code == "Throttling.Api":
            time.sleep(5 + attempt * 2)
        elif code == "Throttling.CloudBox":
            time.sleep(60)
        else:
            raise RuntimeError(f"unexpected throttling: {code}")
    raise RuntimeError("rate limited after 5 tries")
```

주의할 점 세 가지:

1. **`Code` 필드로 분기하십시오.** `Throttling.User`(사용자 수준)는 1초면 회복되고, `Throttling.Api`(API 수준)는 더 오래 걸리며, `Throttling.CloudBox`(리소스 수준)는 수십 초가 필요할 수 있습니다.
2. **제품 기본값과 실제 제한을 구분하십시오.** 100 QPS는 기본값이지만 특정 제품(ECS Create, RDS, SLB)에는 더 낮은 전용 제한이 있습니다. `data/aliyun.yaml`에 제품별 실제 값을 관리하십시오.
3. **`Retry-After`에 의존하지 마십시오.** Aliyun은 이 헤더를 보내지 않으며, `Code` 필드를 파싱하는 것이 신뢰할 수 있는 유일한 방법입니다.

## Cloudflare / GitHub와의 주요 차이

| 필드 | Cloudflare | GitHub | Aliyun |
| --- | --- | --- | --- |
| HTTP 상태 코드 | 429 | 429 | 400 / 403 |
| 오류 상세 | `Retry-After` 헤더 | `X-RateLimit-*` 헤더 | 본문의 `Code` 필드 |
| 제품 공통 균일 할당량? | 예 (5분당 1200회) | 일부 (core 5000, search 30) | 아니요 (제품별) |

## 참고 링크

- ECS API 속도 제한: <https://help.aliyun.com/document_detail/25485.html>
- OpenAPI 일반 제한: 각 제품의 "사용 제한" 섹션 참고
- RAM API 제한: RAM 제품 문서 참고

구체적인 수치는 CI 스크레이퍼가 `data/aliyun.yaml`에 기록해야 합니다.

## 출처

- OpenAPI 속도 제한 일반 문서:
  <https://help.aliyun.com/document_detail/146726.html>
- ECS API 속도 제한:
  <https://help.aliyun.com/document_detail/25485.html>
- RAM API 제한: RAM 제품 문서 색인 참고
  <https://help.aliyun.com/product/28625.html>
- CDN refresh / prefetch 제한:
  <https://help.aliyun.com/document_detail/27256.html>
- 오류 코드 레퍼런스 (`Throttling.*`):
  <https://help.aliyun.com/document_detail/315526.html>
