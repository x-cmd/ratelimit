---
x-title: x-cmd/ratelimit — przegląd
x-desc: Zestawienie rate limitów API i limitów przydziałów w Cloudflare, Aliyun, Tencent Cloud, GitHub, Vercel i BandwagonHost. Jak korzystać z danych, jak czytać schemat YAML i jak zorganizowane są artykuły o poszczególnych dostawcach. **Niezależne od projektu; zweryfikowane tam, gdzie to zaznaczono.**
x-sidebar: Przegląd x-cmd/ratelimit
x-keywords: ratelimit, rate limit, limit zapytań API, api quota, qps, rpm, x-cmd/ratelimit, vendor api, github rate limit, cloudflare rate limit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'x-cmd/ratelimit — rate limity API dostawców'
      inLanguage: 'pl'
      about: 'Zestawienie rate limitów API dostawców'
---

# x-cmd/ratelimit — przegląd

Zestawienie rate limitów API i limitów przydziałów w usługach, z których zespół korzysta najczęściej. Przeznaczone dla inżynierów, którzy wiedzą już, czym jest rate limiting, i potrzebują samych parametrów — szczegóły znajdziesz w artykułach o poszczególnych dostawcach, a wersję do odczytu maszynowego od razu w `data/<vendor>.yaml`.

Ta strona to jednostronicowe podsumowanie. Poniższe artykuły wyjaśniają dokładniej, *jak* zorganizowane są dane, *jak* wyglądają rate limity u każdego dostawcy i *jak* obsługiwać je w kodzie klienta (backoff, parsowanie nagłówków, strategie awaryjne).

## Czym jest to repozytorium

- **Ściągawka dla inżynierów.** Trafiasz tu, żeby sprawdzić „limit API Cloudflare na użytkownika” albo „co uruchamia secondary rate limit na GitHubie”. Dane strukturalne są w `data/<vendor>.yaml`, a artykuły o dostawcach w `docs/`.
- **Odświeżalne ze źródeł.** Każdy plik YAML ma flagę `verified` i adres URL `docs_source`. Planowane zadanie workflow będzie cyklicznie pobierać oficjalną dokumentację, porównywać ją z YAML i otwierać PR, gdy liczby u źródła się zmienią.
- **Dwie licencje.** Kod, teksty i skrypty na Apache 2.0 (`LICENSE`). Tabele danych w `data/` na CC-BY-4.0 (`LICENSE-data`) — wymagane podanie autorstwa, użycie komercyjne dozwolone.

## Uwzględnieni dostawcy

| Dostawca | Zakres | Status | Artykuł |
| --- | --- | --- | --- |
| **GitHub** | REST + GraphQL + Actions + secondary + **5 sposobów pobierania (release / HTML / archive / raw / CDN)** | zweryfikowano 2024-11 | [`2-github`](./2-github.en.md) |
| Cloudflare | REST API + limity HTTP per produkt | niezweryfikowano | [`3-cloudflare`](./3-cloudflare.en.md) |
| 阿里云 (Aliyun) | QPS OpenAPI per produkt | niezweryfikowano | [`4-aliyun`](./4-aliyun.en.md) |
| 腾讯云 (Tencent Cloud) | Cloud API 3.0 | niezweryfikowano | [`5-tencent`](./5-tencent.en.md) |
| Vercel | Function / Edge + REST API | niezweryfikowano | [`6-vercel`](./6-vercel.en.md) |
| BandwagonHost | Limity na poziomie VPS | niezweryfikowano | [`7-bandwagonhost`](./7-bandwagonhost.en.md) |
| Wielu dostawców | Nagłówki HTTP rate limit, backoff | n/a | [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) |

## Jak korzystać

### Bezpośrednie wyszukiwanie w YAML

Źródłem prawdy są dane w formacie YAML.

```sh
# Cloudflare per-user REST API quota
yq '.plans[].api_rate_limit' data/cloudflare.yaml

# GitHub REST authenticated quota
yq '.plans[] | select(.name == "Authenticated via PAT (REST)") | .api_rate_limit' data/github.yaml

# All vendors' header conventions at a glance
yq '.header_conventions' data/*.yaml
```

`yq` jest wygodne, ale niekonieczne; YAML bez problemu sparsujesz w Pythonie, Ruby albo za pomocą `awk`.

### Szczegółowe artykuły o dostawcach

Każdy dostawca ma osobny artykuł z praktycznymi wzorcami właściwymi dla niego (semantyka nagłówków, konwencje kodów błędów, pułapki):

- [`2-github`](./2-github.en.md) — rate limity REST + GraphQL + Actions + Search + secondary, semantyka nagłówków.
- [`3-cloudflare`](./3-cloudflare.en.md) — limit REST, różnica między `cf-mitigated` a 429.
- [`4-aliyun`](./4-aliyun.en.md) — QPS otwartego API na użytkownika, schemat kodów błędów `Throttling.*`.
- [`5-tencent`](./5-tencent.en.md) — Cloud API 3.0, nagłówki `X-RateLimit-*`, `DescribeApiRateLimit`.
- [`6-vercel`](./6-vercel.en.md) — limity Function / Edge Function, domyślne 1 RPS dla REST API, nagłówki RFC 9745.
- [`7-bandwagonhost`](./7-bandwagonhost.en.md) — blokada portu 25 na VPS, limity transferu, limity połączeń.
- [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) — konwencje nagłówków HTTP rate limit u różnych dostawców, z odsyłaczami do artykułów o nich.

## Status weryfikacji

Dopóki nie powstanie scraper w CI, każdy plik YAML ma flagę `verified`. `github.yaml` jest zweryfikowany (2024-11); pozostałe mają `verified: false` i czekają na pierwsze uruchomienie scrapera. Przed zmianą flagi zespół ręcznie sprawdza dane.

## Co czytać dalej

- [`RATELIMIT-RESEARCH.md`](../../RATELIMIT-RESEARCH.md) — notatki robocze, w tym co zespół zweryfikował, a co jeszcze czeka.
- [`SKILL.md`](../../SKILL.md) — przepisy dla agentów AI.
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — jak dodać nowego dostawcę lub poprawić istniejący wpis.

## Źródła

Ten artykuł korzysta ze źródeł dotyczących dostawców, wymienionych w każdym z artykułów 1–7. Standardy wspólne dla dostawców:

- IETF RFC 9745 (szkic nagłówka RateLimit-*, sfinalizowany w 2024):
  <https://datatracker.ietf.org/doc/rfc9745/>
- RFC 6585 (pochodzenie Retry-After):
  <https://datatracker.ietf.org/doc/html/rfc6585>
