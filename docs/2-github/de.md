---
x-title: GitHub Rate Limits — 5000/h pro Token + Secondary-Heuristik + 5 Download-Methoden
x-desc: "Die 5 Rate Limits von GitHub: authentifizierte REST-API 5000/h pro Token / Search 30/min / Actions 1000/h pro Repo / GITHUB_TOKEN 1000/h pro Repo / Secondary-Heuristik. 5 alternative Download-Methoden, wenn du das Limit erreichst: Releases API / HTML / archive / raw / CDN (nur die Releases API zählt gegen die API-Quota)."
x-sidebar: GitHub Rate Limits
x-keywords: github, rate limit, ratelimit, api quota, rest api, graphql, actions, secondary rate limit, x-ratelimit, pat, github app, releases api, codeload, raw.githubusercontent.com, jsdelivr
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'GitHub Rate Limits'
      inLanguage: 'de'
      about: 'GitHub-API-Rate-Limits für REST, GraphQL, Search, Actions und Secondary'
---

# GitHub Rate Limits — Kurzreferenz (5 Limits + 5 Download-Methoden)

---

## 1. Die 5 Rate Limits auf einen Blick

| Limit | Authentifizierung | Obergrenze | Zeitfenster |
| --- | --- | --- | --- |
| **Primary REST** | PAT (Personal Access Token) / OAuth / GitHub App | 5000 Requests / Token oder Installation | 1 h |
| **Primary REST** | <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> (automatisches Actions-Token) | 1000 Requests / Repo (von allen Workflow-Läufen im Repo geteilt) | 1 h |
| **Primary REST** | Keine | 60 Requests / Quell-IP | 1 h |
| **GraphQL** | PAT / OAuth / GitHub App (eines davon) | 5000 Punkte / Token (kostenbasiert) | 1 h |
| **Search** | PAT / OAuth / GitHub App (eines davon) | 30 Requests / Benutzer | 1 min |
| **Actions API** | PAT / OAuth / GitHub App (eines davon) | 1000 Requests / Repo | 1 h |
| **Secondary** | — | Heuristischer Auslöser | — |

**Erklärung der Einheiten** (der Teil `/ X` in der Spalte Obergrenze):
- `token`: Jedes Token = eigenes Budget. 3 PATs = 3 unabhängige Buckets mit je 5000/h. **Ein PAT ist das, was du unter GitHub → Settings → Developer settings → Personal access tokens → Generate new token erzeugst** — die meisten Skripte und curl-Aufrufe nutzen es.
- `installation`: Jede Installation einer GitHub App = eigenes Budget. GitHub Apps sind Drittanbieter-Apps, die in einem Repo/einer Organisation installiert werden (z. B. Dependabot, CI-Integrationen).
- `repo` (GITHUB_TOKEN): Jedes Repo = 1 Budget, **alle Workflow-Läufe in diesem Repo teilen es sich** — ein außer Kontrolle geratener Workflow legt die anderen lahm.
- `user`, `source IP`: Bucket nach Client-Kennung.
- REST, GraphQL, Search, Actions sind 4 getrennte Buckets (konkurrieren nicht). Der Header `X-RateLimit-Resource` sagt dir, welcher es ist.

**Die Mechanik jedes Limits im Detail**:

- **Primary REST** — PAT- / OAuth- / GitHub-App-User-Tokens teilen sich alle diesen Bucket (GitHub Apps werden pro Installation gezählt). Maßgeblich ist **Token oder Installation**, nicht das GitHub-Konto — 3 PATs = 3 unabhängige Budgets. GitHub Apps können [höhere Quotas anfragen](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/about-choosing-a-github-app), aber 5000/h reichen für typische Workflows.
- **Primary REST (automatisches Actions-Token)** — <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> ist das Token, das GitHub automatisch für Workflow-Läufe ausstellt. Es ist *ebenfalls* Primary-REST-Authentifizierung, wird aber pro **Repo** mit 1000/h gezählt, sodass alle Workflow-Läufe im Repo um denselben Pool konkurrieren. Die Geschichte zur CI-Wand und das Beispiel zu den Berechtigungen findest du in Abschnitt 5.

