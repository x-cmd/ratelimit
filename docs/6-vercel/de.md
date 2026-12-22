---
x-title: Vercel Rate Limits — Function-Ausführungen, Edge-Quotas, REST API
x-desc: "Vercels Function- / Edge-Function-Quotas je Plan (100 GB-hr/Monat bei Hobby, 1 TB-hr/Monat bei Pro), Standard der REST API von 1 RPS, kleingeschriebene `ratelimit-*`-Header nach RFC 9745 und wie du mit den Limits für Function-Ausführungen planst."
x-sidebar: Vercel Rate Limits
x-keywords: vercel, ratelimit, gb-hr, serverless function, edge function, bandwidth, deployments, rfc 9745
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Vercel Rate Limits'
      inLanguage: 'de'
      about: 'Rate Limits für Vercel Functions, Edge und API'
---

# Vercel Rate Limits — Function-Ausführungen, Edge-Quotas, REST API

Vercel ist anders aufgebaut als Anbieter wie Cloudflare oder GitHub, bei denen das API-Rate-Limit im Vordergrund steht. Die primären Beschränkungen sind das **Budget für Function-Ausführungen** (Speicher × Zeit × Aufrufe) und die **Bandbreite**, das API-Rate-Limit ist zweitrangig.

## Produktlimits je Plan

| Limit | Hobby (kostenlos) | Pro | Enterprise |
| --- | --- | --- | --- |
| Ausführungen von Serverless Functions | 100 GB-hr / Monat | 1,000 GB-hr / Monat | individuell |
| Timeout von Serverless Functions (Standard) | 10s | 60s | 900s |
| Aufrufe von Edge Functions | 500,000 / Monat | 5,000,000 / Monat | individuell |
| Codegröße von Edge Functions | 1 MB | 4 MB | individuell |
| Bandbreite (Fast Data Transfer) | 100 GB / Monat | 1 TB / Monat | individuell |
| Build-Minuten | 100 / Monat | 400 / Monat | individuell |
| Deployments (Produktion) | 100 / Tag | 3,000 / Tag | individuell |
| Preview-Deployments | unbegrenzt | unbegrenzt | unbegrenzt |

Die obigen Zahlen sind die veröffentlichten Plan-Limits nach dem Wissensstand der Trainingsdaten; prüfe sie gegen `vercel.com/docs/concepts/limits/overview`.

## „GB-Stunden“ verstehen

Vercels Ausführungs-Quota wird in **GB-Stunden** gemessen, definiert als:

```
GB-hours = (memory in GB) × (execution time in hours)
         × (number of invocations)
```

Beispiel: eine Function mit 1 GB Speicher, 100,000-mal ausgeführt mit durchschnittlich je 1 Sekunde:

```
1 GB × (1 / 3600) hours × 100,000 invocations
= 27.78 GB-hours
```

Die Quota von 100 GB-Stunden im Hobby-Plan würde etwa das 3,6-Fache dieser Last abdecken. Pro-Plan: das 36-Fache.

## Vercel REST API

| Oberfläche | Standard | Pro |
| --- | --- | --- |
| Vercel REST API | 1 Request / s | Token |

Die meisten REST-Endpunkte von Vercel teilen diesen Standard. Batch-Endpunkte (`/v13/bulk-deployments` usw.) erlauben typischerweise mehr. Die API selbst ist unter `vercel.com/docs/rest-api` dokumentiert.

## Header, die Vercel sendet

Die REST API von Vercel verwendet die kleingeschriebene `RateLimit-*`-Benennung, passend zum IETF-Entwurf (RFC 9745):

```http
ratelimit-limit: 60
ratelimit-remaining: 59
ratelimit-reset: 60
retry-after: 60
```

Das ist das sauberste Header-Format aller Anbieter in diesem Repo — `retry-after` wird in Sekunden angegeben (Ganzzahl), `ratelimit-*` folgt exakt dem IETF-Entwurf.

## Muster aus der Praxis

### Speicher und Timeout passend zum Budget wählen

Wenn du im Hobby-Plan bist (100 GB-hr/Monat) und 1M Aufrufe/Monat erwartest:

```
Memory × Time_per_invocation × 1M ≤ 100 GB-hours
```

Für 1M Aufrufe und 100 GB-hr:

```
Memory × Time ≤ 3.6 × 10⁻⁴ GB-hour
         = 1.3 second-GB per invocation

So a 256 MB function with 5s timeout = 1.28 GB-second,
which would exhaust budget at ~78k invocations/month.
A 128 MB function with 2s timeout = 0.256 GB-second, good
for ~390k invocations/month.
```

Der Kompromiss: weniger Speicher = geringere Kosten pro Aufruf, aber höheres Risiko von OOM-Abstürzen auf speicherintensiven Pfaden.

### „Hobby-Limit überschritten“ und „Codefehler“ unterscheiden

Vercel liefert:
- HTTP 402, wenn die Plan-Obergrenze überschritten ist (100 GB-hr bei Hobby).
- HTTP 500 bei Fehlern im Function-Code.
- HTTP 504 bei Function-Timeouts.

Diese Unterscheidung ist essenziell: Eine Meldung zu einem Codefehler sollte die Rufbereitschaft alarmieren; eine Meldung über eine überschrittene Plan-Obergrenze sollte das Billing- / Growth-Team informieren.

### Edge Functions vs. Serverless Functions

Das sind **getrennte Quotas**. Ein Projekt im Hobby-Plan hat:
- 100 GB-hr/Monat für Serverless Functions (Node.js / Python / Go / usw.)
- 500,000 Aufrufe/Monat für Edge Functions (V8-Isolates)

Edge Functions sind pro Aufruf günstiger, haben aber ein hartes Codegrößenlimit von 1MB und ein anderes Laufzeitmodell. Nutze Edge Functions für Middleware zur Request-Zeit (Auth, Routing, Zuordnung für A/B-Tests) und Serverless Functions für rechenintensive Pfade (Bildverarbeitung, PDF-Erzeugung).

## Was dieser Artikel NICHT behandelt

- Vercels DDoS-Schutz (separate Schicht).
- Limits für das Caching von Build-Images.
- Quotas für die Log-Aufbewahrung.

Das sind andere Themen; siehe die Vercel-Doku.

## Quellen

- Übersicht der Limits (Function / Edge / Bandbreite / Build / Deploy): <https://vercel.com/docs/concepts/limits/overview>
- REST API: <https://vercel.com/docs/rest-api>
- Preise: <https://vercel.com/pricing>
- Runtime der Vercel Edge Functions: <https://vercel.com/docs/functions/edge-functions>
- Serverless Functions: <https://vercel.com/docs/functions/serverless-functions>
