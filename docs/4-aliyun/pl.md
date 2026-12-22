---
x-title: Rate limity Aliyun OpenAPI — domyślne 100 QPS i kody błędów Throttling
x-desc: Domyślny rate limit Aliyun OpenAPI 100 QPS na użytkownika; niższe limity dla wybranych produktów (ECS/RAM/CDN); niezgodne z RFC 6585 kody błędów `Throttling.User / Throttling.Api / Throttling.CloudBox`; uwagi o implementacji klienta.
x-sidebar: Rate limity Aliyun
x-keywords: aliyun, ratelimit, qps, openapi, throttling, kod błędu, ecs, ram, cdn
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limity Aliyun OpenAPI'
      inLanguage: 'pl'
      about: 'Rate limity i kody błędów Aliyun OpenAPI per produkt'
---

# Rate limity Aliyun OpenAPI

Rate limiting w Aliyun różni się od tego w Cloudflare i na GitHubie w jednej kluczowej kwestii: **brak standardowego nagłówka `Retry-After` z RFC 6585**. Aliyun ma własny schemat kodów błędów wskazujący, który poziom limitu został osiągnięty, a klient musi parsować treść odpowiedzi, żeby obsłużyć każdy z nich.

## Domyślny limit globalny

| Pole | Wartość | Zakres |
| --- | --- | --- |
| Domyślny QPS | **100** | na użytkownika, na API |
| Okno | 1 sekunda | przesuwne |

Większość endpointów OpenAPI trzyma się tej wartości. Ale **niektóre API publikują niższy, własny limit** — nie możesz zakładać, że „100 QPS obowiązuje wszędzie”.

## Limity poszczególnych produktów (czekają na weryfikację w CI)

| Produkt / API | Domyślny limit | Uwagi |
| --- | --- | --- |
| ECS `CreateInstance` | 60 / minutę | Operacje tworzenia mają zwykle niższy limit |
| ECS `RunCommand` | niższy | Wykonywanie poleceń podlega dodatkowym rygorom |
| RAM (użytkownicy / grupy) | różnie | RAM ma zwykle własny limit |
| Odświeżanie / prefetch CDN | 100 / dzień na domenę | Operacje zapisu mają limity dzienne |

> ⚠️ Wszystkie powyższe liczby mają status `verified: false` — przed publikacją scraper w CI musi pobrać oficjalną dokumentację każdego produktu i je porównać. **Przed uruchomieniem integracji zawsze sprawdź aktualną stronę produktu.**

## Schemat kodów błędów (nie RFC 6585)

Aliyun OpenAPI NIE zwraca HTTP 429 przy rate limicie. Zamiast tego zwraca `HTTP 400` lub `HTTP 403`, a pole `Code` w treści odpowiedzi mówi, który poziom został osiągnięty:

```json
{
  "RequestId": "...",
  "HostId": "...",
  "Code": "Throttling.User",
  "Message": "..."
}
```

Trzy wartości `Code`:

| Code | Przyczyna |
| --- | --- |
| `Throttling.User` | Osiągnięty limit użytkownika |
| `Throttling.Api` | Osiągnięty globalny limit API (inni tenanci też go wysycają) |
| `Throttling.CloudBox` | Osiągnięty limit instancji / regionu |

**Kluczowa pułapka**: klient nie może zdecydować o ponowieniu na podstawie samego statusu HTTP — musi sparsować pole `Code` z treści.

## Uwagi o implementacji klienta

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

Na trzy rzeczy zwróć uwagę:

1. **Rozgałęziaj logikę według pola `Code`.** `Throttling.User` (poziom użytkownika) mija po 1 sekundzie; `Throttling.Api` (poziom API) wymaga dłuższego czekania; `Throttling.CloudBox` (poziom zasobu) może wymagać kilkudziesięciu sekund.
2. **Odróżniaj domyślny limit od faktycznego.** 100 QPS to wartość domyślna, ale niektóre produkty (ECS Create, RDS, SLB) mają własne, niższe limity. Utrzymuj faktyczne wartości per produkt w `data/aliyun.yaml`.
3. **Nie polegaj na `Retry-After`.** Aliyun go nie wysyła; jedyna pewna droga to parsowanie pola `Code`.

## Kluczowe różnice względem Cloudflare / GitHuba

| Pole | Cloudflare | GitHub | Aliyun |
| --- | --- | --- | --- |
| Kod statusu HTTP | 429 | 429 | 400 / 403 |
| Szczegóły błędu | Nagłówek `Retry-After` | Nagłówki `X-RateLimit-*` | Pole `Code` w treści |
| Jednolity limit dla wszystkich produktów? | tak (1200/5min) | częściowo (core 5000, search 30) | nie (per produkt) |

## Przydatne linki

- Rate limity API ECS: <https://help.aliyun.com/document_detail/25485.html>
- Ogólne limity OpenAPI: sekcja „Usage limits” każdego produktu
- Limity API RAM: dokumentacja produktu RAM

Konkretne liczby musi zapisać do `data/aliyun.yaml` scraper w CI.

## Źródła

- Ogólna dokumentacja rate limitów OpenAPI:
  <https://help.aliyun.com/document_detail/146726.html>
- Rate limity API ECS:
  <https://help.aliyun.com/document_detail/25485.html>
- Limity API RAM: spis dokumentacji produktu RAM
  <https://help.aliyun.com/product/28625.html>
- Limity odświeżania / prefetch CDN:
  <https://help.aliyun.com/document_detail/27256.html>
- Opis kodów błędów (`Throttling.*`):
  <https://help.aliyun.com/document_detail/315526.html>