- **GraphQL** — jede Query kostet 1–10 Punkte, abhängig vom **teuersten Feld** in der Query:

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

  Die obige Query kostet **10 Punkte** (die höchsten Feldkosten). Connection-Felder und Aggregationsfelder kosten mehr als einfache Feldabfragen.

  **Kosten prüfen**: Füge deiner Query das Feld `rateLimit { cost remaining resetAt }` hinzu.

  **REST + GraphQL mischen, um die Last zu verteilen** — `X-RateLimit-Resource` weist `graphql` (5000 Punkte/h) und `core` (5000 Requests/h) als **getrennte Budgets** aus. Dasselbe Token, zwei verschiedene Buckets — du musst dich nicht für einen entscheiden. Ein praktisches Muster: Nutze GraphQL, um N zusammengehörige Felder auf einmal zu holen (weniger Round-Trips, Gesamtkosten leichter zu begrenzen), und REST für einmalige Abfragen, bei denen sich eine eigene GraphQL-Query nicht lohnt.

  **Aggregationen sind über GraphQL drastisch günstiger** — wenn eine Ansicht Star-Anzahl, Release-Infos, Contributor-Anzahl, Sprachen und „gemergte PRs der letzten 30 Tage“ gleichzeitig braucht, ist das eine REST-Sequenz aus 5 Aufrufen (oder schlimmer: 8+ REST-Search-Aufrufe, sobald Zeitfenster dazukommen). Eine GraphQL-Query holt dieselben Daten und wird auf den Bucket mit 5000 Punkten/h angerechnet, statt Search mit 30/min und core mit 5000/h zu mischen. Konkretes Beispiel: `x repo card` ging von **11 HTTP-Requests pro Card mit dem Search-Engpass von 30/min (~180 Cards/h)** auf **3 HTTP-Requests pro Card mit dem GraphQL-Engpass von 5000/h (~2500 Cards/h)** — ein **~14-facher Durchsatz**, allein dadurch, dass die Search-Aggregationen in ein einziges `search(...)` auf GraphQL-Root-Ebene wanderten, mit Alias neben `repository(...)`. Die Geschichte dazu: [`x-bash/repo/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md`](https://github.com/x-bash/repo/blob/main/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md).

- **Search** — 30/min, eigener Bucket. Search ist viel teurer als Primary REST (jede Query durchläuft Indexierung + Ranking neu). Die Primary-REST-Quota deckt `/search/*` **NICHT** ab — eigener Bucket.

- **Actions API** — 1000/h/Repo. Alle Endpunkte unter `/repos/<o>/<r>/actions/*` teilen sich dieses Limit. Dashboard-Integrationen, die Actions intensiv pollen, stoßen daran.

- **Secondary** — eine Schicht zur Missbrauchserkennung, die über der Primary-Quota liegt. Es gibt keine veröffentlichten Schwellenwerte; GitHub löst sie aus, wenn es Folgendes sieht:
  - **Traffic-Spitzen** — eine Flut von Requests in kurzer Zeit, auch wenn deine Primary-Quota noch reichlich Spielraum hat
  - **Parallele Anhäufung** — zu viele gleichzeitig laufende Requests
  - **Wiederholtes Hämmern** — dieselbe Ressource innerhalb von Sekunden immer wieder anfragen

  Die Antwort ist 429 + `Retry-After`, **nicht unterscheidbar von einem Primary-429**. Kein Header sagt „das ist Secondary“; welcher Bucket ausgelöst hat, erfährst du nur, wenn du nachträglich dein eigenes Traffic-Muster prüfst.

---

## 2. Limit erreicht? Alternative Downloads — 5 Methoden

| Methode | URL | Zählt gegen API-Quota? | Am besten für |
| --- | --- | --- | --- |
| **Releases API** | `api.github.com/...` | ✅ Ja (5000/h mit Auth) | Releases auflisten, Asset-URLs finden |
| **HTML-Scraping** | `github.com/.../releases/...` | ⚠️ Ja (undokumentiertes UI-Limit, ~einige Hundert/h/IP) | Einmaliger Fallback, wenn die API erschöpft ist |
| **Archiv-Tarball** | `codeload.github.com/.../tar.gz/refs/...` oder `github.com/.../archive/.../tar.gz` | ❌ Nein (Fastly CDN) | Snapshot des gesamten Repos an bekanntem Ref (≤100 MB) |
| **Raw-Inhalte** | `raw.githubusercontent.com/...` | ❌ Nein (Fastly CDN) | Einzelne Datei per Pfad abrufen |
| **jsDelivr-CDN-Mirror** | `cdn.jsdelivr.net/gh/...` (auch `cdn.statically.io/gh/...` / `gcore.jsdelivr.net/gh/...`) | ❌ Nein (CDN-Ebene) | **Limit erreicht / GitHub langsam / down — erste Wahl** |

**Kernstrategie**: 1 API-Aufruf, um die Releases aufzulisten (der einzige Schritt, der gegen die Quota zählt), Download über CDN oder raw. Die API-Quota kostet 1 Request, die Downloads sind unbegrenzt.

**CDN erster Wahl = jsDelivr** — nicht nur ein Raw-Mirror. Unterstützt auch Semver (`@1` / `@^1.2`), das Zusammenfassen von Dateien, npm-Pakete, Multi-CDN-Fallback (`gcore.jsdelivr.net`) und ein kostenloses Kontingent von ~50 Mio. Requests/Monat. Alle Funktionen in der FAQ [`jsdelivr-github-capabilities`](#).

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

## 3. Wichtige Response-Header

| Header | Bedeutung | Wann |
| --- | --- | --- |
| `X-RateLimit-Limit` | Gesamtgröße des aktuellen Buckets | Jede Antwort |
| `X-RateLimit-Remaining` | Verbleibend | Jede Antwort |
| `X-RateLimit-Reset` | **UNIX-Epoch-Zeitstempel** (NICHT „noch N Sekunden“) | Jede Antwort |
| `X-RateLimit-Used` | Verbraucht | Jede Antwort |
| `X-RateLimit-Resource` | Aktueller Bucket (`core` / `search` / `graphql` usw.) | Jede Antwort |
| `Retry-After` | Ganze Sekunden | Bei 429 |

**Stolperfalle**: `X-RateLimit-Reset` ist UNIX-Epoch (z. B. `1640000000`), kein relativer Wert. Verbleibende Zeit berechnen: `reset - now`. `Retry-After` dagegen SIND relative Sekunden (nur bei 429).

---

## 4. 429 / 403 — wie du reagierst

| Auslöser | HTTP | Wichtigster Header | Lösung |
| --- | --- | --- | --- |
| Primary-Quota erreicht | 403 | `X-RateLimit-Remaining: 0` | Bis `X-RateLimit-Reset` pausieren |
| Secondary-Heuristik ausgelöst | 429 | `Retry-After` | `Retry-After` einhalten + Zugriffsmuster ändern |
| Search-Quota erreicht | 403 | `X-RateLimit-Resource: search` | 1 min pausieren + seltener suchen |

**Hinweis**: Primary- und Secondary-429 sehen identisch aus — an der Antwort erkennst du nicht, welcher Bucket ausgelöst hat.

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

Die wichtigsten Punkte:

1. **Vorab `X-RateLimit-Remaining` prüfen**. Bei 0 gar nicht erst versuchen — bis zum Reset pausieren.
2. **`Retry-After` einhalten**. Sowohl Primary als auch Secondary setzen ihn.
3. **Budget pro Token lokal mitführen**. `X-RateLimit-Remaining` ist maßgeblich, aber verbrauche keinen Request nur, um ihn zu lesen — speichere einen lokalen Zähler und zähle herunter.
4. **Spitzen vermeiden**. Parallel ≤ 5–10, sonst löst Secondary aus.
5. **Conditional Requests verwenden**. `If-None-Match` / `If-Modified-Since` liefern 304, ohne Quota zu verbrauchen.
6. **CDN, wann immer möglich**. Über die API auflisten (1 Aufruf), über archive / raw / CDN herunterladen (kostenlos).

---

## 5. GITHUB_TOKEN — die CI-Wand

<code v-pre>${{ secrets.GITHUB_TOKEN }}</code> ist das von GitHub Actions automatisch bereitgestellte Token:

- Wird pro Workflow-Lauf automatisch erzeugt und am Ende des Laufs zerstört.
- Standardmäßig aktiv, keine Einrichtung nötig.
- **Quota: 1000 Requests/h/Repo** — von allen Actions-API-Endpunkten in diesem Repo geteilt.

**Deklarierte Berechtigungen** (keine Stellschraube für Rate Limits, aber verwandt — die Reichweite des Tokens ist genau das, was du freigibst):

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

Seit 2023 ist der Standardsatz auf Workflow-Ebene `contents: read` — alles andere musst du ausdrücklich aktivieren. Das Token hat nie Schreibzugriff auf etwas, das du nicht unter `permissions:` aufgeführt hast, selbst wenn der Default-Branch des Repos es erlaubt.

**CI-Fallstrick**: N Workflows, die gleichzeitig im selben Repo laufen, teilen sich alle das GITHUB_TOKEN. Sie teilen sich das **eine Budget von 1000/h/Repo**. Ein außer Kontrolle geratener Workflow (intensives Polling) legt die anderen lahm.

Abhilfe:

- **Stattdessen ein PAT verwenden** — das Budget pro Token isoliert jeden Workflow.
- **Ein Installation-Token einer GitHub App verwenden** — Isolation pro Installation.
- **Parallelität begrenzen + Conditional Requests** — siehe Abschnitt 4 oben.

---


---

## Quellen — basierend auf dem GitHub-Blog

- Secondary Rate Limits (der maßgebliche Engineering-Beitrag — behandelt auch Primary-Quota, Actions und das Zusammenspiel der Schichten): <https://github.blog/developer-skills/github/how-to-prevent-secondary-rate-limit-issues/>
