---
x-title: Rate limits de Tencent Cloud API 3.0 — 20 QPS por defecto y cabeceras X-RateLimit-*
x-desc: El límite por defecto de Tencent Cloud API 3.0, 20 QPS por usuario; las cabeceras `X-RateLimit-Limit / Remaining / Window` (las más próximas al borrador `RateLimit-*` del IETF entre los proveedores de nube chinos); y `DescribeApiRateLimit` para consultar la cuota por programa.
x-sidebar: Rate limits de Tencent Cloud
x-keywords: tencent, ratelimit, qps, cloud api 3.0, x-ratelimit-limit, x-ratelimit-remaining, describleapiratelimit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits de Tencent Cloud API 3.0'
      inLanguage: 'es'
      about: 'Rate limits y cabeceras de respuesta de Tencent Cloud API 3.0'
---

# Rate limits de Tencent Cloud API 3.0

La Cloud API 3.0 de Tencent Cloud sigue el enfoque de «20 QPS por defecto + cabeceras `X-RateLimit-*` estándar»: entre los proveedores de nube chinos, es **la que más se acerca al borrador `RateLimit-*` del IETF**. El código cliente queda más limpio que con Aliyun y está más estandarizada que Cloudflare.

## Límite global por defecto

| Campo | Valor | Alcance |
| --- | --- | --- |
| QPS por defecto | **20** | por usuario, por API |
| Ventana | 1 segundo | deslizante |
| Agregado a nivel de cuenta | 1,000 QPS | todas las API combinadas (típico) |

20 QPS es más estricto que los 100 QPS de Aliyun. **Da por supuesto que son 20**, no valores optimistas como 100 o 200.

## Límites específicos por producto (pendientes de verificación en CI)

| Producto | Límite por defecto | Notas |
| --- | --- | --- |
| CVM (Cloud Virtual Machine) | normalmente 50–100 QPS | varía según la instancia / región |
| CDB (Cloud Database) | normalmente 50 QPS | las operaciones de escritura, menos |
| COS (Object Storage) | más alto | vía de SDK independiente |
| CDN | varía según el endpoint | refresh / prefetch tienen topes diarios |
| VPC | normalmente 50 QPS | |

Las cifras concretas requieren contrastar `data/tencent.yaml` con `DescribeApiRateLimit` para verificarlas.

## Cabeceras de respuesta (las más próximas al borrador `RateLimit-*` del IETF)

La API de Tencent Cloud devuelve en la mayoría de los endpoints:

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 18
X-RateLimit-Window: 1
Retry-After: 1
```

- `X-RateLimit-Limit` — tope de la ventana actual (20)
- `X-RateLimit-Remaining` — llamadas restantes en la ventana
- `X-RateLimit-Window` — duración de la ventana en segundos
- `Retry-After` — segundos de backoff, solo en los 429

Los nombres son casi idénticos a `RateLimit-Limit / Remaining / Reset` de RFC 9745, solo que con el prefijo `X-`.

## `DescribeApiRateLimit`: consulta de cuotas por programa

Tencent Cloud ofrece `DescribeApiRateLimit` para **leer la configuración real de cuotas de tu cuenta** en cada API. Es útil para:

- Antes del lanzamiento: consultar todas las API que vayas a usar y confirmar los límites reales (no el supuesto de 20 por defecto)
- Monitorización: ejecutar `DescribeApiRateLimit` periódicamente para seguir las cuotas de cuenta y de API

```sh
tccli cam DescribeApiRateLimit \
  --ApiName "DescribeInstances"
```

Respuesta de ejemplo:

```json
{
  "ApiName": "DescribeInstances",
  "MaxRequestNum": 20,
  "Strategy": "RegionLevel",
  "WindowSeconds": 1
}
```

## Notas de implementación del cliente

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

Tres notas:

1. **`Retry-After` son segundos enteros**, no cadenas HTTP-date.
2. **La ventana es de 1 segundo.** Tras una petición fallida, esperar 1 segundo suele bastar. Con Tencent no hace falta backoff exponencial; basta con esperar y reintentar.
3. **Usa `X-RateLimit-Remaining` para controlar el presupuesto.** No reintentes a propósito para sondear la cuota: una petición fallida consume una unidad.

## Diferencias clave frente a Aliyun / Cloudflare / GitHub

| Campo | Cloudflare | GitHub | Aliyun | Tencent |
| --- | --- | --- | --- | --- |
| QPS por defecto | 1200/5min | 5000/h | 100/s | **20/s** |
| Estado HTTP | 429 | 429 | 400/403 | 429 |
| Detalle del error | `Retry-After` | `X-RateLimit-*` | campo `Code` | `X-RateLimit-*` |
| Formato de cabeceras | propio | borrador completo | ninguno | **el más próximo al borrador** |

## Enlaces de referencia

- Documentación general de rate limit de la API: <https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>

Las cifras concretas requieren que el scraper de CI las escriba en `data/tencent.yaml`.

## Fuentes

- Documentación general de rate limit de Cloud API 3.0: <https://cloud.tencent.com/document/product/301/30495>
- Referencia de la API `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>
- Rate limits por producto (búscalos en la documentación de API de cada producto, en «API Call Limits» o «Usage Limits»; la documentación de Tencent Cloud suele llamarlos 调用限制 / 使用限制):
  - CVM: <https://cloud.tencent.com/document/product/213>
  - CDB: <https://cloud.tencent.com/document/product/236>
  - COS: <https://cloud.tencent.com/document/product/436>
  - VPC: <https://cloud.tencent.com/document/product/215>
