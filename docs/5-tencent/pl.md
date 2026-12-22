---
x-title: Rate limity Tencent Cloud API 3.0 — domyślne 20 QPS i nagłówki X-RateLimit-*
x-desc: Domyślne 20 QPS na użytkownika w Tencent Cloud API 3.0; nagłówki `X-RateLimit-Limit / Remaining / Window` (spośród chińskich dostawców chmury najbliższe szkicowi IETF `RateLimit-*`); oraz `DescribeApiRateLimit` do programowego sprawdzania limitów.
x-sidebar: Rate limity Tencent Cloud
x-keywords: tencent, ratelimit, qps, cloud api 3.0, x-ratelimit-limit, x-ratelimit-remaining, describleapiratelimit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limity Tencent Cloud API 3.0'
      inLanguage: 'pl'
      about: 'Rate limity i nagłówki odpowiedzi Tencent Cloud API 3.0'
---

# Rate limity Tencent Cloud API 3.0

Cloud API 3.0 od Tencent Cloud stosuje podejście „domyślne 20 QPS + standardowe nagłówki `X-RateLimit-*`” — spośród chińskich dostawców chmury jest to **najbliższy odpowiednik szkicu IETF `RateLimit-*`**. Kod klienta jest czystszy niż w przypadku Aliyun, a całość bardziej ustandaryzowana niż w Cloudflare.

## Domyślny limit globalny

| Pole | Wartość | Zakres |
| --- | --- | --- |
| Domyślny QPS | **20** | na użytkownika, na API |
| Okno | 1 sekunda | przesuwne |
| Łącznie na konto | 1,000 QPS | wszystkie API razem (typowo) |

20 QPS to ostrzejszy limit niż 100 QPS w Aliyun. **Domyślnie zakładaj 20**, a nie optymistyczne wartości typu 100 czy 200.

## Limity poszczególnych produktów (czekają na weryfikację w CI)

| Produkt | Domyślny limit | Uwagi |
| --- | --- | --- |
| CVM (Cloud Virtual Machine) | zwykle 50–100 QPS | zależy od instancji / regionu |
| CDB (Cloud Database) | zwykle 50 QPS | operacje zapisu niżej |
| COS (Object Storage) | wyższy | osobna ścieżka SDK |
| CDN | zależy od endpointu | odświeżanie / prefetch mają limity dzienne |
| VPC | zwykle 50 QPS | |

Konkretne liczby z `data/tencent.yaml` trzeba zweryfikować za pomocą `DescribeApiRateLimit`.

## Nagłówki odpowiedzi (najbliższe szkicowi IETF `RateLimit-*`)

Większość endpointów Tencent Cloud API zwraca:

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 18
X-RateLimit-Window: 1
Retry-After: 1
```

- `X-RateLimit-Limit` — pułap bieżącego okna (20)
- `X-RateLimit-Remaining` — pozostałe wywołania w oknie
- `X-RateLimit-Window` — długość okna w sekundach
- `Retry-After` — sekundy backoffu, tylko przy 429

Nazwy są niemal identyczne z `RateLimit-Limit / Remaining / Reset` z RFC 9745, tyle że z prefiksem `X-`.

## `DescribeApiRateLimit`: programowe sprawdzanie limitów

Tencent Cloud udostępnia `DescribeApiRateLimit`, żeby **odczytać faktyczną konfigurację limitów Twojego konta** dla każdego API. Przydaje się to:

- Przed uruchomieniem: odpytaj każde API, z którego skorzystasz, i potwierdź faktyczne limity (zamiast zakładać domyślne 20)
- W monitoringu: cyklicznie uruchamiaj `DescribeApiRateLimit`, żeby śledzić limity na poziomie konta i API

```sh
tccli cam DescribeApiRateLimit \
  --ApiName "DescribeInstances"
```

Przykładowa odpowiedź:

```json
{
  "ApiName": "DescribeInstances",
  "MaxRequestNum": 20,
  "Strategy": "RegionLevel",
  "WindowSeconds": 1
}
```

## Uwagi o implementacji klienta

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

Trzy uwagi:

1. **`Retry-After` to całkowita liczba sekund**, a nie ciąg w formacie HTTP-date.
2. **Okno trwa 1 sekundę.** Po pojedynczym nieudanym żądaniu zwykle wystarczy odczekać 1 sekundę. Exponential backoff nie jest przy Tencent potrzebny; proste sleep + retry działa.
3. **Śledź budżet za pomocą `X-RateLimit-Remaining`.** Nie badaj limitu ponowieniami — nieudane żądanie zużywa jedną jednostkę limitu.

## Kluczowe różnice względem Aliyun / Cloudflare / GitHuba

| Pole | Cloudflare | GitHub | Aliyun | Tencent |
| --- | --- | --- | --- | --- |
| Domyślny QPS | 1200/5min | 5000/h | 100/s | **20/s** |
| Status HTTP | 429 | 429 | 400/403 | 429 |
| Szczegóły błędu | `Retry-After` | `X-RateLimit-*` | Pole `Code` | `X-RateLimit-*` |
| Format nagłówków | własny | pełny szkic | brak | **najbliższy szkicowi** |

## Przydatne linki

- Ogólna dokumentacja rate limitów API: <https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>

Konkretne liczby musi zapisać do `data/tencent.yaml` scraper w CI.

## Źródła

- Ogólna dokumentacja rate limitów Cloud API 3.0:
  <https://cloud.tencent.com/document/product/301/30495>
- Opis API `DescribeApiRateLimit`:
  <https://cloud.tencent.com/document/api/306/7234>
- Rate limity poszczególnych produktów (szukaj w dokumentacji API produktu pod „API Call Limits” lub „Usage Limits” — w dokumentacji Tencent Cloud sekcje te zwykle nazywają się 调用限制 / 使用限制):
  - CVM: <https://cloud.tencent.com/document/product/213>
  - CDB: <https://cloud.tencent.com/document/product/236>
  - COS: <https://cloud.tencent.com/document/product/436>
  - VPC: <https://cloud.tencent.com/document/product/215>
