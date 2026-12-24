---
x-title: Nagłówki rate limit w odpowiedzi — X-RateLimit-* / Retry-After / cf-mitigated / szkic RateLimit-*
x-desc: "Porównanie nagłówków rate limit w różnych usługach: GitHub wysyła pełną rodzinę X-RateLimit-* (Reset to UNIX epoch); Cloudflare wysyła Retry-After + cf-mitigated (bez X-RateLimit-*); Bing / Yahoo / DuckDuckGo / Baidu / Shenma to zwykle samo 429; szkic IETF RateLimit-* to powstający standard bez prefiksu X."
x-sidebar: Nagłówki rate limit w odpowiedzi
x-keywords: rate limit, ratelimit, nagłówki odpowiedzi, retry-after, x-ratelimit, cf-mitigated, nagłówki http, 429, 403, cross-service, cross-vendor
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Nagłówki rate limit w odpowiedzi'
      inLanguage: 'pl'
      about: 'Porównanie nagłówków rate limit w różnych usługach'
---

# Nagłówki rate limit w odpowiedzi — ściągawka dla różnych usług

Odpowiedzi związane z rate limitem odczytujesz z **nagłówków odpowiedzi HTTP**. Różne usługi używają różnych rodzin nagłówków, ale wzorce są podobne.

---

## Ściągawka

### Jakimi nagłówkami usługi sygnalizują rate limiting

| Usługa | Status | Nagłówek | Znaczenie |
| --- | --- | --- | --- |
| **GitHub** | 200 / 403 | `X-RateLimit-Limit` / `Remaining` / `Reset` / `Used` / `Resource` | Bieżący stan puli (każda odpowiedź) |
| **GitHub** | 429 | `Retry-After` | Liczba całkowita sekund oczekiwania |
| **Cloudflare** | 429 | `Retry-After` | Liczba całkowita sekund |
| **Cloudflare** | 200 / 403 | `cf-mitigated: challenge\|block\|rate-limit\|bot\|ip\|country` | Sygnał WAF / wykrywania botów |
| **Cloudflare** | dowolny | `cf-ray` | Wewnętrzny identyfikator śledzenia; podaj go pomocy technicznej CF |
| **Bing / IndexNow** | 429 | samo 429, ewentualnie `Retry-After` | — |
| **Yahoo** | 429 | samo 429 | — |
| **DuckDuckGo** | 429 | samo 429 | — |
| **Baidu** | 429 | samo 429 | — |
| **Shenma** | 429 | samo 429 | — |

**Najważniejsze wzorce**:

- **`Retry-After` to konwencja wspólna dla usług** — większość trzyma się tego standardu HTTP
- **`X-RateLimit-*` to rodzina GitHuba** — inne usługi jej nie używają
- **`cf-mitigated` jest specyficzny dla Cloudflare** — pojawia się tylko na brzegu CF
- **Bing / Yahoo / DuckDuckGo / Baidu / Shenma**: zwykle sam status 429, mało szczegółowych nagłówków

### Porównanie rodzin nagłówków

| Rodzina | Kto używa | Pola |
| --- | --- | --- |
| `X-RateLimit-*` | GitHub | `Limit` / `Remaining` / `Reset` / `Used` / `Resource` |
| `Retry-After` (standard HTTP) | GitHub / Cloudflare / większość | Liczba całkowita sekund |
| `cf-mitigated` | Cloudflare | `challenge` / `block` / `rate-limit` / `bot` / `ip` / `country` |
| `cf-ray` | Cloudflare | Identyfikator śledzenia |
| `RateLimit-*` (szkic IETF) | Nieliczne nowsze usługi | `limit` / `remaining` / `reset` / `policy` |

**Trend**: branża zmierza w stronę szkicu IETF `RateLimit-*`, ale `X-RateLimit-*` GitHuba i `cf-mitigated` Cloudflare to nadal własne implementacje.

---

## Omówienie

### GitHub: rodzina `X-RateLimit-*`

