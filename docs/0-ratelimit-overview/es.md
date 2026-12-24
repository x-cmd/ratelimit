---
x-title: x-cmd/ratelimit — resumen
x-desc: Referencia de rate limits y cuotas de API en Cloudflare, Aliyun, Tencent Cloud, GitHub, Vercel y BandwagonHost. Cómo consumir los datos, cómo leer el esquema YAML y cómo se organizan los artículos por proveedor. **Independiente del proyecto; verificado donde se indica.**
x-sidebar: Resumen de x-cmd/ratelimit
x-keywords: ratelimit, rate limit, cuota de api, qps, rpm, x-cmd/ratelimit, api de proveedores, github rate limit, cloudflare rate limit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'x-cmd/ratelimit — rate limits de API por proveedor'
      inLanguage: 'es'
      about: 'Referencia de rate limits de API por proveedor'
---

# x-cmd/ratelimit — resumen

Una referencia de rate limits y cuotas de API de los servicios que más usa el equipo. Está pensada para ingenieros que ya saben qué es el rate limiting y solo quieren los parámetros: consulta los artículos por proveedor para profundizar, o ve directamente a `data/<vendor>.yaml` para obtener la versión legible por máquina.

Esta página es el resumen en una sola hoja. Los artículos siguientes profundizan en *cómo* se estructuran los datos, *cómo* funciona el rate limit de cada proveedor y *cómo* gestionar los rate limits en el código cliente (backoff, lectura de cabeceras, estrategias de fallback).

## Qué es este repositorio

- **Referencia rápida para ingenieros.** Has venido a buscar «la cuota de API por usuario de Cloudflare» o «qué activa el secondary rate limit de GitHub». Los datos estructurados están en `data/<vendor>.yaml`; los artículos por proveedor, en `docs/`.
- **Actualizable desde la fuente oficial.** Cada YAML incluye un indicador `verified` y una URL `docs_source`. Un futuro job de workflow volverá a descargar la documentación oficial periódicamente, la comparará con el YAML y abrirá un PR cuando cambien las cifras.
- **Doble licencia.** Código, textos y scripts bajo Apache 2.0 (`LICENSE`). Las tablas de datos de `data/` bajo CC-BY-4.0 (`LICENSE-data`): requiere atribución y permite el uso comercial.

## Proveedores cubiertos

| Proveedor | Superficie | Estado | Artículo |
| --- | --- | --- | --- |
| **GitHub** | REST + GraphQL + Actions + secondary + **5 estrategias de descarga (release / HTML / archive / raw / CDN)** | verificado 2024-11 | [`2-github`](./2-github.en.md) |
| Cloudflare | REST API + límites HTTP por producto | sin verificar | [`3-cloudflare`](./3-cloudflare.en.md) |
| 阿里云 (Aliyun) | QPS de OpenAPI por producto | sin verificar | [`4-aliyun`](./4-aliyun.en.md) |
| 腾讯云 (Tencent Cloud) | Cloud API 3.0 | sin verificar | [`5-tencent`](./5-tencent.en.md) |
| Vercel | Function / Edge + REST API | sin verificar | [`6-vercel`](./6-vercel.en.md) |
| BandwagonHost | Límites a nivel de VPS | sin verificar | [`7-bandwagonhost`](./7-bandwagonhost.en.md) |
| Entre proveedores | Cabeceras HTTP de rate limit, backoff | n/a | [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) |

## Cómo consumir los datos

### Consulta directa del YAML

Los datos en YAML son la fuente de verdad.

```sh
# Cloudflare per-user REST API quota
yq '.plans[].api_rate_limit' data/cloudflare.yaml

# GitHub REST authenticated quota
yq '.plans[] | select(.name == "Authenticated via PAT (REST)") | .api_rate_limit' data/github.yaml

# All vendors' header conventions at a glance
yq '.header_conventions' data/*.yaml
```

`yq` es cómodo, pero no obligatorio; el YAML se puede procesar sin problema con Python, Ruby o `awk`.

### Análisis detallado por proveedor

Cada proveedor tiene su propio artículo con patrones prácticos específicos (semántica de las cabeceras, convenciones de códigos de error, trampas habituales):

- [`2-github`](./2-github.en.md) — REST + GraphQL + Actions + Search + secondary rate limits, semántica de las cabeceras.
- [`3-cloudflare`](./3-cloudflare.en.md) — cuota REST, diferencia entre `cf-mitigated` y 429.
- [`4-aliyun`](./4-aliyun.en.md) — QPS por usuario de la API abierta, el esquema de códigos de error `Throttling.*`.
- [`5-tencent`](./5-tencent.en.md) — Cloud API 3.0, cabeceras `X-RateLimit-*`, `DescribeApiRateLimit`.
- [`6-vercel`](./6-vercel.en.md) — cuotas de Function / Edge Function, 1 RPS por defecto en la REST API, cabeceras RFC 9745.
- [`7-bandwagonhost`](./7-bandwagonhost.en.md) — bloqueo del puerto 25 en el VPS, límites de ancho de banda y de conexiones.
- [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) — convenciones de cabeceras HTTP de rate limit entre proveedores, con referencias cruzadas a los artículos de cada uno.

## Estado de verificación

Hasta que el scraper de CI esté listo, cada YAML incluye un indicador `verified`. `github.yaml` está verificado (2024-11); los demás tienen `verified: false` y están pendientes de la primera ejecución del scraper. El equipo los contrasta manualmente antes de cambiar el indicador.

## Qué leer a continuación

- [`RATELIMIT-RESEARCH.md`](../../RATELIMIT-RESEARCH.md) — notas de trabajo, incluido lo que el equipo ha verificado y lo que sigue pendiente.
- [`SKILL.md`](../../SKILL.md) — recetas para agentes de IA.
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — cómo aportar un nuevo proveedor o corregir una entrada existente.

## Fuentes

Este artículo remite a las fuentes por proveedor enumeradas en cada uno de los artículos 1–7. Estándares comunes a todos los proveedores:

- IETF RFC 9745 (borrador de la cabecera RateLimit-*, finalizado en 2024): <https://datatracker.ietf.org/doc/rfc9745/>
- RFC 6585 (origen de Retry-After): <https://datatracker.ietf.org/doc/html/rfc6585>
