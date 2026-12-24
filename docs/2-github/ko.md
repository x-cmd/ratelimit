---
x-title: GitHub 속도 제한(rate limit) — token당 시간당 5000회 + 2차 휴리스틱 + 5가지 다운로드 방법
x-desc: "GitHub의 5가지 속도 제한: 인증된 REST token당 시간당 5000회 / Search 분당 30회 / Actions 저장소당 시간당 1000회 / GITHUB_TOKEN 저장소당 시간당 1000회 / 2차 휴리스틱. 제한에 걸렸을 때 쓸 수 있는 5가지 대체 다운로드 방법: Releases API / HTML / archive / raw / CDN(Releases API만 API 할당량에 포함)."
x-sidebar: GitHub 속도 제한
x-keywords: github, rate limit, ratelimit, 속도 제한, api 할당량, rest api, graphql, actions, secondary rate limit, x-ratelimit, pat, github app, releases api, codeload, raw.githubusercontent.com, jsdelivr
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'GitHub 속도 제한'
      inLanguage: 'ko'
      about: 'REST, GraphQL, Search, Actions, 2차 제한을 아우르는 GitHub API 속도 제한'
---

# GitHub 속도 제한(rate limit) — 빠른 참조 (5가지 제한 + 5가지 다운로드 방법)

---

## 1. 5가지 속도 제한 한눈에 보기

| 제한 | 인증 | 상한 | 기간 |
| --- | --- | --- | --- |
| **Primary REST** | PAT (Personal Access Token) / OAuth / GitHub App | token 또는 installation당 5000 req | 1시간 |
| **Primary REST** | <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> (Actions 자동 token) | 저장소당 1000 req (저장소의 모든 워크플로 실행이 공유) | 1시간 |
| **Primary REST** | 없음 | 소스 IP당 60 req | 1시간 |
| **GraphQL** | PAT / OAuth / GitHub App (중 하나) | token당 5000 point (비용 기반) | 1시간 |
| **Search** | PAT / OAuth / GitHub App (중 하나) | 사용자당 30 req | 1분 |
| **Actions API** | PAT / OAuth / GitHub App (중 하나) | 저장소당 1000 req | 1시간 |
| **Secondary** | — | 휴리스틱 발동 | — |

**단위 설명**(상한 열의 "~당" 부분):
- `token`: token마다 독립된 예산을 가집니다. PAT 3개 = 시간당 5000회의 독립 버킷 3개입니다. **PAT는 GitHub → Settings → Developer settings → Personal access tokens → Generate new token에서 생성하는 token입니다** — 대부분의 스크립트와 curl 호출이 이것을 사용합니다.
- `installation`: GitHub App 설치마다 독립된 예산을 가집니다. GitHub App은 저장소/조직에 설치하는 서드파티 앱입니다(예: Dependabot, CI 통합).
- `repo` (GITHUB_TOKEN): 저장소마다 예산 1개이며, **해당 저장소의 모든 워크플로 실행이 공유합니다** — 폭주하는 워크플로 하나가 나머지를 막아 버립니다.
- `user`, `source IP`: 클라이언트 식별자별로 버킷이 나뉩니다.
- REST, GraphQL, Search, Actions는 4개의 별도 버킷입니다(서로 경쟁하지 않음). `X-RateLimit-Resource` 헤더로 어느 버킷인지 알 수 있습니다.

**제한별 상세 동작 방식**:

- **Primary REST** — PAT / OAuth / GitHub App 사용자 token은 모두 이 버킷을 공유합니다(GitHub App은 installation별로 계산). 기준은 GitHub 계정이 아니라 **token 또는 installation**입니다. PAT 3개 = 독립 예산 3개입니다. GitHub App은 [더 높은 할당량을 요청](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/about-choosing-a-github-app)할 수 있지만, 일반적인 워크플로에는 시간당 5000회로 충분합니다.
- **Primary REST (Actions 자동 token)** — <code v-pre>${{ secrets.GITHUB_TOKEN }}</code>은 GitHub가 워크플로 실행에 자동 발급하는 token입니다. 이것*도* Primary REST 인증이지만 **저장소** 단위로 시간당 1000회 버킷이 적용되므로, 저장소의 모든 워크플로 실행이 같은 풀을 두고 경쟁합니다. CI 한계에 부딪히는 상황과 permissions 예시는 5절을 참고하십시오.

