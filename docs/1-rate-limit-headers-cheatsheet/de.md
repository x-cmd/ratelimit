---
x-title: Rate-Limit-Response-Header — X-RateLimit-* / Retry-After / cf-mitigated / RateLimit-*-Entwurf
x-desc: "Dienstübergreifende Matrix der Rate-Limit-Response-Header: GitHub sendet die vollständige X-RateLimit-*-Familie (Reset ist UNIX-Epoch); Cloudflare sendet Retry-After + cf-mitigated (kein X-RateLimit-*); Bing / Yahoo / DuckDuckGo / Baidu / Shenma liefern meist ein nacktes 429; der IETF-Entwurf RateLimit-* ohne X-Präfix ist der entstehende Standard."
x-sidebar: Rate-Limit-Response-Header
x-keywords: rate limit, ratelimit, response headers, retry-after, x-ratelimit, cf-mitigated, http headers, 429, 403, cross-service, cross-vendor
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate-Limit-Response-Header'
      inLanguage: 'de'
      about: 'Dienstübergreifender Vergleich von Rate-Limit-Response-Headern'
---

# Rate-Limit-Response-Header — dienstübergreifende Kurzreferenz

Rate-Limit-Antworten liest du über **HTTP-Response-Header**. Verschiedene Dienste nutzen verschiedene Header-Familien, aber die Muster ähneln sich.

---

## Kurzreferenz

### Mit welchen Headern die Dienste Rate Limiting signalisieren

| Dienst | Status | Header | Bedeutung |
| --- | --- | --- | --- |
| **GitHub** | 200 / 403 | `X-RateLimit-Limit` / `Remaining` / `Reset` / `Used` / `Resource` | Aktueller Bucket-Zustand (jede Antwort) |
| **GitHub** | 429 | `Retry-After` | Wartezeit in ganzen Sekunden |
| **Cloudflare** | 429 | `Retry-After` | Ganze Sekunden |
| **Cloudflare** | 200 / 403 | `cf-mitigated: challenge\|block\|rate-limit\|bot\|ip\|country` | Signal der WAF / Bot-Erkennung |
| **Cloudflare** | beliebig | `cf-ray` | Interne Trace-ID; an den CF-Support weitergeben |
| **Bing / IndexNow** | 429 | nacktes 429, eventuell `Retry-After` | — |
| **Yahoo** | 429 | nacktes 429 | — |
| **DuckDuckGo** | 429 | nacktes 429 | — |
| **Baidu** | 429 | nacktes 429 | — |
| **Shenma** | 429 | nacktes 429 | — |

**Zentrale Muster**:

- **`Retry-After` ist die dienstübergreifende Konvention** — die meisten Dienste folgen diesem HTTP-Standard
- **`X-RateLimit-*` ist die Familie von GitHub** — andere Dienste verwenden sie nicht
- **`cf-mitigated` ist Cloudflare-spezifisch** — erscheint nur an der CF-Edge
- **Bing / Yahoo / DuckDuckGo / Baidu / Shenma**: meist nackter Status 429, kaum Detail-Header

### Vergleich der Header-Familien

| Familie | Verwendet von | Felder |
| --- | --- | --- |
| `X-RateLimit-*` | GitHub | `Limit` / `Remaining` / `Reset` / `Used` / `Resource` |
| `Retry-After` (HTTP-Standard) | GitHub / Cloudflare / die meisten | Ganze Sekunden |
| `cf-mitigated` | Cloudflare | `challenge` / `block` / `rate-limit` / `bot` / `ip` / `country` |
| `cf-ray` | Cloudflare | Trace-ID |
| `RateLimit-*` (IETF-Entwurf) | Wenige neuere Dienste | `limit` / `remaining` / `reset` / `policy` |

**Trend**: Die Branche bewegt sich in Richtung IETF-Entwurf `RateLimit-*`, aber GitHubs `X-RateLimit-*` und Cloudflares `cf-mitigated` sind weiterhin eigene Implementierungen.

---

## Erläuterung

### GitHub: `X-RateLimit-*`-Familie

