---
x-title: Rate limity Cloudflare — 1200/5min/token + macierz status × cf-mitigated
x-desc: "Rate limity Cloudflare: REST API 1200/5min na token + limity HTTP per produkt (Workers/KV/R2/D1). Jak czytać parę (kod statusu, nagłówek cf-mitigated): 429 + Retry-After = rate limit; 403 + cf-mitigated = blokada WAF / Bot."
x-sidebar: Rate limity Cloudflare
x-keywords: cloudflare, rate limit, ratelimit, qps, limit api, workers, free tier, cf-mitigated, retry-after, 429, 403
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limity Cloudflare'
      inLanguage: 'pl'
      about: 'Rate limity API i produktów Cloudflare'
---

# Rate limity Cloudflare — ściągawka (kod statusu + cf-mitigated)

---

## 1. Limit REST API

| Plan | Limit |
| --- | --- |
| Free | 1200 żądań / 5 min / token API |
| Pro | 1200 żądań / 5 min / token API |
| Business | 1200 żądań / 5 min / token API |
| Enterprise | Indywidualny |

**Jednostką jest token API, a nie konto Cloudflare**:

- **Token API** tworzysz na [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) — używa go większość skryptów i wywołań curl. Każdemu tokenowi możesz nadać zakres (np. „ten tylko czyta DNS, tamten zapisuje Workers”), unieważnić go osobno lub ustawić jako tylko do odczytu.
- Jeden token = jeden niezależny limit. Dwa tokeny = dwie pule.
- Daj każdemu zadaniu CI własny token — rozpędzone zadanie nie odetnie całej reszty.
- Global API Key (starsze integracje sprzed 2024) to jeden współdzielony klucz — przez to stare CI dostaje 429.

