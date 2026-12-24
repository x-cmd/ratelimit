---
x-title: Rate limity GitHuba — 5000/h na token + heurystyka secondary + 5 sposobów pobierania
x-desc: "5 rate limitów GitHuba: uwierzytelnione REST 5000/h na token / Search 30/min / Actions 1000/h na repo / GITHUB_TOKEN 1000/h na repo / heurystyka secondary. 5 alternatywnych sposobów pobierania po wyczerpaniu limitu: Releases API / HTML / archive / raw / CDN (tylko Releases API wlicza się do limitu API)."
x-sidebar: Rate limity GitHuba
x-keywords: github, rate limit, ratelimit, limit api, rest api, graphql, actions, secondary rate limit, x-ratelimit, pat, github app, releases api, codeload, raw.githubusercontent.com, jsdelivr
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limity GitHuba'
      inLanguage: 'pl'
      about: 'Rate limity API GitHuba: REST, GraphQL, Search, Actions i secondary'
---

# Rate limity GitHuba — ściągawka (5 limitów + 5 sposobów pobierania)

---

## 1. 5 rate limitów w skrócie

| Limit | Uwierzytelnienie | Pułap | Okno |
| --- | --- | --- | --- |
| **Primary REST** | PAT (Personal Access Token) / OAuth / GitHub App | 5000 żądań / token lub installation | 1 godz. |
| **Primary REST** | <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> (automatyczny token Actions) | 1000 żądań / repo (wspólne dla wszystkich uruchomień workflow w repo) | 1 godz. |
| **Primary REST** | Brak | 60 żądań / źródłowy IP | 1 godz. |
| **GraphQL** | PAT / OAuth / GitHub App (dowolne) | 5000 punktów / token (według kosztu) | 1 godz. |
| **Search** | PAT / OAuth / GitHub App (dowolne) | 30 żądań / user | 1 min |
| **Actions API** | PAT / OAuth / GitHub App (dowolne) | 1000 żądań / repo | 1 godz. |
| **Secondary** | — | Wyzwalacz heurystyczny | — |

**Objaśnienie jednostek** (część `/ X` w kolumnie z pułapem):
- `token`: każdy token = niezależny budżet. 3 PAT-y = 3 niezależne pule po 5000/h. **PAT generujesz w GitHub → Settings → Developer settings → Personal access tokens → Generate new token** — używa go większość skryptów i wywołań curl.
- `installation`: każda instalacja GitHub App = niezależny budżet. GitHub Apps to aplikacje zewnętrzne instalowane w repo/organizacji (np. Dependabot, integracje CI).
- `repo` (GITHUB_TOKEN): każde repo = 1 budżet, **dzielą go wszystkie uruchomienia workflow w tym repo** — jeden rozpędzony workflow odcina pozostałe.
- `user`, `source IP`: pule według identyfikatora klienta.
- REST, GraphQL, Search i Actions to 4 osobne pule (nie konkurują). Nagłówek `X-RateLimit-Resource` mówi, której dotyczy odpowiedź.

**Szczegółowy mechanizm każdego limitu**:

- **Primary REST** — PAT / OAuth / tokeny użytkownika GitHub App korzystają z tej samej puli (GitHub Apps liczone są per instalacja). Kluczem jest **token lub instalacja**, a nie konto GitHub — 3 PAT-y = 3 niezależne budżety. GitHub Apps mogą [wystąpić o wyższe limity](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/about-choosing-a-github-app), ale 5000/h wystarcza w typowych zastosowaniach.
- **Primary REST (automatyczny token Actions)** — <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> to token, który GitHub automatycznie wydaje uruchomieniom workflow. To *również* uwierzytelnienie Primary REST, ale z pulą per **repo** wynoszącą 1000/h, więc wszystkie uruchomienia workflow w repo konkurują o te same zasoby. Ścianę w CI i przykład uprawnień opisuje sekcja 5.

