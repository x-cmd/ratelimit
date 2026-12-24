---
x-title: Tencent Cloud API 3.0 Rate Limits — Standard 20 QPS und X-RateLimit-*-Header
x-desc: "Der Standard der Tencent Cloud API 3.0 von 20 QPS pro Benutzer; die Header `X-RateLimit-Limit / Remaining / Window` (unter den chinesischen Cloud-Anbietern am nächsten am IETF-Entwurf `RateLimit-*`); und `DescribeApiRateLimit` zur programmatischen Quota-Abfrage."
x-sidebar: Tencent Cloud Rate Limits
x-keywords: tencent, ratelimit, qps, cloud api 3.0, x-ratelimit-limit, x-ratelimit-remaining, describleapiratelimit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Tencent Cloud API 3.0 Rate Limits'
      inLanguage: 'de'
      about: 'Rate Limits und Response-Header der Tencent Cloud API 3.0'
---

# Tencent Cloud API 3.0 Rate Limits

Die Cloud API 3.0 von Tencent Cloud folgt dem Ansatz „Standard 20 QPS + übliche `X-RateLimit-*`-Header“ — unter den chinesischen Cloud-Anbietern kommt sie **dem IETF-Entwurf `RateLimit-*` am nächsten**. Sauberer im Client-Code als Aliyun, stärker standardisiert als Cloudflare.

## Globales Standardlimit

| Feld | Wert | Geltungsbereich |
| --- | --- | --- |
| Standard-QPS | **20** | pro Benutzer, pro API |
| Zeitfenster | 1 Sekunde | gleitend |
| Summe auf Kontoebene | 1,000 QPS | alle APIs zusammen (typisch) |

20 QPS sind strenger als Aliyuns 100 QPS. **Geh standardmäßig von 20 aus**, nicht von optimistischen Werten wie 100 oder 200.

## Produktspezifische Limits (CI-Verifizierung ausstehend)

| Produkt | Standardlimit | Anmerkungen |
| --- | --- | --- |
| CVM (Cloud Virtual Machine) | typischerweise 50–100 QPS | variiert je nach Instanz / Region |
| CDB (Cloud Database) | typischerweise 50 QPS | Schreiboperationen niedriger |
| COS (Object Storage) | höher | eigener SDK-Pfad |
| CDN | variiert je nach Endpunkt | Refresh / Prefetch haben Tagesobergrenzen |
| VPC | typischerweise 50 QPS | |

Für die konkreten Zahlen muss `data/tencent.yaml` zur Verifizierung mit `DescribeApiRateLimit` abgeglichen werden.

## Response-Header (am nächsten am IETF-Entwurf `RateLimit-*`)

Die Tencent Cloud API liefert an den meisten Endpunkten:

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 18
X-RateLimit-Window: 1
Retry-After: 1
```

- `X-RateLimit-Limit` — Obergrenze des aktuellen Zeitfensters (20)
- `X-RateLimit-Remaining` — verbleibende Aufrufe im Zeitfenster
- `X-RateLimit-Window` — Länge des Zeitfensters in Sekunden
- `Retry-After` — Backoff in Sekunden, nur bei 429

Die Benennung ist fast identisch mit `RateLimit-Limit / Remaining / Reset` aus RFC 9745, nur mit dem Präfix `X-`.

## `DescribeApiRateLimit`: Quota programmatisch abfragen

Tencent Cloud bietet `DescribeApiRateLimit`, um für jede API **die tatsächliche Quota-Konfiguration deines Kontos zu lesen**. Das ist nützlich für:

- Vor dem Launch: jede API abfragen, die du nutzen wirst, und die tatsächlichen Limits bestätigen (nicht die Standardannahme von 20)
- Monitoring: `DescribeApiRateLimit` regelmäßig ausführen, um Quotas auf Konto- und API-Ebene zu verfolgen

```sh
tccli cam DescribeApiRateLimit \
  --ApiName "DescribeInstances"
```

Beispielantwort:

```json
{
  "ApiName": "DescribeInstances",
  "MaxRequestNum": 20,
  "Strategy": "RegionLevel",
  "WindowSeconds": 1
}
```

## Hinweise zur Client-Implementierung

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

Drei Hinweise:

1. **`Retry-After` sind ganze Sekunden**, keine HTTP-date-Strings.
2. **Das Zeitfenster ist 1 Sekunde.** Ein einzelner fehlgeschlagener Request + 1 Sekunde Pause reicht meist aus. Exponentielles Backoff ist bei Tencent unnötig; einfaches Pausieren + Retry funktioniert.
3. **Nutze `X-RateLimit-Remaining`, um dein Budget zu verfolgen.** Sondiere die Quota nicht aktiv durch Retries — ein fehlgeschlagener Request verbraucht eine Quota-Einheit.

## Wichtige Unterschiede zu Aliyun / Cloudflare / GitHub

| Feld | Cloudflare | GitHub | Aliyun | Tencent |
| --- | --- | --- | --- | --- |
| Standard-QPS | 1200/5min | 5000/h | 100/s | **20/s** |
| HTTP-Status | 429 | 429 | 400/403 | 429 |
| Fehlerdetails | `Retry-After` | `X-RateLimit-*` | Feld `Code` | `X-RateLimit-*` |
| Header-Format | eigenes | vollständiger Entwurf | keines | **am nächsten am Entwurf** |

## Referenzlinks

- Allgemeine Doku zu API-Rate-Limits: <https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>

Die konkreten Zahlen muss der CI-Scraper noch in `data/tencent.yaml` schreiben.

## Quellen

- Allgemeine Doku zu den Rate Limits der Cloud API 3.0: <https://cloud.tencent.com/document/product/301/30495>
- API-Referenz zu `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>
- Rate Limits pro Produkt (sieh in der API-Doku des jeweiligen Produkts unter „API Call Limits“ oder „Usage Limits“ nach — in den Docs von Tencent Cloud heißen diese Abschnitte typischerweise 调用限制 / 使用限制):
  - CVM: <https://cloud.tencent.com/document/product/213>
  - CDB: <https://cloud.tencent.com/document/product/236>
  - COS: <https://cloud.tencent.com/document/product/436>
  - VPC: <https://cloud.tencent.com/document/product/215>
