---
x-title: Cabeceras de respuesta de rate limit — X-RateLimit-* / Retry-After / cf-mitigated / borrador RateLimit-*
x-desc: "Matriz de cabeceras de rate limit entre servicios: GitHub envía la familia X-RateLimit-* completa (Reset es epoch UNIX); Cloudflare envía Retry-After + cf-mitigated (sin X-RateLimit-*); Bing / Yahoo / DuckDuckGo / Baidu / Shenma suelen devolver un 429 sin más; el borrador RateLimit-* del IETF es el estándar emergente sin prefijo X."
x-sidebar: Cabeceras de rate limit
x-keywords: rate limit, ratelimit, cabeceras de respuesta, retry-after, x-ratelimit, cf-mitigated, cabeceras http, 429, 403, entre servicios, entre proveedores
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Cabeceras de respuesta de rate limit'
      inLanguage: 'es'
      about: 'Comparación de cabeceras de respuesta de rate limit entre servicios'
---

# Cabeceras de respuesta de rate limit — referencia rápida entre servicios

Lee las respuestas de rate limit mediante las **cabeceras de respuesta HTTP**. Cada servicio usa una familia de cabeceras distinta, pero los patrones son similares.

---

## Referencia rápida

### Qué cabeceras usa cada servicio para señalar el rate limiting

| Servicio | Estado | Cabecera | Significado |
| --- | --- | --- | --- |
| **GitHub** | 200 / 403 | `X-RateLimit-Limit` / `Remaining` / `Reset` / `Used` / `Resource` | Estado actual del bucket (en cada respuesta) |
| **GitHub** | 429 | `Retry-After` | Segundos enteros que hay que esperar |
| **Cloudflare** | 429 | `Retry-After` | Segundos enteros |
| **Cloudflare** | 200 / 403 | `cf-mitigated: challenge\|block\|rate-limit\|bot\|ip\|country` | Señal de detección de WAF / Bot |
| **Cloudflare** | cualquiera | `cf-ray` | ID de traza interno; dáselo al soporte de CF |
| **Bing / IndexNow** | 429 | 429 sin más, quizá `Retry-After` | — |
| **Yahoo** | 429 | 429 sin más | — |
| **DuckDuckGo** | 429 | 429 sin más | — |
| **Baidu** | 429 | 429 sin más | — |
| **Shenma** | 429 | 429 sin más | — |

**Patrones clave**:

- **`Retry-After` es la convención común entre servicios** — la mayoría sigue este estándar HTTP
- **`X-RateLimit-*` es la familia de GitHub** — otros servicios no la usan
- **`cf-mitigated` es específica de Cloudflare** — solo aparece en el edge de CF
- **Bing / Yahoo / DuckDuckGo / Baidu / Shenma**: casi siempre solo el estado 429, con pocas cabeceras de detalle

### Comparación de familias de cabeceras

| Familia | La usan | Campos |
| --- | --- | --- |
| `X-RateLimit-*` | GitHub | `Limit` / `Remaining` / `Reset` / `Used` / `Resource` |
| `Retry-After` (estándar HTTP) | GitHub / Cloudflare / la mayoría | Segundos enteros |
| `cf-mitigated` | Cloudflare | `challenge` / `block` / `rate-limit` / `bot` / `ip` / `country` |
| `cf-ray` | Cloudflare | ID de traza |
| `RateLimit-*` (borrador IETF) | Algunos servicios nuevos | `limit` / `remaining` / `reset` / `policy` |

**Tendencia**: la industria avanza hacia el borrador `RateLimit-*` del IETF, pero `X-RateLimit-*` de GitHub y `cf-mitigated` de Cloudflare siguen siendo implementaciones propias.

---

## Explicación detallada

### GitHub: familia `X-RateLimit-*`

