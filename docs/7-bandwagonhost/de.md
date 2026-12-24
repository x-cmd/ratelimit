---
x-title: BandwagonHost Rate Limits — VPS-Port, Bandbreite und Verbindungsobergrenzen
x-desc: "Die Entsprechungen zu Rate Limits auf VPS-Ebene bei BandwagonHost: ausgehender Port 25 (SMTP) standardmäßig gesperrt, monatliche Bandbreiten-Obergrenzen, Portgeschwindigkeit, weiche Limits für gleichzeitige Verbindungen und das Fehlen einer öffentlichen Tabelle mit API-Rate-Limits."
x-sidebar: BandwagonHost Rate Limits
x-keywords: bandwagonhost, vps, port 25, smtp bandwidth, connection limit, it7 networks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'BandwagonHost Rate Limits'
      inLanguage: 'de'
      about: 'Entsprechungen zu Rate Limits auf VPS-Ebene bei BandwagonHost'
---

# BandwagonHost Rate Limits — VPS-Port, Bandbreite und Verbindungsobergrenzen

BandwagonHost (inzwischen Teil von IT7 Networks) ist ein **VPS-Hosting-Anbieter**, kein API-Dienst. Die Sichtweise „Rate Limit“, die für Cloudflare / GitHub / Vercel funktioniert, passt hier nicht ganz — stattdessen gibt es Beschränkungen auf Verbindungsebene und für ausgehenden Traffic, die sich *durchaus* wie Rate Limits anfühlen, wenn deine Last an sie stößt.

## Ausgehender Port 25 (SMTP) — die wichtigste Beschränkung

| Oberfläche | Limit | Anmerkungen |
| --- | --- | --- |
| Ausgehend TCP/25 (SMTP) | **standardmäßig gesperrt** | Alle VPS-Pläne, gemäß den TOS von BandwagonHost |

Ausgehendes SMTP ist der mit Abstand häufigste Grund, warum Leute auf VPS-Instanzen von BandwagonHost in „der Mailserver kann keine E-Mails senden“ laufen. Die Sperre soll verhindern, dass der IP-Bereich als Spam-Quelle missbraucht wird.

**Workarounds:**

1. **Entsperrung beim Support beantragen.** Begründe den Anwendungsfall (Transaktions-E-Mails für eine bekannte Anwendung, keine Massenmails). BandwagonHost prüft und entsperrt für jeden Kunden einzeln. Das ist der sauberste Weg.

2. **Einen Anbieter für Transaktions-E-Mails nutzen.** SendGrid, Mailgun, Postmark, Amazon SES — alle bieten SMTP-Endpunkte, mit denen sich dein VPS über Port 587 (oder 465 mit TLS) verbindet, der **nicht** gesperrt ist. Die eigentliche Zustellung an die Empfänger übernimmt dann der Anbieter.

3. **Einen API-basierten Anbieter nutzen.** Mailgun / Postmark / SendGrid / SES haben alle HTTP-APIs, die ganz ohne SMTP auskommen. Dein VPS macht einen HTTPS-Aufruf, der Anbieter stellt die E-Mail zu.

Wenn du wirklich direktes ausgehendes SMTP brauchst, **beantrage die Entsperrung** — die Sperre über eigene Ports oder ein SMTP-Relay über Gmail zu umgehen, ist fragil und auch mit Blick auf die TOS heikel.

## Bandbreiten-Obergrenzen

| Plan-Stufe | Monatlicher ausgehender Traffic | Netzwerkport |
| --- | --- | --- |
| Einstiegs-VPS (1 GB RAM, 20 GB SSD) | 1 TB / Monat | 1 Gbps |
| Mittelklasse-VPS (2 GB RAM, 40 GB SSD) | 2 TB / Monat | 1 Gbps |
| Spezielle / größere Pläne | variiert | 10 Gbps (teilweise) |

Das sind **weiche Obergrenzen** — BandwagonHost benachrichtigt dich, wenn du dich dem Limit näherst, und berechnet bei größeren Plänen eventuell die Überschreitung. Hartes Drosseln ist nicht üblich.

Wenn du von einem VPS bei BandwagonHost erheblichen Traffic auslieferst (öffentlich erreichbarer Dienst, Hosting großer Dateien), überwache den monatlichen Transfer und plane mit der Obergrenze.

## Gleichzeitige Verbindungen

| Oberfläche | Limit | Anmerkungen |
| --- | --- | --- |
| Gleichzeitige TCP-Verbindungen pro VPS | variiert, weiche Obergrenze | Planabhängig; keine veröffentlichte feste Zahl |

BandwagonHost veröffentlicht keine Verbindungsobergrenze pro Plan. In der Praxis liegt der Engpass meist bei:

- Dem RAM des VPS (jede Verbindung belegt etwas Kernel-State).
- Der Geschwindigkeit des geteilten Ports (1 Gbps = ~10k gleichzeitige Requests/s bei HTTP/1.1-Keepalive).

Wenn deine Last an einen Verbindungsengpass stößt, **wechsle auf einen größeren VPS-Plan**, statt darauf zu warten, dass eine bestimmte Obergrenze angehoben wird.

## API des Control Panels

Der Kundenbereich von BandwagonHost (in dem du deine VPS-Instanzen verwaltest) hat eigene interne API-Rate-Limits, die aber **undokumentiert** sind, und **von Automatisierung wird abgeraten**. Die TOS weisen ausdrücklich darauf hin, dass automatisierte Zugriffe auf den Kundenbereich manuell geprüft werden.

Zur programmatischen Verwaltung von VPS-Instanzen bei BandwagonHost **nutze die SolusVM API** (das Backend des Control Panels), sofern in deinem Plan verfügbar, oder **nutze SSH und Tools für Konfigurationsmanagement** (Ansible, SaltStack, reines bash), um die Arbeit lokal auf dem VPS selbst zu erledigen.

## Worum es bei den Rate Limits von BandwagonHost NICHT geht

Dieser Artikel behandelt nicht:

- DDoS-Schutz (Abuse-Meldungen werden gemäß den TOS von BandwagonHost im Einzelfall bearbeitet).
- Eingehenden Traffic (keine Obergrenze; das ist bei einem Hosting-Anbieter normal).
- CPU- / RAM-Limits (das sind Spezifikationen des VPS-Plans, keine Rate Limits).
- Limits für Storage-I/O (planabhängig).

Das sind andere Fragen; Details findest du in den TOS und im Planvergleich von BandwagonHost.

## Quellen

- Nutzungsbedingungen (Sperre von Port 25, Bandbreiten-Obergrenzen, Durchsetzung der TOS): <https://bandwagonhost.com/terms.php>
- Pläne und Preise (Bandbreiten-Obergrenzen und Portgeschwindigkeit je Stufe): <https://bandwagonhost.com/cart.php>
- Informationen zu Netzwerk und Rechenzentren: <https://bandwagonhost.com/>
- SolusVM API (Backend des Control Panels) — Dokumentation von Dritten: <https://docs.solusvm.com/>
- IT7 Networks (Mutterunternehmen): <https://www.it7.net/>

**Verifizierungsstatus**: CI-Scraper ausstehend. Die Sperre von Port 25 und die Bandbreiten-Obergrenzen stammen aus den TOS; die Zahlen pro Plan müssen gegen die aktuelle Warenkorbseite geprüft werden.