Źródło: [developers.cloudflare.com/fundamentals/api/reference/limits/](https://developers.cloudflare.com/fundamentals/api/reference/limits/)

---

## 2. Limity HTTP per produkt (niezależne od limitu REST API)

| Produkt | Free | Pro | Business |
| --- | --- | --- | --- |
| Żądania HTTP / strefa / dzień | 100K | 10M / mies. | 100M / mies. |
| Żądania Workers / dzień | 100K | 1M / mies. | 20M / mies. |
| Żądania Pages | Bez limitu (limit transferu) | Bez limitu (limit transferu) | Bez limitu (limit transferu) |
| Odczyty KV / dzień | 100K | 10M | 100M |
| Zapisy KV / dzień | 1K | 1M | 10M |
| Usunięcia KV / dzień | 1K | 1M | 10M |
| Operacje R2 / miesiąc | 10M (Class A) | 50M | Indywidualnie |
| Odczyty D1 / dzień | 5M | 5B wierszy / mies. | Indywidualnie |

Workers / KV / R2 / D1 mają liczniki per produkt — **niezależne** od limitu REST API. Zużycie Workers nie rusza limitu API. W Enterprise wszystko ustala się indywidualnie — skontaktuj się z działem sprzedaży.

Źródła: [Workers](https://developers.cloudflare.com/workers/platform/limits/) · [KV](https://developers.cloudflare.com/kv/platform/limits/) · [R2](https://developers.cloudflare.com/r2/platform/limits/) · [D1](https://developers.cloudflare.com/d1/platform/limits/)

---

## 3. Kluczowe nagłówki odpowiedzi

| Nagłówek | Znaczenie | Kiedy |
| --- | --- | --- |
| `Retry-After` | Liczba całkowita sekund; tyle odczekaj przed ponowieniem | Przy 429 |
| `cf-mitigated` | Zobacz sekcję 5 | Różne scenariusze WAF / limitów |
| `cf-ray` | Wewnętrzny identyfikator śledzenia CF; podaj go w kontakcie z pomocą CF | Przy każdym błędzie |
| `cf-cache-status` | Trafienie / pudło w cache | W każdej odpowiedzi |

Cloudflare **NIE** wysyła `X-RateLimit-*` / `X-RateLimit-Reset` tak jak GitHub. **429 + `Retry-After` to jedyny wiarygodny sygnał rate limitu**.

Porównanie usług w [1-rate-limit-headers-cheatsheet](1-rate-limit-headers-cheatsheet) §1.

---

## 4. Obsługa po stronie klienta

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

Zasady:

1. **`429`: bezwzględnie respektuj `Retry-After`** — nie ponawiaj przed tym czasem.
2. **Dowolny `cf-mitigated`: nie ponawiaj automatycznie** — WAF dopasowuje wzorce; ten sam wzorzec = ta sama blokada.
3. **`429`: exponential backoff z jitterem** — żeby uniknąć efektu thundering herd.
4. **Izolacja CI wieloma tokenami** — każdy token to niezależna pula limitu.
5. **Monitoruj udział `cf-mitigated`** — skok oznacza zmianę wzorca klienta lub reputacji IP, a nie problem z limitem.

---

## 5. status × cf-mitigated — jak czytać odpowiedź

| Status HTTP | `cf-mitigated` | Znaczenie | Rozwiązanie |
| --- | --- | --- | --- |
| `429` | (brak) | **Limit REST API** (1200/5min/token) | Zwolnij + `Retry-After` |
| `429` | `rate-limit` | **Reguła rate limit na poziomie strefy** | Zwolnij + `Retry-After` |
| `403` | `challenge` | **Wyzwanie WAF** | Rozwiąż / zmień wzorzec |
| `403` | `block` | **Bezpośrednia blokada WAF** | Zmień rytm + UA / IP |
| `403` | `bot` | **Zadziałał Bot Management** | Tak jak przy `block` |
| `403` | `ip` | **Reguła oparta na IP** | Zmień IP |
| `403` | `country` | **Reguła oparta na kraju** | Zmień IP |
| `200` | `challenge` | **Strona z wyzwaniem JS** (HTML) | Wykonaj JS w headless browser |

**Co oznacza każda odpowiedź**:

- **`429` + (brak)** — faktycznie wyczerpany limit REST API. Szczegóły rozwiązania w sekcji 4.
- **`429` + `rate-limit`** — reguła rate limit na poziomie strefy, a nie limit konta.
- **`403` + `challenge`** — wyzwanie WAF (CAPTCHA / JS). Rozwiąż je albo zmień wzorzec klienta.
- **`403` + `block`** — bezpośrednia blokada WAF, bez drogi odwrotu. Trzeba zmienić wzorzec lub IP.
- **`403` + `bot`** — zadziałał Bot Management (produkt antybotowy Cloudflare, agresywniejszy niż WAF; wymaga Enterprise / Super Bot Fight Mode).
- **`403` + `ip` / `country`** — zadziałała reguła IP / kraju. Zmień IP / wyjście sieciowe.
- **`200` + `challenge`** — strona z wyzwaniem JS od Bot Management (HTML z osadzonym JS). Headless browsery potrafią je wykonać; `curl` / `requests` nie.

**Dlaczego Cloudflare Cię blokuje**: Cloudflare się na Ciebie nie uwziął. **Cloudflare chroni swoich klientów (strony korzystające z Cloudflare) przed podejrzanym ruchem.** Właściciele stron płacą właśnie za to, żeby ich serwisy obsługiwały „tylko prawdziwych ludzi”. WAF / Bot Management chroni tę wartość. Ty (klient wywołujący) dostajesz blokadę, bo Twój wzorzec uruchomił warstwę ochrony, którą Cloudflare ustawił dla właścicieli stron. Gdy to zrozumiesz, „zwolnij + zmień UA + zmień IP” przestaje być obejściem — to właśnie zachowanie, do którego system Cloudflare ma zachęcać.

**Wyzwalacze** (heurystyki; CF nie publikuje dokładnych progów):

- **User-Agent** — `python-requests/2.31.0`, `curl/8.4.0` itp. to gołe sygnały. Prawdziwe przeglądarki wysyłają `Mozilla/5.0 ...`.
- **Rytm** — idealne odstępy co 1 sekundę, bez ludzkiego jittera.
- **QPS per IP** — długotrwale wysoki QPS na tym samym endpoincie.
- **Odciski headless browserów** — brak wtyczek, brak czcionek, nietypowy canvas / WebGL.
- **Reputacja IP** — IP z centrów danych, węzły wyjściowe Tor, residential proxy ze złą historią.

**`challenge` a `block`**:

- **`challenge`** — Cloudflare daje Ci CAPTCHA lub wyzwanie JS. **Po rozwiązaniu zwykle możesz kontynuować.**
- **`block`** — Cloudflare blokuje od razu, bez drogi odwrotu. **Musisz zmienić wzorzec klienta lub IP.**

**Strony z wyzwaniem JS**: Cloudflare zwraca `200 OK` z HTML, który wygląda normalnie, ale zawiera osadzone wyzwanie JS. Klient musi wykonać JS, żeby wyliczyć cookie (`cf_clearance`), które przepuszcza kolejne żądania. Headless browsery (puppeteer / playwright) potrafią to zrobić — mają wbudowany silnik JS. `curl` / `requests` domyślnie nie — nie mają silnika JS. Użyj `cloudscraper` / `undetected-chromedriver` albo odpuść.

---