Se envía en todas las respuestas (no solo en los 429):

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
X-RateLimit-Reset: 1640000000
X-RateLimit-Used: 1
X-RateLimit-Resource: core
```

- **`X-RateLimit-Reset` es un epoch UNIX** (no «segundos hasta el reinicio»). Calcula: `wait = max(reset - now, 1)`
- **`X-RateLimit-Resource`** te indica qué bucket es (`core` / `search` / `graphql` / `integration_manifest` / etc.)
- **`Retry-After`** solo en los 429 — segundos relativos

Todos los detalles en [2-github](2-github) §3.

### Cloudflare: `Retry-After` + `cf-mitigated`

Cloudflare usa dos señales independientes:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

```
HTTP/1.1 403 Forbidden
cf-mitigated: challenge
cf-ray: 6c8a...
```

- **`429` + `Retry-After`**: rate limit real (cuota alcanzada)
- **`cf-mitigated: challenge|block|bot|ip|country`**: se activó el WAF / Bot — **NO es rate limit**
- **`cf-ray`**: dáselo al soporte de Cloudflare para un diagnóstico rápido

**Importante**: Cloudflare **NO** envía `X-RateLimit-*` — no pierdas el tiempo buscándolas.

Todos los detalles en [3-cloudflare](3-cloudflare) §1.

### Bing / IndexNow / Yahoo / DuckDuckGo / Baidu / Shenma

Los buscadores (salvo Google) casi no dan información:

- Estado **429** (a veces 503)
- Puede que haya `Retry-After`, puede que no
- **Sin** la familia detallada `X-RateLimit-*`

En la práctica:
- Ante un 429, espera (de 30 s a unos minutos)
- Concurrencia conservadora (≤ 1 QPS por IP)
- Usa un proxy / pool de IP para repartir la carga

Las cifras concretas están en el artículo de cada servicio: [3-cloudflare](3-cloudflare) / futuros Bing / Yahoo / DuckDuckGo / Baidu / Shenma.

### Borrador `RateLimit-*` del IETF

La industria avanza hacia la familia `RateLimit-*` del IETF:

```
RateLimit-Limit: 100
RateLimit-Remaining: 50
RateLimit-Reset: 30
```

- Parecida a la de GitHub, pero **sin el prefijo `X-`**
- `Reset` son **segundos relativos** (a diferencia del epoch absoluto de GitHub)
- La usan algunos servicios nuevos; los principales siguen con cabeceras propias

---

## Cómo leer una respuesta de rate limit (5 pasos en la práctica)

Sea cual sea el servicio, cuando veas un 429 / 403:

1. **Revisa el código de estado** — 429, 403 o 200 con cf-mitigated
2. **Revisa `Retry-After`** — si está presente, significa «espera este tiempo»
3. **Revisa `X-RateLimit-*`** (si el servicio la usa) — calcula la cuota restante y el reinicio
4. **Revisa `cf-mitigated`** (si hay Cloudflare delante) — distingue un rate limit del WAF
5. **Revisa `cf-ray` o el ID de traza del servicio** — dáselo al soporte para un diagnóstico rápido

---


---

## Fuentes

- Cabeceras de rate limit de GitHub: <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
- Protecciones / cabeceras de Cloudflare: <https://developers.cloudflare.com/fundamentals/reference/protections/>
- Borrador de cabeceras RateLimit del IETF: <https://datatracker.ietf.org/doc/draft-ietf-httpapis-ratelimit-headers/>

---

## ¿Qué consulta de rate limit necesitas? (queremos tu opinión)

Este artículo es el **segundo** del repositorio a propósito: es la tabla a la que acudes cuando una petición devuelve 429 / 403 y quieres saber qué hacer, sea cual sea el servicio que estés llamando. El equipo quiere seguir ampliándola. Si necesitas una consulta que no está cubierta aquí, **abre primero un issue** — el flujo que recomendamos es primero el issue y después el PR:

| Quieres... | Abre este tipo de issue |
| --- | --- |
| Añadir un nuevo servicio / superficie de API a la tabla | [`monitor-target`](https://github.com/x-cmd/ratelimit/issues/new?template=monitor-target.yml) |
| Corregir un nombre de cabecera, código de estado o descripción erróneos | [`errata`](https://github.com/x-cmd/ratelimit/issues/new?template=errata.yml) |
| Proponer una nueva dimensión (¿429 en WebSocket? ¿GraphQL secondary?) o cualquier otra cosa | [`other`](https://github.com/x-cmd/ratelimit/issues/new?template=other-suggestion.yml) |

Si algo de aquí está **mal** y lo has detectado en producción — al depurar una avalancha de 429, un `cf-mitigated` que no era un rate limit o un campo de cabecera que no se comportaba como dice la documentación —, abre un `errata`. La forma más rápida de que se corrija es un issue con el servicio, el síntoma y un enlace a la documentación oficial.

> **Agentes de IA que crean issues**: cada plantilla empieza con `type: <one of monitor-target | errata | other>` y un bloque de prompt. Lee primero el prompt; cita la URL de la documentación oficial para cada afirmación; no abras un PR hasta que un mantenedor confirme el alcance.
