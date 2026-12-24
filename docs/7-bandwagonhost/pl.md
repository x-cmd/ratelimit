---
x-title: Rate limity BandwagonHost — port VPS, limity transferu i połączeń
x-desc: "Odpowiedniki rate limitów na poziomie VPS w BandwagonHost: domyślnie zablokowany wychodzący port 25 (SMTP), miesięczne limity transferu, prędkość portu sieciowego, miękkie limity równoległych połączeń i brak publicznej tabeli rate limitów API."
x-sidebar: Rate limity BandwagonHost
x-keywords: bandwagonhost, vps, port 25, smtp bandwidth, limit połączeń, it7 networks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limity BandwagonHost'
      inLanguage: 'pl'
      about: 'Odpowiedniki rate limitów na poziomie VPS w BandwagonHost'
---

# Rate limity BandwagonHost — port VPS, limity transferu i połączeń

BandwagonHost (obecnie część IT7 Networks) to **dostawca hostingu VPS**, a nie usługa API. Pojęcie „rate limit”, które sprawdza się przy Cloudflare / GitHubie / Vercel, nie do końca tu pasuje — są za to ograniczenia na poziomie połączeń i ruchu wychodzącego, które *faktycznie* odczuwa się jak rate limity, jeśli Twoje obciążenie się o nie ociera.

## Wychodzący port 25 (SMTP) — główne ograniczenie

| Obszar | Limit | Uwagi |
| --- | --- | --- |
| Wychodzące TCP/25 (SMTP) | **domyślnie zablokowane** | Wszystkie plany VPS, zgodnie z TOS BandwagonHost |

Ruch wychodzący SMTP to najczęstszy powód, dla którego na instancjach VPS BandwagonHost „serwer pocztowy nie może wysłać maila”. Blokada ma chronić pulę adresów IP przed wykorzystaniem jako źródło spamu.

**Obejścia:**

1. **Poproś pomoc techniczną o odblokowanie.** Uzasadnij zastosowanie (maile transakcyjne znanej aplikacji, nie masowa wysyłka). BandwagonHost rozpatruje prośby i odblokowuje indywidualnie dla klienta. To najczystsza droga.

2. **Skorzystaj z dostawcy poczty transakcyjnej.** SendGrid, Mailgun, Postmark, Amazon SES — wszyscy udostępniają endpointy SMTP, z którymi Twój VPS łączy się na porcie 587 (lub 465 z TLS), który **nie** jest zablokowany. Dostawca sam dostarcza pocztę do odbiorców.

3. **Skorzystaj z dostawcy opartego na API.** Mailgun / Postmark / SendGrid / SES mają API HTTP, które w ogóle nie używają SMTP. Twój VPS wykonuje wywołanie HTTPS, a dostawca dostarcza maila.

Jeśli naprawdę potrzebujesz bezpośredniego wychodzącego SMTP, **poproś o odblokowanie** — obchodzenie blokady przez niestandardowe porty lub relay SMTP przez Gmail jest zawodne i ryzykowne pod względem TOS.

## Limity transferu

| Poziom planu | Miesięczny ruch wychodzący | Port sieciowy |
| --- | --- | --- |
| Podstawowy VPS (1 GB RAM, 20 GB SSD) | 1 TB / miesiąc | 1 Gbps |
| Średni VPS (2 GB RAM, 40 GB SSD) | 2 TB / miesiąc | 1 Gbps |
| Plany specjalne / większe | różnie | 10 Gbps (niektóre) |

To **miękkie limity** — BandwagonHost powiadomi Cię, gdy się do nich zbliżysz, i w większych planach może naliczyć opłatę za przekroczenie. Twarde dławienie nie jest typowe.

Jeśli z VPS BandwagonHost obsługujesz duży ruch (publiczna usługa, hosting dużych plików), monitoruj miesięczny transfer i planuj z uwzględnieniem limitu.

## Równoległe połączenia

| Obszar | Limit | Uwagi |
| --- | --- | --- |
| Równoległe połączenia TCP na VPS | różnie, miękki limit | Zależy od planu; brak opublikowanej twardej liczby |

BandwagonHost nie publikuje limitu połączeń dla poszczególnych planów. W praktyce wąskim gardłem jest zwykle:

- RAM VPS-a (każde połączenie zajmuje część stanu w jądrze).
- Prędkość współdzielonego portu (1 Gbps = ~10k równoległych żądań/s przy HTTP/1.1 keepalive).

Jeśli Twoje obciążenie trafia na wąskie gardło połączeń, **przejdź na większy plan VPS**, zamiast liczyć na podniesienie jakiegoś konkretnego limitu.

## API panelu sterowania

Panel klienta BandwagonHost (w którym zarządzasz instancjami VPS) ma własne rate limity wewnętrznego API, ale są one **nieudokumentowane**, a automatyzacja z ich użyciem jest **odradzana**. TOS wprost mówi, że zautomatyzowany dostęp do panelu klienta jest weryfikowany ręcznie.

Do programowego zarządzania instancjami VPS BandwagonHost **użyj API SolusVM** (backend ich panelu sterowania), jeśli jest dostępne w Twoim planie, albo **użyj SSH i narzędzi do zarządzania konfiguracją** (Ansible, SaltStack, zwykły bash), żeby wykonać pracę lokalnie na samym VPS.

## Czego NIE obejmują rate limity BandwagonHost

Ten artykuł nie obejmuje:

- Ochrony DDoS (zgłoszenia nadużyć są rozpatrywane na podstawie TOS BandwagonHost indywidualnie).
- Ruchu przychodzącego (bez limitu; to normalne u dostawcy hostingu).
- Limitów CPU / RAM (to specyfikacja planu VPS, a nie rate limity).
- Limitów I/O dysku (zależą od planu).

To inne zagadnienia; szczegóły znajdziesz w TOS BandwagonHost i porównaniu planów.

## Źródła

- Regulamin usługi (blokada portu 25, limity transferu, egzekwowanie TOS):
  <https://bandwagonhost.com/terms.php>
- Plany i cennik (limity transferu i prędkość portu dla poziomów):
  <https://bandwagonhost.com/cart.php>
- Informacje o sieci i centrach danych:
  <https://bandwagonhost.com/>
- SolusVM API (backend panelu sterowania) — dokumentacja zewnętrzna:
  <https://docs.solusvm.com/>
- IT7 Networks (firma macierzysta):
  <https://www.it7.net/>

**Status weryfikacji**: czeka na scraper w CI. Blokada portu 25 i limity transferu wynikają z TOS; liczby dla poszczególnych planów trzeba porównać z aktualną stroną koszyka.
