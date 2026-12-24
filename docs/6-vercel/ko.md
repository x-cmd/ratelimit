---
x-title: Vercel 속도 제한(rate limit) — 함수 실행, Edge 할당량, REST API
x-desc: Vercel의 요금제별 function / edge function 할당량(Hobby 월 100 GB-hr, Pro 월 1 TB-hr), REST API 기본 1 RPS, RFC 9745 소문자 `ratelimit-*` 헤더, 함수 실행 제한을 고려한 설계 방법.
x-sidebar: Vercel 속도 제한
x-keywords: vercel, ratelimit, 속도 제한, gb-hr, serverless function, edge function, 대역폭, deployments, rfc 9745
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Vercel 속도 제한'
      inLanguage: 'ko'
      about: 'Vercel 함수, Edge, API 속도 제한'
---

# Vercel 속도 제한(rate limit) — 함수 실행, Edge 할당량, REST API

Vercel은 Cloudflare나 GitHub처럼 API 속도 제한이 중심인 벤더와 형태가 다릅니다. 주요 제약은 **함수 실행 예산**(메모리 × 시간 × 호출 수)과 **대역폭**이며, API 속도 제한은 부차적입니다.

## 요금제별 제품 제한

| 제한 | Hobby (무료) | Pro | Enterprise |
| --- | --- | --- | --- |
| Serverless function 실행 | 100 GB-hr / 월 | 1,000 GB-hr / 월 | 맞춤 설정 |
| Serverless function 타임아웃 (기본값) | 10s | 60s | 900s |
| Edge function 호출 | 500,000 / 월 | 5,000,000 / 월 | 맞춤 설정 |
| Edge function 코드 크기 | 1 MB | 4 MB | 맞춤 설정 |
| 대역폭 (Fast Data Transfer) | 100 GB / 월 | 1 TB / 월 | 맞춤 설정 |
| 빌드 시간(분) | 100 / 월 | 400 / 월 | 맞춤 설정 |
| 배포 (production) | 100 / 일 | 3,000 / 일 | 맞춤 설정 |
| Preview 배포 | 무제한 | 무제한 | 무제한 |

위 수치는 학습 데이터 기준으로 공개된 요금제 제한이므로 `vercel.com/docs/concepts/limits/overview`에서 확인하십시오.

## "GB-hours" 이해하기

Vercel의 실행 할당량은 **GB-hours** 단위로 측정하며, 정의는 다음과 같습니다.

```
GB-hours = (memory in GB) × (execution time in hours)
         × (number of invocations)
```

예: 메모리 1 GB로 설정한 함수를 평균 1초씩 100,000번 실행하는 경우:

```
1 GB × (1 / 3600) hours × 100,000 invocations
= 27.78 GB-hours
```

Hobby 요금제의 100 GB-hours 할당량은 이 워크로드의 약 3.6배를 처리할 수 있습니다. Pro 요금제는 36배입니다.

## Vercel REST API

| 범위 | 기본값 | 단위 |
| --- | --- | --- |
| Vercel REST API | 1 req / sec | token |

대부분의 Vercel REST 엔드포인트가 이 기본값을 공유합니다. 일괄 처리 엔드포인트(`/v13/bulk-deployments` 등)는 대개 더 높은 한도를 허용합니다. API 문서는 `vercel.com/docs/rest-api`에 있습니다.

## Vercel이 보내는 헤더

Vercel의 REST API는 IETF 초안(RFC 9745)에 맞춘 소문자 `RateLimit-*` 헤더 이름을 사용합니다.

```http
ratelimit-limit: 60
ratelimit-remaining: 59
ratelimit-reset: 60
retry-after: 60
```

이 저장소의 벤더 중 가장 깔끔한 헤더 형식입니다. `retry-after`는 초 단위(정수)이고, `ratelimit-*`는 IETF 초안을 정확히 따릅니다.

## 실전 패턴

### 예산에 맞는 메모리와 타임아웃 선택

Hobby(월 100 GB-hr)를 사용하며 월 1M 호출을 예상한다면:

```
Memory × Time_per_invocation × 1M ≤ 100 GB-hours
```

1M 호출과 100 GB-hr의 경우:

```
Memory × Time ≤ 3.6 × 10⁻⁴ GB-hour
         = 1.3 second-GB per invocation

So a 256 MB function with 5s timeout = 1.28 GB-second,
which would exhaust budget at ~78k invocations/month.
A 128 MB function with 2s timeout = 0.256 GB-second, good
for ~390k invocations/month.
```

트레이드오프: 메모리를 낮추면 호출당 비용이 줄지만, 메모리를 많이 쓰는 경로에서 OOM 크래시 위험이 커집니다.

### "Hobby 한도 초과"와 "코드 오류" 구분

Vercel은 다음을 반환합니다.
- 요금제 한도 초과(Hobby의 100 GB-hr)에는 HTTP 402.
- 함수 코드 오류에는 HTTP 500.
- 함수 타임아웃에는 HTTP 504.

이 구분은 필수입니다. 코드 오류 알림은 온콜 담당자를 호출해야 하고, 요금제 한도 초과 알림은 결제 / 그로스 팀에 전달해야 합니다.

### Edge Functions와 Serverless Functions

둘은 **별도의 할당량**입니다. Hobby 프로젝트에는 다음이 제공됩니다.
- Serverless Functions(Node.js / Python / Go / 등) 월 100 GB-hr
- Edge Functions(V8 isolate) 월 500,000회 호출

Edge Functions는 호출당 비용이 저렴하지만 1MB의 엄격한 코드 크기 제한이 있고 런타임 모델이 다릅니다. 요청 시점 미들웨어(인증, 라우팅, A/B 테스트 할당)에는 Edge Functions를, 연산이 많은 경로(이미지 처리, PDF 생성)에는 Serverless Functions를 사용하십시오.

## 이 문서에서 다루지 않는 것

- Vercel의 DDoS 방어(별도 계층).
- 빌드 이미지 캐시 제한.
- 로그 보존 할당량.

이는 다른 주제이므로 Vercel 문서를 참고하십시오.

## 출처

- 제한 개요(function / Edge / 대역폭 / 빌드 / 배포):
  <https://vercel.com/docs/concepts/limits/overview>
- REST API:
  <https://vercel.com/docs/rest-api>
- 요금:
  <https://vercel.com/pricing>
- Vercel Edge Functions 런타임:
  <https://vercel.com/docs/functions/edge-functions>
- Serverless Functions:
  <https://vercel.com/docs/functions/serverless-functions>
