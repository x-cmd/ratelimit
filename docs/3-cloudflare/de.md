---
x-title: Cloudflare Rate Limits — 1200/5 min/Token + Matrix Status × cf-mitigated
x-desc: "Cloudflare Rate Limits: REST API 1200/5 min pro Token + HTTP-Obergrenzen pro Produkt (Workers/KV/R2/D1). So liest du das Paar (Statuscode, cf-mitigated-Header): 429 + Retry-After = Rate Limit; 403 + cf-mitigated = Blockierung durch WAF / Bot-Schutz."
x-sidebar: Cloudflare Rate Limits
x-keywords: cloudflare, rate limit, ratelimit, qps, api quota, workers, free tier, cf-mitigated, retry-after, 429, 403
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Cloudflare Rate Limits'
      inLanguage: 'de'
      about: 'Rate Limits der Cloudflare-API und der einzelnen Produkte'
---

# Cloudflare Rate Limits — Kurzreferenz (Statuscode + cf-mitigated)

---

## 1. REST-API-Quota

| Plan | Quota |
| --- | --- |
| Free | 1200 Requests / 5 min / API-Token |
| Pro | 1200 Requests / 5 min / API-Token |
| Business | 1200 Requests / 5 min / API-Token |
| Enterprise | Individuell |

**Die Einheit ist das API-Token, nicht das Cloudflare-Konto**:

- Ein **API-Token** erstellst du unter [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) — die meisten Skripte und curl-Aufrufe nutzen es. Jedes Token kann eingeschränkt werden (z. B. „dieses liest nur DNS, jenes schreibt Workers“), einzeln widerrufen werden oder nur lesend sein.
- Ein Token = eine unabhängige Quota. Zwei Tokens = zwei Quota-Pools.
- Gib jedem CI-Job ein eigenes Token — ein außer Kontrolle geratener Job legt dann nicht alle anderen lahm.
- Der Global API Key (veraltet, Integrationen von vor 2024) ist ein gemeinsam genutzter Schlüssel — ältere CI läuft deshalb in 429.

