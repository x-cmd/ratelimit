---
x-title: Aliyun OpenAPI Rate Limits — Standard 100 QPS und die Throttling-Fehlercodes
x-desc: "Das Standard-Rate-Limit der Aliyun OpenAPI von 100 QPS pro Benutzer; niedrigere produktspezifische Limits (ECS/RAM/CDN); die nicht RFC-6585-konformen Fehlercodes `Throttling.User / Throttling.Api / Throttling.CloudBox`; Hinweise zur Client-Implementierung."
x-sidebar: Aliyun Rate Limits
x-keywords: aliyun, ratelimit, qps, openapi, throttling, error code, ecs, ram, cdn
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Aliyun OpenAPI Rate Limits'
      inLanguage: 'de'
      about: 'Rate Limits und Fehlercodes der Aliyun OpenAPI pro Produkt'
---

# Aliyun OpenAPI Rate Limits

Aliyuns Rate Limiting unterscheidet sich von dem von Cloudflare und GitHub in einem entscheidenden Punkt: **kein standardmäßiger `Retry-After`-Header nach RFC 6585**. Aliyun nutzt ein eigenes Fehlercode-Schema, um zu unterscheiden, welche Rate-Limit-Stufe erreicht wurde, und Clients müssen den Response-Body parsen, um jede Stufe zu behandeln.

## Globales Standardlimit

| Feld | Wert | Geltungsbereich |
| --- | --- | --- |
| Standard-QPS | **100** | pro Benutzer, pro API |
| Zeitfenster | 1 Sekunde | gleitend |

Die meisten OpenAPI-Endpunkte folgen diesem Standard. **Einige APIs veröffentlichen aber ein niedrigeres eigenes Limit** — du kannst nicht davon ausgehen, dass „100 QPS überall gelten“.

## Produktspezifische Limits (CI-Verifizierung ausstehend)

| Produkt / API | Standardlimit | Anmerkungen |
| --- | --- | --- |
| ECS `CreateInstance` | 60 / Minute | Create-Operationen liegen typischerweise niedriger |
| ECS `RunCommand` | niedriger | Die Befehlsausführung wird zusätzlich reguliert |
| RAM (Benutzer / Gruppen) | variiert | RAM hat in der Regel eine eigene Quota |
| CDN-Refresh / Prefetch | 100 / Tag pro Domain | Schreiboperationen haben Tagesobergrenzen |

> ⚠️ Die obigen Zahlen sind alle mit `verified: false` markiert — der CI-Scraper muss vor der Veröffentlichung die offizielle Doku jedes Produkts abrufen und gegenprüfen. **Prüfe immer gegen die aktuelle Produktseite, bevor du eine Integration live nimmst.**

## Fehlercode-Schema (nicht RFC 6585)

Die Aliyun OpenAPI liefert beim Rate Limiting KEIN HTTP 429. Wird das Limit ausgelöst, liefert sie `HTTP 400` oder `HTTP 403`, wobei das Feld `Code` im Response-Body angibt, welche Stufe erreicht wurde:

```json
{
  "RequestId": "...",
  "HostId": "...",
  "Code": "Throttling.User",
  "Message": "..."
}
```

Die drei `Code`-Werte:

| Code | Auslöser |
| --- | --- |
| `Throttling.User` | Rate Limit pro Benutzer erreicht |
| `Throttling.Api` | Globales Rate Limit der API erreicht (auch andere Mandanten lasten sie aus) |
| `Throttling.CloudBox` | Rate Limit pro Instanz / pro Region erreicht |

**Die zentrale Falle**: Clients können nicht allein anhand des HTTP-Status entscheiden, ob sie einen Retry versuchen — das Body-Feld `Code` muss geparst werden.

## Hinweise zur Client-Implementierung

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

Auf drei Dinge solltest du achten:

1. **Nach dem Feld `Code` verzweigen.** `Throttling.User` (Benutzerebene) erholt sich in 1 Sekunde; `Throttling.Api` (API-Ebene) braucht länger; `Throttling.CloudBox` (Ressourcenebene) kann Dutzende Sekunden benötigen.
2. **Produktstandard und tatsächliches Limit unterscheiden.** 100 QPS sind der Standard, aber bestimmte Produkte (ECS Create, RDS, SLB) haben eigene, niedrigere Limits. Pflege die tatsächlichen Werte pro Produkt in `data/aliyun.yaml`.
3. **Nicht auf `Retry-After` verlassen.** Aliyun sendet ihn nicht; das Parsen des Felds `Code` ist der einzige verlässliche Weg.

## Wichtige Unterschiede zu Cloudflare / GitHub

| Feld | Cloudflare | GitHub | Aliyun |
| --- | --- | --- | --- |
| HTTP-Statuscode | 429 | 429 | 400 / 403 |
| Fehlerdetails | Header `Retry-After` | `X-RateLimit-*`-Header | Body-Feld `Code` |
| Einheitliche Quota über alle Produkte? | ja (1200/5 min) | teilweise (core 5000, search 30) | nein (pro Produkt) |

## Referenzlinks

- Rate Limits der ECS-API: <https://help.aliyun.com/document_detail/25485.html>
- Allgemeine OpenAPI-Limits: siehe den Abschnitt „Usage limits“ des jeweiligen Produkts
- Limits der RAM-API: siehe die RAM-Produktdoku

Die konkreten Zahlen muss der CI-Scraper noch in `data/aliyun.yaml` schreiben.

## Quellen

- Allgemeine Doku zu OpenAPI-Rate-Limits: <https://help.aliyun.com/document_detail/146726.html>
- Rate Limits der ECS-API: <https://help.aliyun.com/document_detail/25485.html>
- Limits der RAM-API: siehe den RAM-Dokumentationsindex <https://help.aliyun.com/product/28625.html>
- Limits für CDN-Refresh / Prefetch: <https://help.aliyun.com/document_detail/27256.html>
- Fehlercode-Referenz (`Throttling.*`): <https://help.aliyun.com/document_detail/315526.html>