- **GraphQL** — każde zapytanie kosztuje 1-10 punktów, zależnie od **najdroższego pola** w zapytaniu:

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

  Powyższe zapytanie kosztuje **10 punktów** (maksymalny koszt pola). Pola połączeń i agregacji kosztują więcej niż zwykły odczyt pól.

  **Sprawdzanie kosztu**: dodaj do zapytania pole `rateLimit { cost remaining resetAt }`.

  **Łącz REST i GraphQL, żeby rozłożyć obciążenie** — `X-RateLimit-Resource` pokazuje `graphql` (5000 punktów/h) i `core` (5000 żądań/h) jako **osobne budżety**. Ten sam token, dwie różne pule — nie musisz wybierać jednej. Praktyczny wzorzec: GraphQL do zebrania N powiązanych pól za jednym razem (mniej round-tripów i łatwiej ograniczyć łączny koszt), REST do jednorazowych odczytów, dla których nie warto układać zapytania GraphQL.

  **Agregacje są drastycznie tańsze przez GraphQL** — gdy jeden ekran potrzebuje naraz liczby gwiazdek, informacji o release, liczby kontrybutorów, języków i „scalonych PR z ostatnich 30d”, to sekwencja 5 wywołań REST (albo gorzej: ponad 8 wywołań REST search po dodaniu okien czasowych). Jedno zapytanie GraphQL pobiera te same dane i obciąża pulę 5000 punktów/h, zamiast mieszać search 30/min z core 5000/h. Konkretny przypadek: `x repo card` przeszedł z **11 żądań HTTP na kartę przy wąskim gardle search 30/min (~180 kart/h)** do **3 żądań HTTP na kartę przy wąskim gardle graphql 5000/h (~2500 kart/h)** — **~14× większa przepustowość**, tylko dzięki przeniesieniu agregacji search do jednego zapytania GraphQL z `search(...)` na poziomie root, pod aliasem obok `repository(...)`. Historia: [`x-bash/repo/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md`](https://github.com/x-bash/repo/blob/main/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md).

- **Search** — 30/min, osobna pula. Search jest dużo kosztowniejszy niż primary REST (każde zapytanie od nowa wykonuje indeksowanie i ranking). Limit primary REST **NIE** obejmuje `/search/*` — to osobna pula.

- **Actions API** — 1000/h/repo. Dzielą go wszystkie endpointy pod `/repos/<o>/<r>/actions/*`. Integracje dashboardów, które intensywnie odpytują Actions, trafią na ten limit.

- **Secondary** — warstwa wykrywania nadużyć ponad limitem primary. Progi nie są publikowane; GitHub uruchamia ją, gdy widzi:
  - **Skoki ruchu** — zalew żądań w krótkim czasie, nawet gdy w limicie primary masz jeszcze duży zapas
  - **Spiętrzenie równoległe** — zbyt wiele żądań w locie jednocześnie
  - **Uporczywe odpytywanie** — proszenie o ten sam zasób raz po raz w ciągu sekund

  Odpowiedź to 429 + `Retry-After`, **nie do odróżnienia od 429 z primary**. Żaden nagłówek nie mówi „to secondary”; która pula zadziałała, ustalisz tylko po fakcie, analizując własny wzorzec ruchu.

---

## 2. Limit wyczerpany? Pobieraj inaczej — 5 sposobów

| Sposób | URL | Wlicza się do limitu API? | Najlepsze do |
| --- | --- | --- | --- |
| **Releases API** | `api.github.com/...` | ✅ Tak (5000/h z uwierzytelnieniem) | Listowanie release, szukanie URL assetów |
| **Scraping HTML** | `github.com/.../releases/...` | ⚠️ Tak (nieudokumentowany limit UI, ~setki/h/IP) | Jednorazowe wyjście awaryjne po wyczerpaniu API |
| **Tarball archive** | `codeload.github.com/.../tar.gz/refs/...` lub `github.com/.../archive/.../tar.gz` | ❌ Nie (CDN Fastly) | Migawka całego repo dla znanego ref (≤100 MB) |
| **Surowa treść (raw)** | `raw.githubusercontent.com/...` | ❌ Nie (CDN Fastly) | Pobranie pojedynczego pliku po ścieżce |
| **Mirror CDN jsDelivr** | `cdn.jsdelivr.net/gh/...` (także `cdn.statically.io/gh/...` / `gcore.jsdelivr.net/gh/...`) | ❌ Nie (na poziomie CDN) | **Wyczerpany limit / GitHub wolny / niedostępny — pierwszy wybór** |

**Podstawowa strategia**: 1 wywołanie API, żeby wylistować release (jedyny krok liczony do limitu), a pobieranie przez CDN lub raw. Limit API kosztuje Cię 1 żądanie, pobrania są bez ograniczeń.

**CDN pierwszego wyboru = jsDelivr** — to nie tylko mirror raw. Obsługuje też semver (`@1` / `@^1.2`), łączenie plików, pakiety npm, fallback multi-CDN (`gcore.jsdelivr.net`) i darmowy próg ~50M żądań/miesiąc. Pełne możliwości w FAQ [`jsdelivr-github-capabilities`](#).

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

## 3. Kluczowe nagłówki odpowiedzi

| Nagłówek | Znaczenie | Kiedy |
| --- | --- | --- |
| `X-RateLimit-Limit` | Całkowita pojemność bieżącej puli | Każda odpowiedź |
| `X-RateLimit-Remaining` | Pozostało | Każda odpowiedź |
| `X-RateLimit-Reset` | **Znacznik czasu UNIX epoch** (NIE „zostało N sekund”) | Każda odpowiedź |
| `X-RateLimit-Used` | Wykorzystano | Każda odpowiedź |
| `X-RateLimit-Resource` | Bieżąca pula (`core` / `search` / `graphql` itd.) | Każda odpowiedź |
| `Retry-After` | Liczba całkowita sekund | Przy 429 |

**Pułapka**: `X-RateLimit-Reset` to UNIX epoch (np. `1640000000`), a nie wartość względna. Pozostały czas obliczysz tak: `reset - now`. `Retry-After` to natomiast sekundy względne (tylko przy 429).

---

## 4. 429 / 403 — jak reagować

| Przyczyna | HTTP | Kluczowy nagłówek | Rozwiązanie |
| --- | --- | --- | --- |
| Wyczerpany limit primary | 403 | `X-RateLimit-Remaining: 0` | Odczekaj do `X-RateLimit-Reset` |
| Zadziałała heurystyka secondary | 429 | `Retry-After` | Zastosuj się do `Retry-After` + zmień wzorzec |
| Wyczerpany limit Search | 403 | `X-RateLimit-Resource: search` | Odczekaj 1 min + rzadziej wyszukuj |

**Uwaga**: 429 z primary i secondary wyglądają identycznie — z odpowiedzi nie dowiesz się, która pula zadziałała.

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

Zasady:

1. **Najpierw sprawdź `X-RateLimit-Remaining`**. Jeśli to 0, nie próbuj — odczekaj do resetu.
2. **Respektuj `Retry-After`**. Ustawiają go i primary, i secondary.
3. **Śledź lokalnie budżet każdego tokenu**. `X-RateLimit-Remaining` jest wiążący, ale nie zużywaj żądania tylko po to, żeby go odczytać — trzymaj lokalny licznik i go zmniejszaj.
4. **Unikaj skoków ruchu**. Równolegle ≤ 5-10, inaczej zadziała secondary.
5. **Używaj żądań warunkowych**. `If-None-Match` / `If-Modified-Since` dostają 304 bez zużywania limitu.
6. **CDN, gdzie tylko się da**. Listuj przez API (1 wywołanie), pobieraj przez archive / raw / CDN (za darmo).

---

## 5. GITHUB_TOKEN — ściana w CI

<code v-pre>${{ secrets.GITHUB_TOKEN }}</code> to token dostarczany automatycznie przez GitHub Actions:

- Tworzony automatycznie dla każdego uruchomienia workflow; niszczony po jego zakończeniu.
- Domyślnie włączony, bez konfiguracji.
- **Limit: 1000 żądań/h/repo** — wspólny dla wszystkich endpointów Actions API w repo.

**Deklarowane uprawnienia** (to nie ustawienie rate limitu, ale temat pokrewny — zasięg tokenu to dokładnie to, co dopuścisz):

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

Od 2023 domyślny zestaw uprawnień na poziomie workflow to `contents: read` — wszystko inne musisz włączyć samodzielnie. Token nigdy nie ma prawa zapisu do niczego spoza listy w `permissions:`, nawet jeśli domyślna gałąź repo na to pozwala.

**Pułapka w CI**: N workflow działających równolegle w tym samym repo korzysta z GITHUB_TOKEN. Dzielą **jeden budżet 1000/h/repo**. Jeden rozpędzony workflow (intensywny polling) odcina pozostałe.

Rozwiązania:

- **Użyj zamiast niego PAT** — budżet per token izoluje każdy workflow.
- **Użyj tokenu instalacji GitHub App** — izolacja per instalacja.
- **Ogranicz współbieżność + żądania warunkowe** — patrz sekcja 4 powyżej.

---


---

## Źródła — na podstawie bloga GitHuba

- Secondary rate limits (kanoniczne opracowanie inżynierskie — obejmuje też limit primary, Actions i współdziałanie warstw): <https://github.blog/developer-skills/github/how-to-prevent-secondary-rate-limit-issues/>