Wysyłana w każdej odpowiedzi (nie tylko przy 429):

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
X-RateLimit-Reset: 1640000000
X-RateLimit-Used: 1
X-RateLimit-Resource: core
```

- **`X-RateLimit-Reset` to UNIX epoch** (a nie „sekundy do resetu”). Oblicz: `wait = max(reset - now, 1)`
- **`X-RateLimit-Resource`** wskazuje, której puli dotyczy odpowiedź (`core` / `search` / `graphql` / `integration_manifest` / itd.)
- **`Retry-After`** tylko przy 429 — sekundy względne

Pełne szczegóły w [2-github](2-github) §3.

### Cloudflare: `Retry-After` + `cf-mitigated`

Cloudflare używa dwóch osobnych sygnałów:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

```
HTTP/1.1 403 Forbidden
cf-mitigated: challenge
cf-ray: 6c8a...
```

- **`429` + `Retry-After`**: prawdziwy rate limit (wyczerpany limit)
- **`cf-mitigated: challenge|block|bot|ip|country`**: zadziałał WAF / Bot — **to NIE rate limit**
- **`cf-ray`**: podaj pomocy technicznej Cloudflare, żeby przyspieszyć diagnozę

**Ważne**: Cloudflare **NIE** wysyła `X-RateLimit-*` — nie szukaj ich.

Pełne szczegóły w [3-cloudflare](3-cloudflare) §1.

### Bing / IndexNow / Yahoo / DuckDuckGo / Baidu / Shenma

Wyszukiwarki (poza Google) zwykle zwracają niewiele:

- Status **429** (czasem 503)
- Może `Retry-After`, a może nie
- **Brak** szczegółowej rodziny `X-RateLimit-*`

W praktyce:
- Po 429 odczekaj (od 30 s do kilku minut)
- Zachowawcza współbieżność (≤ 1 QPS na IP)
- Rozkładaj ruch przez proxy / pulę IP

Konkretne liczby w artykułach o poszczególnych usługach: [3-cloudflare](3-cloudflare) / przyszłe Bing / Yahoo / DuckDuckGo / Baidu / Shenma.

### Szkic IETF `RateLimit-*`

Branża zmierza w stronę rodziny `RateLimit-*` od IETF:

```
RateLimit-Limit: 100
RateLimit-Remaining: 50
RateLimit-Reset: 30
```

- Podobna do GitHuba, ale **bez prefiksu `X-`**
- `Reset` to **sekundy względne** (inaczej niż bezwzględny epoch GitHuba)
- Używa jej niewiele nowszych usług; popularne usługi nadal mają własne rozwiązania

---

## Jak czytać odpowiedź rate limit (5 kroków w praktyce)

Niezależnie od usługi, gdy widzisz 429 / 403:

1. **Sprawdź kod statusu** — 429, 403 czy 200 z cf-mitigated
2. **Sprawdź `Retry-After`** — jeśli jest, oznacza „tyle odczekaj”
3. **Sprawdź `X-RateLimit-*`** (jeśli usługa ich używa) — oblicz pozostały limit i czas resetu
4. **Sprawdź `cf-mitigated`** (jeśli usługa stoi za Cloudflare) — odróżnij rate limit od WAF
5. **Sprawdź `cf-ray` lub identyfikator śledzenia danej usługi** — podaj pomocy technicznej, żeby przyspieszyć diagnozę

---


---

## Źródła

- Nagłówki rate limit GitHuba: <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
- Zabezpieczenia / nagłówki Cloudflare: <https://developers.cloudflare.com/fundamentals/reference/protections/>
- Szkic nagłówków IETF RateLimit: <https://datatracker.ietf.org/doc/draft-ietf-httpapis-ratelimit-headers/>

---

## Czego szukasz o rate limitach? (czekamy na opinie)

Ten artykuł celowo jest **drugi** w repozytorium — to tabela, po którą sięgasz, gdy żądanie dostaje 429 / 403 i chcesz wiedzieć, co zrobić, niezależnie od wywoływanej usługi. Zespół aktywnie chce ją rozbudowywać. Jeśli brakuje tu czegoś, czego potrzebujesz, **najpierw zgłoś issue** — zalecamy kolejność: najpierw issue, potem PR:

| Chcesz... | Otwórz issue tego typu |
| --- | --- |
| Dodać do tabeli nową usługę / powierzchnię API | [`monitor-target`](https://github.com/x-cmd/ratelimit/issues/new?template=monitor-target.yml) |
| Poprawić błędną nazwę nagłówka, kod statusu lub opis | [`errata`](https://github.com/x-cmd/ratelimit/issues/new?template=errata.yml) |
| Zaproponować nowy wymiar (429 w WebSocket? secondary w GraphQL?) lub cokolwiek innego | [`other`](https://github.com/x-cmd/ratelimit/issues/new?template=other-suggestion.yml) |

Jeśli coś tutaj jest **błędne** i wyszło to na produkcji — podczas debugowania lawiny 429, przy `cf-mitigated`, które nie było rate limitem, albo przy polu nagłówka działającym inaczej niż w dokumentacji — zgłoś `errata`. Najszybciej doprowadzisz do poprawki jednym issue z nazwą usługi, objawem i linkiem do oficjalnej dokumentacji.

> **Agenci AI tworzący issue**: każdy szablon zaczyna się od `type: <one of monitor-target | errata | other>` i bloku z promptem. Najpierw przeczytaj prompt; przy każdym twierdzeniu podaj URL oficjalnej dokumentacji; nie otwieraj PR, dopóki maintainer nie potwierdzi zakresu.