- **GraphQL** — 각 쿼리는 쿼리 내 **비용이 가장 높은 필드**에 따라 1~10 point를 소모합니다.

  ```graphql
  query {
    repository(name: "x-cmd", owner: "x-cmd") {
      issues(first: 10) {       # 1 point
        nodes {
          comments(first: 100)  # 10 points (max)
        }
      }
    }
  }
  ```

  위 쿼리의 비용은 **10 point**입니다(필드 비용의 최댓값). connection 필드와 집계 필드는 단순 필드 조회보다 비용이 큽니다.

  **비용 확인**: 쿼리에 `rateLimit { cost remaining resetAt }` 필드를 추가하십시오.

  **REST와 GraphQL을 섞어 부하를 분산하십시오** — `X-RateLimit-Resource`는 `graphql`(시간당 5000 point)과 `core`(시간당 5000 req)를 **별도 예산**으로 보여 줍니다. 같은 token에 버킷이 두 개이므로 하나만 고를 필요가 없습니다. 실용적인 패턴은 연관된 필드 N개를 한 번에 모을 때는 GraphQL을 쓰고(왕복 횟수가 적고 총비용 상한을 잡기 쉬움), GraphQL 쿼리를 짤 만큼의 가치가 없는 일회성 조회에는 REST를 쓰는 것입니다.

  **집계 기능은 GraphQL이 훨씬 저렴합니다** — 한 화면에 star 수, release 정보, contributor 수, 언어, "최근 30일간 병합된 PR"이 모두 필요하면 REST로는 5번의 호출이 필요합니다(기간 조건을 추가하면 REST search 호출이 8번 이상이 되기도 합니다). GraphQL 쿼리 하나는 같은 데이터를 가져오면서 분당 30회 search와 시간당 5000회 core를 섞어 쓰는 대신 시간당 5000 point 버킷에서 차감됩니다. 실제 사례로, `x repo card`는 search 분당 30회 병목에서 **카드당 HTTP 요청 11회(시간당 약 180장)**였던 것이 graphql 시간당 5000 병목에서 **카드당 HTTP 요청 3회(시간당 약 2500장)**가 되었습니다. search 집계를 `repository(...)` 옆에 별칭을 붙인 GraphQL 루트 수준의 `search(...)` 하나로 옮긴 것만으로 **처리량이 약 14배** 늘었습니다. 자세한 이야기: [`x-bash/repo/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md`](https://github.com/x-bash/repo/blob/main/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md).

- **Search** — 분당 30회이며 별도 버킷입니다. Search는 REST primary보다 훨씬 비용이 큽니다(쿼리마다 인덱싱과 랭킹을 다시 수행). REST primary 할당량은 `/search/*`를 **포함하지 않습니다** — 별도 버킷입니다.

- **Actions API** — 저장소당 시간당 1000회입니다. `/repos/<o>/<r>/actions/*` 아래의 모든 엔드포인트가 이를 공유합니다. Actions를 자주 폴링하는 대시보드 연동은 이 제한에 걸립니다.

- **Secondary** — primary 할당량 위에 얹힌 남용 탐지 계층입니다. 공개된 임계값은 없으며, GitHub는 다음 상황을 감지하면 이를 발동합니다.
  - **버스트 트래픽** — primary 할당량이 넉넉해도 짧은 시간에 요청이 몰리는 경우
  - **동시 요청 누적** — 처리 중인 요청이 동시에 너무 많은 경우
  - **반복 호출** — 몇 초 안에 같은 리소스를 계속 요청하는 경우

  응답은 429 + `Retry-After`이며 **primary 429와 구별할 수 없습니다**. "이것은 secondary입니다"라고 알려 주는 헤더는 없으므로, 나중에 자신의 트래픽 패턴을 확인해야만 어느 버킷이 발동했는지 알 수 있습니다.

---

## 2. 제한에 걸렸다면? 대체 다운로드 방법 5가지

| 방법 | URL | API 할당량에 포함? | 적합한 용도 |
| --- | --- | --- | --- |
| **Releases API** | `api.github.com/...` | ✅ 예 (인증 시 시간당 5000회) | release 목록 조회, asset URL 찾기 |
| **HTML 스크레이핑** | `github.com/.../releases/...` | ⚠️ 예 (문서화되지 않은 UI 제한, IP당 시간당 수백 회 정도) | API가 소진되었을 때의 일회성 대안 |
| **Archive tarball** | `codeload.github.com/.../tar.gz/refs/...` 또는 `github.com/.../archive/.../tar.gz` | ❌ 아니요 (Fastly CDN) | 알고 있는 ref의 저장소 전체 스냅샷 (100 MB 이하) |
| **Raw content** | `raw.githubusercontent.com/...` | ❌ 아니요 (Fastly CDN) | 경로로 단일 파일 가져오기 |
| **jsDelivr CDN 미러** | `cdn.jsdelivr.net/gh/...` (`cdn.statically.io/gh/...` / `gcore.jsdelivr.net/gh/...`도 가능) | ❌ 아니요 (CDN 수준) | **제한에 걸렸거나 GitHub가 느리거나 장애일 때 — 1순위** |

**핵심 전략**: release 목록 조회에 API를 1번 호출하고(할당량에 포함되는 유일한 단계), CDN이나 raw로 다운로드합니다. API 할당량은 1회만 소모되고 다운로드는 무제한입니다.

**1순위 CDN = jsDelivr** — 단순한 raw 미러가 아닙니다. semver(`@1` / `@^1.2`), 파일 결합, npm 패키지, 멀티 CDN 폴백(`gcore.jsdelivr.net`), 월 약 5천만 요청의 무료 티어도 지원합니다. 전체 기능은 FAQ [`jsdelivr-github-capabilities`](#)를 참고하십시오.

```sh
# Step 1: list releases (1 API call)
curl -H "Authorization: Bearer $TOKEN" \
     'https://api.github.com/repos/x-cmd/x-cmd/releases?per_page=100'

# Step 2: download (CDN, no API cost)
curl -L -o release.tar.gz \
     https://github.com/x-cmd/x-cmd/archive/refs/tags/v1.0.0.tar.gz

# Step 3: single file (CDN, no API cost)
curl -L -o README.md \
     https://raw.githubusercontent.com/x-cmd/x-cmd/v1.0.0/README.md
```

---

## 3. 주요 응답 헤더

| 헤더 | 의미 | 포함 시점 |
| --- | --- | --- |
| `X-RateLimit-Limit` | 현재 버킷의 총량 | 모든 응답 |
| `X-RateLimit-Remaining` | 남은 양 | 모든 응답 |
| `X-RateLimit-Reset` | **UNIX epoch 타임스탬프** ("N초 남음"이 아님) | 모든 응답 |
| `X-RateLimit-Used` | 사용량 | 모든 응답 |
| `X-RateLimit-Resource` | 현재 버킷 (`core` / `search` / `graphql` 등) | 모든 응답 |
| `Retry-After` | 정수 초 | 429일 때 |

**함정**: `X-RateLimit-Reset`은 상대값이 아니라 UNIX epoch(예: `1640000000`)입니다. 남은 시간은 `reset - now`로 계산합니다. `Retry-After`는 상대 초가 맞습니다(429에만 포함).

---

## 4. 429 / 403 — 대응 방법

| 발생 원인 | HTTP | 핵심 헤더 | 해결 방법 |
| --- | --- | --- | --- |
| Primary 할당량 도달 | 403 | `X-RateLimit-Remaining: 0` | `X-RateLimit-Reset`까지 대기 |
| Secondary 휴리스틱 발동 | 429 | `Retry-After` | `Retry-After` 준수 + 요청 패턴 변경 |
| Search 할당량 도달 | 403 | `X-RateLimit-Resource: search` | 1분 대기 + 검색 줄이기 |

**참고**: Primary와 Secondary의 429는 똑같아 보이므로 응답만으로는 어느 버킷이 발동했는지 알 수 없습니다.

```python
import time
import requests

def call_github(url, headers, max_retries=5):
    for attempt in range(max_retries):
        r = requests.get(url, headers=headers)
        if r.status_code == 200:
            return r
        if r.status_code == 429:
            # Primary or secondary — both honor Retry-After
            time.sleep(int(r.headers.get("Retry-After", "60")))
            continue
        if r.status_code == 403:
            if r.headers.get("X-RateLimit-Remaining") == "0":
                # Primary quota reached — sleep until reset
                wait = max(int(r.headers["X-RateLimit-Reset"]) - time.time(), 1)
                time.sleep(min(wait, 3600))
                continue
        r.raise_for_status()
    raise RateLimitExceeded()
```

요점:

1. **요청 전에 `X-RateLimit-Remaining`을 확인하십시오**. 0이면 시도하지 말고 리셋까지 대기하십시오.
2. **`Retry-After`를 준수하십시오**. primary와 secondary 모두 이 값을 설정합니다.
3. **token별 예산을 로컬에서 추적하십시오**. `X-RateLimit-Remaining`이 정확한 기준이지만, 이를 읽으려고 요청을 낭비하지 말고 로컬 카운터를 저장해 차감하십시오.
4. **버스트를 피하십시오**. 병렬 요청은 5~10개 이하로 유지하지 않으면 secondary가 발동합니다.
5. **조건부 요청을 사용하십시오**. `If-None-Match` / `If-Modified-Since`로 받는 304는 할당량을 소모하지 않습니다.
6. **가능하면 CDN을 사용하십시오**. 목록은 API로 조회하고(1회 호출), 다운로드는 archive / raw / CDN으로 하십시오(무료).

---

## 5. GITHUB_TOKEN — CI의 벽

<code v-pre>${{ secrets.GITHUB_TOKEN }}</code>은 GitHub Actions가 자동으로 제공하는 token입니다.

- 워크플로 실행마다 자동 생성되며, 실행이 끝나면 폐기됩니다.
- 기본으로 활성화되어 있어 설정이 필요 없습니다.
- **할당량: 저장소당 시간당 1000 req** — 해당 저장소의 모든 Actions API 엔드포인트가 공유합니다.

**선언된 권한**(속도 제한 설정은 아니지만 관련이 있습니다. token의 접근 범위는 허용한 목록 그대로입니다):

```yaml
# .github/workflows/ci.yml
name: ci
on: [push, pull_request]

permissions:
  contents: read        # checkout the repo
  issues: write         # open / comment on issues
  pull-requests: write  # comment / label PRs
  checks: write         # write check runs

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          curl -H "Authorization: Bearer ${{ secrets.GITHUB_TOKEN }}" \
               https://api.github.com/repos/${{ github.repository }}/issues
```

2023년부터 워크플로 수준의 기본 권한은 `contents: read`이며, 그 밖의 권한은 직접 허용해야 합니다. 저장소의 기본 브랜치에서 허용하더라도 token은 `permissions:`에 나열한 범위 밖에는 쓰기 권한을 갖지 않습니다.

**CI 함정**: 같은 저장소에서 동시에 실행되는 워크플로 N개는 모두 GITHUB_TOKEN을 공유하며, **저장소당 시간당 1000회라는 하나의 예산**을 나눠 씁니다. 폭주하는 워크플로 하나(과도한 폴링)가 나머지를 막아 버립니다.

해결 방법:

- **대신 PAT를 사용합니다** — token별 예산으로 워크플로가 격리됩니다.
- **GitHub App installation token을 사용합니다** — installation별로 격리됩니다.
- **동시성 상한 + 조건부 요청** — 위의 4절을 참고하십시오.

---


---

## 출처 — GitHub 블로그 기반

- 2차 속도 제한(대표적인 엔지니어링 글로, primary 할당량, Actions, 계층 간 상호작용도 다룹니다): <https://github.blog/developer-skills/github/how-to-prevent-secondary-rate-limit-issues/>