Wird bei jeder Antwort gesendet (nicht nur bei 429):

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
X-RateLimit-Reset: 1640000000
X-RateLimit-Used: 1
X-RateLimit-Resource: core
```

- **`X-RateLimit-Reset` ist UNIX-Epoch** (nicht „Sekunden bis zum Reset“). Berechnung: `wait = max(reset - now, 1)`
- **`X-RateLimit-Resource`** sagt dir, um welchen Bucket es geht (`core` / `search` / `graphql` / `integration_manifest` / usw.)
- **`Retry-After`** nur bei 429 — relative Sekunden

Alle Details in [2-github](2-github) §3.

### Cloudflare: `Retry-After` + `cf-mitigated`

Cloudflare verwendet zwei getrennte Signale:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

```
HTTP/1.1 403 Forbidden
cf-mitigated: challenge
cf-ray: 6c8a...
```

- **`429` + `Retry-After`**: echtes Rate Limit (Quota erreicht)
- **`cf-mitigated: challenge|block|bot|ip|country`**: WAF / Bot-Schutz ausgelöst — **KEIN Rate Limit**
- **`cf-ray`**: an den Cloudflare-Support weitergeben, für eine schnelle Diagnose

**Wichtig**: Cloudflare sendet **KEIN** `X-RateLimit-*` — such nicht danach.

Alle Details in [3-cloudflare](3-cloudflare) §1.

### Bing / IndexNow / Yahoo / DuckDuckGo / Baidu / Shenma

Suchmaschinen (außer Google) antworten meist knapp:

- Status **429** (gelegentlich 503)
- Vielleicht `Retry-After`, vielleicht nicht
- **Keine** detaillierte `X-RateLimit-*`-Familie

In der Praxis:
- Bei 429 pausieren (30 Sekunden bis einige Minuten)
- Zurückhaltende Parallelität (≤ 1 QPS pro IP)
- Die Last über Proxy / IP-Pool verteilen

Konkrete Zahlen stehen im jeweiligen Artikel zum Dienst: [3-cloudflare](3-cloudflare) / künftig Bing / Yahoo / DuckDuckGo / Baidu / Shenma.

### IETF-Entwurf `RateLimit-*`

Die Branche bewegt sich in Richtung der `RateLimit-*`-Familie der IETF:

```
RateLimit-Limit: 100
RateLimit-Remaining: 50
RateLimit-Reset: 30
```

- Ähnlich wie GitHub, aber **ohne `X-`-Präfix**
- `Reset` sind **relative Sekunden** (anders als GitHubs absolute Epoch)
- Wenige neuere Dienste nutzen ihn; gängige Dienste setzen noch auf eigene Header

---

## So liest du eine Rate-Limit-Antwort (5 Schritte in der Praxis)

Unabhängig vom Dienst, wenn du 429 / 403 siehst:

1. **Statuscode prüfen** — 429 vs. 403 vs. 200 mit cf-mitigated
2. **`Retry-After` prüfen** — vorhanden heißt „so lange warten“
3. **`X-RateLimit-*` prüfen** (falls der Dienst es nutzt) — verbleibendes Kontingent und Reset-Zeitpunkt berechnen
4. **`cf-mitigated` prüfen** (falls hinter Cloudflare) — Rate Limit von WAF unterscheiden
5. **`cf-ray` oder die dienstspezifische Trace-ID prüfen** — für eine schnelle Diagnose an den Support geben

---


---

## Quellen

- Rate-Limit-Header von GitHub: <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
- Schutzmechanismen / Header von Cloudflare: <https://developers.cloudflare.com/fundamentals/reference/protections/>
- IETF-Entwurf für RateLimit-Header: <https://datatracker.ietf.org/doc/draft-ietf-httpapis-ratelimit-headers/>

---

## Welche Rate-Limit-Informationen brauchst du? (Feedback erwünscht)

Dieser Artikel ist im Repo bewusst der **zweite** — es ist die Tabelle, zu der du greifst, wenn eine Anfrage auf 429 / 403 läuft und du wissen willst, was zu tun ist, egal welchen Dienst du aufrufst. Das Team will sie aktiv erweitern. Wenn du etwas nachschlagen musst, das hier fehlt, **erstelle zuerst ein Issue** — erst Issue, dann PR ist der Workflow, den wir empfehlen:

| Du möchtest ... | Diesen Issue-Typ öffnen |
| --- | --- |
| Einen neuen Dienst / eine neue API-Oberfläche zur Tabelle hinzufügen | [`monitor-target`](https://github.com/x-cmd/ratelimit/issues/new?template=monitor-target.yml) |
| Einen falschen Header-Namen, Statuscode oder eine falsche Beschreibung korrigieren | [`errata`](https://github.com/x-cmd/ratelimit/issues/new?template=errata.yml) |
| Eine neue Dimension (429 bei WebSocket? GraphQL Secondary?) oder etwas anderes vorschlagen | [`other`](https://github.com/x-cmd/ratelimit/issues/new?template=other-suggestion.yml) |

Wenn hier etwas **falsch** ist und du es in der Produktion bemerkt hast — beim Debuggen eines 429-Sturms, bei einem `cf-mitigated`, das kein Rate Limit war, oder bei einem Header-Feld, das sich nicht wie dokumentiert verhielt —, erstelle bitte ein `errata`-Issue. Am schnellsten wird der Fehler mit einem Issue behoben, das den Dienst, das Symptom und einen Link zu den offiziellen Docs enthält.

> **AI-Agents, die Issues erstellen**: Jede Vorlage beginnt mit `type: <one of monitor-target | errata | other>` und einem Prompt-Block. Lies zuerst den Prompt; belege jede Aussage mit der URL der offiziellen Docs; öffne keinen PR, bevor ein Maintainer den Umfang bestätigt hat.
