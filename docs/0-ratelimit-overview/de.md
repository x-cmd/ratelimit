---
x-title: x-cmd/ratelimit — Überblick
x-desc: "Referenz zu API-Rate-Limits und Quota-Obergrenzen bei Cloudflare, Aliyun, Tencent Cloud, GitHub, Vercel und BandwagonHost. Wie du die Daten nutzt, wie du das YAML-Schema liest und wie die Artikel pro Anbieter aufgebaut sind. **Projektunabhängig; verifiziert, wo gekennzeichnet.**"
x-sidebar: x-cmd/ratelimit Überblick
x-keywords: ratelimit, rate limit, api quota, qps, rpm, x-cmd/ratelimit, vendor api, github rate limit, cloudflare rate limit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'x-cmd/ratelimit — API-Rate-Limits der Anbieter'
      inLanguage: 'de'
      about: 'Referenz zu API-Rate-Limits der Anbieter'
---

# x-cmd/ratelimit — Überblick

Eine Referenz zu API-Rate-Limits und Quota-Obergrenzen der Dienste, die das Team am häufigsten nutzt. Gedacht für Entwickler, die bereits wissen, was Rate Limiting ist, und nur die Parameter brauchen — Details findest du in den Artikeln zu den einzelnen Anbietern, oder du springst direkt zu `data/<vendor>.yaml` für die maschinenlesbare Version.

Diese Seite ist die einseitige Zusammenfassung. Die folgenden Artikel erklären ausführlicher, *wie* die Daten strukturiert sind, *wie* die Rate Limits der einzelnen Anbieter aussehen (*what*) und *wie* du Rate Limits im Client-Code behandelst (Backoff, Header-Parsing, Fallback-Strategien).

## Was dieses Repo ist

- **Schnellreferenz für Entwickler.** Du bist hier, um „Cloudflares API-Quota pro Benutzer“ oder „GitHubs Auslöser für Secondary Rate Limits“ nachzuschlagen. Die strukturierten Daten liegen unter `data/<vendor>.yaml`, die Artikel pro Anbieter unter `docs/`.
- **Aus den Originalquellen aktualisierbar.** Jede YAML-Datei enthält ein `verified`-Flag und eine `docs_source`-URL. Ein zukünftiger Workflow-Job ruft die offiziellen Docs regelmäßig neu ab, vergleicht sie mit dem YAML und öffnet einen PR, wenn sich die Zahlen an der Quelle ändern.
- **Zwei Lizenzen.** Code, Texte und Skripte stehen unter Apache 2.0 (`LICENSE`). Die Datentabellen unter `data/` stehen unter CC-BY-4.0 (`LICENSE-data`) — Namensnennung erforderlich, kommerzielle Nutzung erlaubt.

## Abgedeckte Anbieter

| Anbieter | Oberfläche | Status | Artikel |
| --- | --- | --- | --- |
| **GitHub** | REST + GraphQL + Actions + secondary + **5 Download-Strategien (release / HTML / archive / raw / CDN)** | verifiziert 2024-11 | [`2-github`](./2-github.en.md) |
| Cloudflare | REST API + HTTP-Obergrenzen pro Produkt | nicht verifiziert | [`3-cloudflare`](./3-cloudflare.en.md) |
| 阿里云 (Aliyun) | OpenAPI-QPS pro Produkt | nicht verifiziert | [`4-aliyun`](./4-aliyun.en.md) |
| 腾讯云 (Tencent Cloud) | Cloud API 3.0 | nicht verifiziert | [`5-tencent`](./5-tencent.en.md) |
| Vercel | Function / Edge + REST API | nicht verifiziert | [`6-vercel`](./6-vercel.en.md) |
| BandwagonHost | Obergrenzen auf VPS-Ebene | nicht verifiziert | [`7-bandwagonhost`](./7-bandwagonhost.en.md) |
| Anbieterübergreifend | HTTP-Rate-Limit-Header, Backoff | n/a | [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) |

## So nutzt du die Daten

### Direkt im YAML nachschlagen

Die Daten in YAML sind die maßgebliche Quelle.

```sh
# Cloudflare per-user REST API quota
yq '.plans[].api_rate_limit' data/cloudflare.yaml

# GitHub REST authenticated quota
yq '.plans[] | select(.name == "Authenticated via PAT (REST)") | .api_rate_limit' data/github.yaml

# All vendors' header conventions at a glance
yq '.header_conventions' data/*.yaml
```

`yq` ist praktisch, aber nicht erforderlich; YAML lässt sich problemlos mit Python, Ruby oder `awk` parsen.

### Vertiefung in den Anbieter-Artikeln

Jeder Anbieter hat einen eigenen Artikel mit praktischen, anbieterspezifischen Mustern (Header-Semantik, Konventionen für Fehlercodes, Fallstricke):

- [`2-github`](./2-github.en.md) — REST + GraphQL + Actions + Search + Secondary Rate Limits, Header-Semantik.
- [`3-cloudflare`](./3-cloudflare.en.md) — REST-Quota, Unterschied zwischen `cf-mitigated` und 429.
- [`4-aliyun`](./4-aliyun.en.md) — QPS pro Benutzer der Open API, das Fehlercode-Schema `Throttling.*`.
- [`5-tencent`](./5-tencent.en.md) — Cloud API 3.0, `X-RateLimit-*`-Header, `DescribeApiRateLimit`.
- [`6-vercel`](./6-vercel.en.md) — Quotas für Function / Edge Function, REST-API-Standard von 1 RPS, Header nach RFC 9745.
- [`7-bandwagonhost`](./7-bandwagonhost.en.md) — Sperre von VPS-Port 25, Bandbreiten-Obergrenzen, Verbindungslimits.
- [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) — Konventionen für HTTP-Rate-Limit-Header bei verschiedenen Anbietern, mit Querverweisen zu den Anbieter-Artikeln.

## Verifizierungsstatus

Bis der CI-Scraper gebaut ist, trägt jede YAML-Datei ein `verified`-Flag. `github.yaml` ist verifiziert (2024-11); die übrigen stehen auf `verified: false` und warten auf den ersten Scraper-Lauf. Das Team prüft manuell gegen, bevor es das Flag umsetzt.

## Weiterlesen

- [`RATELIMIT-RESEARCH.md`](../../RATELIMIT-RESEARCH.md) — Arbeitsnotizen, darunter was das Team verifiziert hat und was noch offen ist.
- [`SKILL.md`](../../SKILL.md) — Rezepte für AI-Agents.
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — so trägst du einen neuen Anbieter bei oder korrigierst einen bestehenden Eintrag.

## Quellen

Dieser Artikel verweist auf die anbieterspezifischen Quellen, die in den Artikeln 1–7 jeweils aufgeführt sind. Anbieterübergreifende Standards:

- IETF RFC 9745 (Entwurf für RateLimit-*-Header, finalisiert 2024): <https://datatracker.ietf.org/doc/rfc9745/>
- RFC 6585 (Ursprung von Retry-After): <https://datatracker.ietf.org/doc/html/rfc6585>
