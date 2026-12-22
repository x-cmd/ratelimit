---
x-title: Rate limits de Aliyun OpenAPI — 100 QPS por defecto y los códigos de error Throttling
x-desc: El rate limit por defecto de Aliyun OpenAPI, 100 QPS por usuario; límites más bajos por producto (ECS/RAM/CDN); los códigos de error ajenos a RFC 6585 `Throttling.User / Throttling.Api / Throttling.CloudBox`; notas de implementación del cliente.
x-sidebar: Rate limits de Aliyun
x-keywords: aliyun, ratelimit, qps, openapi, throttling, código de error, ecs, ram, cdn
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits de Aliyun OpenAPI'
      inLanguage: 'es'
      about: 'Rate limits por producto y códigos de error de Aliyun OpenAPI'
---

# Rate limits de Aliyun OpenAPI

El rate limiting de Aliyun se diferencia del de Cloudflare y GitHub en un aspecto clave: **no hay cabecera `Retry-After` estándar de RFC 6585**. Aliyun usa un esquema propio de códigos de error para distinguir qué nivel de rate limit se ha alcanzado, y los clientes deben analizar el cuerpo de la respuesta para gestionar cada nivel.

## Límite global por defecto

| Campo | Valor | Alcance |
| --- | --- | --- |
| QPS por defecto | **100** | por usuario, por API |
| Ventana | 1 segundo | deslizante |

La mayoría de los endpoints de OpenAPI siguen este valor por defecto. Pero **algunas API publican un límite específico más bajo**: no puedes dar por hecho que «100 QPS se aplica a todo».

## Límites específicos por producto (pendientes de verificación en CI)

| Producto / API | Límite por defecto | Notas |
| --- | --- | --- |
| ECS `CreateInstance` | 60 / minuto | Las operaciones de creación suelen tener límites más bajos |
| ECS `RunCommand` | más bajo | La ejecución de comandos tiene controles adicionales |
| RAM (usuarios / grupos) | variable | RAM suele tener su propia cuota |
| CDN refresh / prefetch | 100 / día por dominio | Las operaciones de escritura tienen topes diarios |

> ⚠️ Todas las cifras anteriores están marcadas como `verified: false`: el scraper de CI debe obtener la documentación oficial de cada producto y contrastarlas antes de publicar. **Verifica siempre en la página vigente del producto antes de lanzar la integración.**

## Esquema de códigos de error (no es RFC 6585)

Aliyun OpenAPI NO devuelve HTTP 429 por rate limiting. Cuando se activa, devuelve `HTTP 400` o `HTTP 403`, y el campo `Code` del cuerpo de la respuesta indica qué nivel se alcanzó:

```json
{
  "RequestId": "...",
  "HostId": "...",
  "Code": "Throttling.User",
  "Message": "..."
}
```

Los tres valores de `Code`:

| Code | Causa |
| --- | --- |
| `Throttling.User` | Se alcanzó el rate limit por usuario |
| `Throttling.Api` | Se alcanzó el rate limit global de la API (otros tenants también están al máximo) |
| `Throttling.CloudBox` | Se alcanzó el rate limit por instancia / por región |

**Trampa principal**: los clientes no pueden decidir si reintentar basándose solo en el estado HTTP; hay que analizar el campo `Code` del cuerpo.

## Notas de implementación del cliente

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

Tres cosas a tener en cuenta:

1. **Bifurca según el campo `Code`.** `Throttling.User` (nivel de usuario) se recupera en 1 segundo; `Throttling.Api` (nivel de API) necesita más tiempo; `Throttling.CloudBox` (nivel de recurso) puede requerir decenas de segundos.
2. **Distingue entre el valor por defecto y el límite real.** 100 QPS es el valor por defecto, pero algunos productos (ECS Create, RDS, SLB) tienen límites propios más bajos. Mantén los valores reales de cada producto en `data/aliyun.yaml`.
3. **No dependas de `Retry-After`.** Aliyun no la emite; analizar el campo `Code` es la única vía fiable.

## Diferencias clave frente a Cloudflare / GitHub

| Campo | Cloudflare | GitHub | Aliyun |
| --- | --- | --- | --- |
| Código de estado HTTP | 429 | 429 | 400 / 403 |
| Detalle del error | cabecera `Retry-After` | cabeceras `X-RateLimit-*` | campo `Code` del cuerpo |
| ¿Cuota uniforme entre productos? | sí (1200/5min) | parcial (core 5000, search 30) | no (por producto) |

## Enlaces de referencia

- Rate limits de la API de ECS: <https://help.aliyun.com/document_detail/25485.html>
- Límites generales de OpenAPI: consulta la sección «Usage limits» de cada producto
- Límites de la API de RAM: consulta la documentación del producto RAM

Las cifras concretas requieren que el scraper de CI las escriba en `data/aliyun.yaml`.

## Fuentes

- Documentación general de rate limit de OpenAPI: <https://help.aliyun.com/document_detail/146726.html>
- Rate limits de la API de ECS: <https://help.aliyun.com/document_detail/25485.html>
- Límites de la API de RAM: consulta el índice de documentación del producto RAM <https://help.aliyun.com/product/28625.html>
- Límites de CDN refresh / prefetch: <https://help.aliyun.com/document_detail/27256.html>
- Referencia de códigos de error (`Throttling.*`): <https://help.aliyun.com/document_detail/315526.html>
