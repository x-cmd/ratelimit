---
x-title: Rate limits de Cloudflare — 1200/5min/token + matriz estado × cf-mitigated
x-desc: "Rate limits de Cloudflare: REST API 1200/5min por token + límites HTTP por producto (Workers/KV/R2/D1). Cómo interpretar el par (código de estado, cabecera cf-mitigated): 429 + Retry-After = rate limit; 403 + cf-mitigated = bloqueo de WAF / Bot."
x-sidebar: Rate limits de Cloudflare
x-keywords: cloudflare, rate limit, ratelimit, qps, cuota de api, workers, plan gratuito, cf-mitigated, retry-after, 429, 403
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits de Cloudflare'
      inLanguage: 'es'
      about: 'Rate limits de la API de Cloudflare y de cada producto'
---

# Rate limits de Cloudflare — referencia rápida (código de estado + cf-mitigated)

---

## 1. Cuota de la REST API

| Plan | Cuota |
| --- | --- |
| Free | 1200 peticiones / 5 min / API token |
| Pro | 1200 peticiones / 5 min / API token |
| Business | 1200 peticiones / 5 min / API token |
| Enterprise | Personalizada |

**La unidad es el API token, no la cuenta de Cloudflare**:

- Un **API token** es lo que creas en [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) — la mayoría de scripts y llamadas con curl lo usan. Cada token puede tener su propio alcance (p. ej., «este solo lee DNS, aquel escribe en Workers»), revocarse individualmente o ser de solo lectura.
- Un token = una cuota independiente. Dos tokens = dos bolsas de cuota.
- Da a cada job de CI su propio token — así un job descontrolado no deja sin cuota a todos los demás.
- La Global API Key (heredada, de integraciones anteriores a 2024) es una única clave compartida — por eso los CI antiguos reciben 429.