Quelle: [developers.cloudflare.com/fundamentals/api/reference/limits/](https://developers.cloudflare.com/fundamentals/api/reference/limits/)

---

## 2. HTTP-Obergrenzen pro Produkt (getrennt von der REST-API-Quota)

| Produkt | Free | Pro | Business |
| --- | --- | --- | --- |
| HTTP-Requests / Zone / Tag | 100K | 10M / Monat | 100M / Monat |
| Workers-Requests / Tag | 100K | 1M / Monat | 20M / Monat |
| Pages-Requests | Unbegrenzt (Bandbreitengrenze) | Unbegrenzt (Bandbreitengrenze) | Unbegrenzt (Bandbreitengrenze) |
| KV-Lesezugriffe / Tag | 100K | 10M | 100M |
| KV-Schreibzugriffe / Tag | 1K | 1M | 10M |
| KV-Löschvorgänge / Tag | 1K | 1M | 10M |
| R2-Operationen / Monat | 10M (Class A) | 50M | Individuell |
| D1-Lesezugriffe / Tag | 5M | 5B Zeilen / Monat | Individuell |

Workers / KV / R2 / D1 haben eigene Zähler pro Produkt — **getrennt** von der REST-API-Quota. Workers-Verbrauch belastet die API-Quota nicht. Enterprise ist komplett individuell — sprich mit dem Vertrieb.

Quellen: [Workers](https://developers.cloudflare.com/workers/platform/limits/) · [KV](https://developers.cloudflare.com/kv/platform/limits/) · [R2](https://developers.cloudflare.com/r2/platform/limits/) · [D1](https://developers.cloudflare.com/d1/platform/limits/)

---

## 3. Wichtige Response-Header

| Header | Bedeutung | Wann |
| --- | --- | --- |
| `Retry-After` | Ganze Sekunden; so lange vor dem erneuten Versuch warten | Bei 429 |
| `cf-mitigated` | Siehe Abschnitt 5 | Verschiedene WAF- / Quota-Szenarien |
| `cf-ray` | Interne CF-Trace-ID; beim Kontakt mit dem CF-Support angeben | Bei jedem Fehler |
| `cf-cache-status` | Cache Hit / Miss | Bei jeder Antwort |

Cloudflare sendet anders als GitHub **KEIN** `X-RateLimit-*` / `X-RateLimit-Reset`. **429 + `Retry-After` ist das einzige verlässliche Rate-Limit-Signal**.

Dienstübergreifender Vergleich in [1-rate-limit-headers-cheatsheet](1-rate-limit-headers-cheatsheet) §1.

---

## 4. Behandlung im Client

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

Die wichtigsten Punkte:

1. **`429`: `Retry-After` strikt einhalten** — nicht vor Ablauf dieser Zeit erneut versuchen.
2. **Bei jedem `cf-mitigated`: kein automatischer Retry** — die WAF arbeitet mit Mustererkennung; gleiches Muster = gleiche Blockierung.
3. **`429`: exponentielles Backoff mit Jitter** — um einen Thundering Herd zu vermeiden.
4. **CI-Isolation mit mehreren Tokens** — jedes Token ist ein eigener Quota-Pool.
5. **Anteil von `cf-mitigated` überwachen** — ein Anstieg bedeutet, dass sich das Client-Muster oder die IP-Reputation geändert hat, nicht, dass es ein Quota-Problem gibt.

---

## 5. status × cf-mitigated — so liest du eine Antwort

| HTTP-Status | `cf-mitigated` | Bedeutung | Lösung |
| --- | --- | --- | --- |
| `429` | (keiner) | **REST-API-Quota** (1200/5 min/Token) | Drosseln + `Retry-After` |
| `429` | `rate-limit` | **Rate-Limit-Regel auf Zonenebene** | Drosseln + `Retry-After` |
| `403` | `challenge` | **WAF-Challenge** | Lösen / Muster ändern |
| `403` | `block` | **Direkte WAF-Blockierung** | Taktung + UA / IP ändern |
| `403` | `bot` | **Bot Management ausgelöst** | Wie `block` |
| `403` | `ip` | **IP-basierte Regel** | IP wechseln |
| `403` | `country` | **Länderbasierte Regel** | IP wechseln |
| `200` | `challenge` | **JS-Challenge-Seite** (HTML) | JS im Headless-Browser ausführen |

**Was die einzelnen Antworten bedeuten**:

- **`429` + (keiner)** — echte REST-API-Quota erreicht. Ausführliche Lösung in Abschnitt 4.
- **`429` + `rate-limit`** — Rate-Limit-Regel auf Zonenebene, keine Konto-Quota.
- **`403` + `challenge`** — WAF-Challenge (CAPTCHA / JS). Löse sie oder ändere das Client-Muster.
- **`403` + `block`** — direkte Blockierung durch die WAF, kein Weg zurück. Muster oder IP müssen geändert werden.
- **`403` + `bot`** — Bot Management (Cloudflares Anti-Bot-Produkt, aggressiver als die WAF) ausgelöst (Enterprise / Super Bot Fight Mode erforderlich).
- **`403` + `ip` / `country`** — IP- / Länderregel ausgelöst. IP / Egress wechseln.
- **`200` + `challenge`** — JS-Challenge-Seite des Bot Management (HTML mit eingebettetem JS). Headless-Browser können es ausführen; `curl` / `requests` nicht.

**Warum Cloudflare dich blockiert**: Cloudflare hat es nicht auf dich abgesehen. **Cloudflare schützt seine Kunden (Websites, die Cloudflare nutzen) vor verdächtigem Traffic.** Die Website-Kunden zahlen gerade dafür, dass ihre Seiten nur „echte Menschen“ bedienen. WAF / Bot Management schützt diesen Wert. Du (der aufrufende Client) wirst blockiert, weil dein Client-Muster die Schutzschicht ausgelöst hat, die Cloudflare für die Website-Kunden eingerichtet hat. Wenn du das verstanden hast, ist „drosseln + UA ändern + IP ändern“ kein Workaround — genau das soll das System nach Cloudflares Design fördern.

**Auslöser** (Heuristiken; CF veröffentlicht keine genauen Schwellenwerte):

- **User-Agent** — `python-requests/2.31.0`, `curl/8.4.0` usw. sind unverhüllte Signale. Echte Browser senden `Mozilla/5.0 ...`.
- **Taktung** — perfekte 1-Sekunden-Intervalle ohne menschenähnlichen Jitter.
- **QPS pro IP** — dauerhaft hohe QPS gegen denselben Endpunkt.
- **Fingerprints von Headless-Browsern** — fehlende Plugins, fehlende Schriften, auffälliges Canvas / WebGL.
- **IP-Reputation** — Rechenzentrums-IPs, Tor-Exits, Residential Proxies mit schlechter Vorgeschichte.

**`challenge` vs. `block`**:

- **`challenge`** — Cloudflare stellt dir eine CAPTCHA- oder JS-Challenge. **Wenn du sie löst, kannst du in der Regel weitermachen.**
- **`block`** — Cloudflare blockiert direkt, kein Weg zurück. **Du musst das Client-Muster oder die IP ändern.**

**JS-Challenge-Seiten**: Cloudflare liefert `200 OK` mit HTML, das normal aussieht, aber eine eingebettete JS-Challenge enthält. Der Client muss das JS ausführen, um ein Cookie (`cf_clearance`) zu berechnen, das die folgenden Requests durchlässt. Headless-Browser (puppeteer / playwright) können es ausführen — sie haben eine JS-Engine eingebaut. `curl` / `requests` können das standardmäßig nicht — keine JS-Engine. Nutze `cloudscraper` / `undetected-chromedriver` oder gib auf.

---
