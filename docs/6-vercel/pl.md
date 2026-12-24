---
x-title: Rate limity Vercel — wykonania funkcji, limity edge, REST API
x-desc: Limity funkcji / edge functions w planach Vercel (100 GB-hr/mo Hobby, 1 TB-hr/mo Pro), domyślne 1 RPS dla REST API, nagłówki `ratelimit-*` małymi literami zgodne z RFC 9745 oraz jak projektować z uwzględnieniem limitów wykonywania funkcji.
x-sidebar: Rate limity Vercel
x-keywords: vercel, ratelimit, gb-hr, serverless function, edge function, bandwidth, deployments, rfc 9745
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limity Vercel'
      inLanguage: 'pl'
      about: 'Rate limity funkcji, edge i API Vercel'
---

# Rate limity Vercel — wykonania funkcji, limity edge, REST API

Vercel wygląda inaczej niż dostawcy tacy jak Cloudflare czy GitHub, u których na pierwszym miejscu stoją rate limity API. Główne ograniczenia to **budżet wykonywania funkcji** (pamięć × czas × wywołania) i **transfer**, a rate limit API jest drugorzędny.

## Limity produktów w poszczególnych planach

| Limit | Hobby (darmowy) | Pro | Enterprise |
| --- | --- | --- | --- |
| Wykonania funkcji serverless | 100 GB-hr / miesiąc | 1,000 GB-hr / miesiąc | indywidualnie |
| Timeout funkcji serverless (domyślny) | 10s | 60s | 900s |
| Wywołania edge functions | 500,000 / miesiąc | 5,000,000 / miesiąc | indywidualnie |
| Rozmiar kodu edge function | 1 MB | 4 MB | indywidualnie |
| Transfer (Fast Data Transfer) | 100 GB / miesiąc | 1 TB / miesiąc | indywidualnie |
| Minuty buildu | 100 / miesiąc | 400 / miesiąc | indywidualnie |
| Deploymenty (produkcyjne) | 100 / dzień | 3,000 / dzień | indywidualnie |
| Deploymenty preview | bez limitu | bez limitu | bez limitu |

Powyższe liczby to opublikowane limity planów według wiedzy z danych treningowych; zweryfikuj je na `vercel.com/docs/concepts/limits/overview`.

## Czym są „GB-godziny”

Limit wykonywania w Vercel mierzony jest w **GB-godzinach**, zdefiniowanych tak:

```
GB-hours = (memory in GB) × (execution time in hours)
         × (number of invocations)
```

Przykład: funkcja z 1 GB pamięci, wykonana 100,000 razy po średnio 1 sekundę:

```
1 GB × (1 / 3600) hours × 100,000 invocations
= 27.78 GB-hours
```

Limit planu Hobby, czyli 100 GB-godzin, zmieściłby ~3.6× takie obciążenie. Plan Pro: 36×.

## Vercel REST API

| Obszar | Domyślnie | Na |
| --- | --- | --- |
| Vercel REST API | 1 żądanie / s | token |

Większość endpointów REST Vercel ma tę samą wartość domyślną. Endpointy wsadowe (`/v13/bulk-deployments` itd.) zwykle pozwalają na więcej. Samo API opisane jest pod `vercel.com/docs/rest-api`.

## Nagłówki wysyłane przez Vercel

REST API Vercel używa nazw nagłówków `RateLimit-*` pisanych małymi literami, zgodnie ze szkicem IETF (RFC 9745):

```http
ratelimit-limit: 60
ratelimit-remaining: 59
ratelimit-reset: 60
retry-after: 60
```

To najczystszy format nagłówków spośród dostawców w tym repozytorium — `retry-after` podany jest w sekundach (liczba całkowita), a `ratelimit-*` dokładnie odpowiada szkicowi IETF.

## Praktyczne wzorce

### Dobór pamięci i timeoutu do budżetu

Jeśli masz plan Hobby (100 GB-hr/mo) i spodziewasz się 1M wywołań miesięcznie:

```
Memory × Time_per_invocation × 1M ≤ 100 GB-hours
```

Dla 1M wywołań i 100 GB-hr:

```
Memory × Time ≤ 3.6 × 10⁻⁴ GB-hour
         = 1.3 second-GB per invocation

So a 256 MB function with 5s timeout = 1.28 GB-second,
which would exhaust budget at ~78k invocations/month.
A 128 MB function with 2s timeout = 0.256 GB-second, good
for ~390k invocations/month.
```

Kompromis: mniej pamięci = niższy koszt wywołania, ale większe ryzyko awarii OOM na ścieżkach pamięciożernych.

### Odróżnianie „przekroczony limit Hobby” od „błędu w kodzie”

Vercel zwraca:
- HTTP 402 przy przekroczeniu limitu planu (100 GB-hr w Hobby).
- HTTP 500 przy błędach w kodzie funkcji.
- HTTP 504 przy timeoutach funkcji.

To rozróżnienie jest kluczowe: powiadomienie o błędzie w kodzie powinno trafić do dyżurnego, a o przekroczeniu limitu planu — do zespołu rozliczeń / wzrostu.

### Edge Functions a Serverless Functions

To **osobne limity**. Projekt na planie Hobby ma:
- 100 GB-hr/mo dla Serverless Functions (Node.js / Python / Go / itd.)
- 500,000 wywołań/mo dla Edge Functions (izolaty V8)

Edge Functions są tańsze w przeliczeniu na wywołanie, ale mają twardy limit 1MB na rozmiar kodu i inny model wykonywania. Używaj Edge Functions do middleware działającego w czasie żądania (autoryzacja, routing, przydział do testów A/B), a Serverless Functions do ścieżek wymagających obliczeń (przetwarzanie obrazów, generowanie PDF).

## Czego ten artykuł NIE obejmuje

- Ochrony DDoS Vercel (osobna warstwa).
- Limitów cache obrazów buildu.
- Limitów retencji logów.

To inne tematy; zajrzyj do dokumentacji Vercel.

## Źródła

- Przegląd limitów (funkcje / Edge / transfer / build / deploy):
  <https://vercel.com/docs/concepts/limits/overview>
- REST API:
  <https://vercel.com/docs/rest-api>
- Cennik:
  <https://vercel.com/pricing>
- Runtime Vercel Edge Functions:
  <https://vercel.com/docs/functions/edge-functions>
- Serverless Functions:
  <https://vercel.com/docs/functions/serverless-functions>