Fuente: [developers.cloudflare.com/fundamentals/api/reference/limits/](https://developers.cloudflare.com/fundamentals/api/reference/limits/)

---

## 2. Límites HTTP por producto (independientes de la cuota de la REST API)

| Producto | Free | Pro | Business |
| --- | --- | --- | --- |
| Peticiones HTTP / zona / día | 100K | 10M / mes | 100M / mes |
| Peticiones de Workers / día | 100K | 1M / mes | 20M / mes |
| Peticiones de Pages | Ilimitadas (tope de ancho de banda) | Ilimitadas (tope de ancho de banda) | Ilimitadas (tope de ancho de banda) |
| Lecturas de KV / día | 100K | 10M | 100M |
| Escrituras de KV / día | 1K | 1M | 10M |
| Borrados de KV / día | 1K | 1M | 10M |
| Operaciones de R2 / mes | 10M (Class A) | 50M | Personalizado |
| Lecturas de D1 / día | 5M | 5B filas / mes | Personalizado |

Workers / KV / R2 / D1 tienen contadores por producto, **independientes** de la cuota de la REST API. Gastar Workers no afecta a la cuota de API. En Enterprise todo es personalizado: habla con ventas.

Fuentes: [Workers](https://developers.cloudflare.com/workers/platform/limits/) · [KV](https://developers.cloudflare.com/kv/platform/limits/) · [R2](https://developers.cloudflare.com/r2/platform/limits/) · [D1](https://developers.cloudflare.com/d1/platform/limits/)

---

## 3. Cabeceras de respuesta clave

| Cabecera | Significado | Cuándo |
| --- | --- | --- |
| `Retry-After` | Segundos enteros; espera ese tiempo antes de reintentar | En los 429 |
| `cf-mitigated` | Consulta la sección 5 | Distintos casos de WAF / cuota |
| `cf-ray` | ID de traza interno de CF; facilítalo al contactar con el soporte de CF | En cualquier error |
| `cf-cache-status` | Acierto / fallo de caché | En cualquier respuesta |

Cloudflare **NO** emite `X-RateLimit-*` / `X-RateLimit-Reset` como hace GitHub. **429 + `Retry-After` es la única señal fiable de rate limit**.

Comparación entre servicios en [1-rate-limit-headers-cheatsheet](1-rate-limit-headers-cheatsheet) §1.

---

## 4. Gestión en el cliente

```python
import time
import random

def call_cloudflare(url, token, max_retries=5):
    for attempt in range(max_retries):
        r = requests.get(url, headers={"Authorization": f"Bearer {token}"})

        if r.status_code == 429:
            # Rate limit — honor Retry-After, back off
            wait = int(r.headers.get("Retry-After", "60"))
            time.sleep(wait + random.uniform(0, 5))
            continue

        if "cf-mitigated" in r.headers:
            # WAF / Bot — don't auto-retry; change pattern or IP
            raise AbuseDetected(r.headers["cf-mitigated"])

        return r

    raise RateLimitExceeded()
```

Puntos clave:

1. **`429`: respeta `Retry-After` estrictamente** — no reintentes antes de ese momento.
2. **Cualquier `cf-mitigated`: no reintentes automáticamente** — el WAF funciona por patrones; mismo patrón = mismo bloqueo.
3. **`429`: backoff exponencial con jitter** — para evitar el efecto thundering herd.
4. **Aislamiento en CI con varios token** — cada token es una bolsa de cuota independiente.
5. **Monitoriza la proporción de `cf-mitigated`** — un pico indica que ha cambiado el patrón del cliente o la reputación de la IP, no que haya un problema de cuota.

---

## 5. status × cf-mitigated — cómo interpretar una respuesta

| Estado HTTP | `cf-mitigated` | Significado | Solución |
| --- | --- | --- | --- |
| `429` | (ninguna) | **Cuota de la REST API** (1200/5min/token) | Reducir el ritmo + `Retry-After` |
| `429` | `rate-limit` | **Regla de rate limit de la zona** | Reducir el ritmo + `Retry-After` |
| `403` | `challenge` | **Challenge del WAF** | Resolver / cambiar de patrón |
| `403` | `block` | **Bloqueo directo del WAF** | Cambiar de cadencia + UA / IP |
| `403` | `bot` | **Se activó Bot Management** | Igual que `block` |
| `403` | `ip` | **Regla basada en IP** | Rotar la IP |
| `403` | `country` | **Regla basada en país** | Rotar la IP |
| `200` | `challenge` | **Página de JS challenge** (HTML) | Ejecutar el JS en un navegador headless |

**Qué significa cada respuesta**:

- **`429` + (ninguna)** — se ha alcanzado de verdad la cuota de la REST API. La solución detallada está en la sección 4.
- **`429` + `rate-limit`** — regla de rate limit de la zona, no la cuota de la cuenta.
- **`403` + `challenge`** — challenge del WAF (CAPTCHA / JS). Resuélvelo o cambia el patrón del cliente.
- **`403` + `block`** — bloqueo directo del WAF, sin vía de recuperación. Hay que cambiar de patrón o de IP.
- **`403` + `bot`** — se activó Bot Management (el producto antibots de Cloudflare, más agresivo que el WAF); requiere Enterprise / Super Bot Fight Mode.
- **`403` + `ip` / `country`** — se activó una regla de IP / país. Rota la IP o el punto de salida.
- **`200` + `challenge`** — página de JS challenge de Bot Management (HTML con JS incrustado). Los navegadores headless pueden ejecutarlo; `curl` / `requests`, no.

**Por qué te bloquea Cloudflare**: Cloudflare no la tiene tomada contigo. **Cloudflare protege a sus clientes (los sitios web que usan Cloudflare) del tráfico sospechoso.** Esos clientes pagan precisamente para que sus sitios atiendan «solo a humanos reales». WAF / Bot Management protege ese valor. A ti (el cliente que hace las llamadas) te bloquean porque el patrón de tu cliente activó la capa de protección que Cloudflare puso para los sitios web. Una vez que lo entiendes, «reducir el ritmo + cambiar de UA + cambiar de IP» no es un atajo: es lo que Cloudflare quiso fomentar al diseñar el sistema.

**Qué lo activa** (heurísticas; CF no publica umbrales exactos):

- **User-Agent** — `python-requests/2.31.0`, `curl/8.4.0`, etc. son señales evidentes. Los navegadores reales envían `Mozilla/5.0 ...`.
- **Cadencia** — intervalos perfectos de 1 segundo, sin la variación propia de un humano.
- **QPS por IP** — QPS alto y sostenido contra el mismo endpoint.
- **Huellas de navegador headless** — plugins ausentes, fuentes ausentes, canvas / WebGL anómalos.
- **Reputación de la IP** — IP de centros de datos, nodos de salida de Tor, proxies residenciales con mal historial.

**`challenge` frente a `block`**:

- **`challenge`** — Cloudflare te presenta un CAPTCHA o un JS challenge. **Si lo resuelves, normalmente puedes continuar.**
- **`block`** — Cloudflare bloquea directamente, sin vía de recuperación. **Tienes que cambiar el patrón del cliente o la IP.**

**Páginas de JS challenge**: Cloudflare devuelve `200 OK` con un HTML de aspecto normal que contiene un JS challenge incrustado. El cliente debe ejecutar el JS para calcular una cookie (`cf_clearance`) que deja pasar las peticiones siguientes. Los navegadores headless (puppeteer / playwright) pueden ejecutarlo porque tienen motor JS integrado. `curl` / `requests` no pueden por defecto porque carecen de motor JS. Usa `cloudscraper` / `undetected-chromedriver` o desiste.

---
