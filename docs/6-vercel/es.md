---
x-title: Rate limits de Vercel — ejecuciones de funciones, cuotas de edge y REST API
x-desc: Cuotas por plan de functions / edge functions de Vercel (100 GB-hr/mes en Hobby, 1 TB-hr/mes en Pro), 1 RPS por defecto en la REST API, cabeceras `ratelimit-*` en minúsculas según RFC 9745 y cómo diseñar en torno a los límites de ejecución de funciones.
x-sidebar: Rate limits de Vercel
x-keywords: vercel, ratelimit, gb-hr, serverless function, edge function, ancho de banda, despliegues, rfc 9745
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits de Vercel'
      inLanguage: 'es'
      about: 'Rate limits de functions, edge y API de Vercel'
---

# Rate limits de Vercel — ejecuciones de funciones, cuotas de edge y REST API

Vercel tiene un perfil distinto al de proveedores como Cloudflare o GitHub, donde lo primero es el rate limit de la API. Aquí las restricciones principales son el **presupuesto de ejecución de funciones** (memoria × tiempo × invocaciones) y el **ancho de banda**; el rate limit de la API es secundario.

## Límites de producto por plan

| Límite | Hobby (gratuito) | Pro | Enterprise |
| --- | --- | --- | --- |
| Ejecución de serverless functions | 100 GB-hr / mes | 1,000 GB-hr / mes | personalizado |
| Timeout de serverless functions (por defecto) | 10s | 60s | 900s |
| Invocaciones de edge functions | 500,000 / mes | 5,000,000 / mes | personalizado |
| Tamaño del código de edge functions | 1 MB | 4 MB | personalizado |
| Ancho de banda (Fast Data Transfer) | 100 GB / mes | 1 TB / mes | personalizado |
| Minutos de build | 100 / mes | 400 / mes | personalizado |
| Despliegues (producción) | 100 / día | 3,000 / día | personalizado |
| Despliegues de preview | ilimitados | ilimitados | ilimitados |

Las cifras anteriores son los límites de plan publicados según los datos de entrenamiento; verifícalas en `vercel.com/docs/concepts/limits/overview`.

## Qué son las «GB-hours»

La cuota de ejecución de Vercel se mide en **GB-hours**, definidas así:

```
GB-hours = (memory in GB) × (execution time in hours)
         × (number of invocations)
```

Ejemplo: una función configurada con 1 GB de memoria, ejecutada 100,000 veces con una duración media de 1 segundo cada una:

```
1 GB × (1 / 3600) hours × 100,000 invocations
= 27.78 GB-hours
```

La cuota de 100 GB-hours del plan Hobby permitiría ~3.6× esta carga de trabajo. El plan Pro: 36×.

## REST API de Vercel

| Superficie | Por defecto | Por |
| --- | --- | --- |
| REST API de Vercel | 1 petición / s | token |

La mayoría de los endpoints REST de Vercel comparten este valor por defecto. Los endpoints por lotes (`/v13/bulk-deployments`, etc.) suelen admitir más. La propia API está documentada en `vercel.com/docs/rest-api`.

## Cabeceras que emite Vercel

La REST API de Vercel nombra sus cabeceras `RateLimit-*` en minúsculas, de acuerdo con el borrador del IETF (RFC 9745):

```http
ratelimit-limit: 60
ratelimit-remaining: 59
ratelimit-reset: 60
retry-after: 60
```

Es el formato de cabeceras más limpio de todos los proveedores de este repositorio: `retry-after` va en segundos (entero) y `ratelimit-*` sigue exactamente el borrador del IETF.

## Patrones prácticos

### Elegir memoria y timeout para ajustarse al presupuesto

Si estás en Hobby (100 GB-hr/mes) y esperas 1M de invocaciones al mes:

```
Memory × Time_per_invocation × 1M ≤ 100 GB-hours
```

Para 1M de invocaciones y 100 GB-hr:

```
Memory × Time ≤ 3.6 × 10⁻⁴ GB-hour
         = 1.3 second-GB per invocation

So a 256 MB function with 5s timeout = 1.28 GB-second,
which would exhaust budget at ~78k invocations/month.
A 128 MB function with 2s timeout = 0.256 GB-second, good
for ~390k invocations/month.
```

La contrapartida: menos memoria = menor coste por invocación, pero mayor riesgo de caídas por OOM en las rutas que consumen mucha memoria.

### Distinguir «tope de Hobby superado» de «error de código»

Vercel devuelve:
- HTTP 402 si se supera el tope del plan (los 100 GB-hr de Hobby).
- HTTP 500 si hay errores en el código de la función.
- HTTP 504 si la función supera el timeout.

Distinguirlos es esencial: un aviso de error de código debe alertar al ingeniero de guardia; uno de tope de plan superado debe notificarse al equipo de facturación / crecimiento.

### Edge Functions frente a Serverless Functions

Tienen **cuotas separadas**. Un proyecto en Hobby dispone de:
- 100 GB-hr/mes para Serverless Functions (Node.js / Python / Go / etc.)
- 500,000 invocaciones/mes para Edge Functions (isolates de V8)

Las Edge Functions son más baratas por invocación, pero tienen un límite estricto de 1MB de código y un modelo de ejecución distinto. Usa Edge Functions para middleware en el momento de la petición (autenticación, enrutamiento, asignación de pruebas A/B) y Serverless Functions para las rutas con mucho cómputo (procesamiento de imágenes, generación de PDF).

## Qué NO cubre este artículo

- La protección DDoS de Vercel (es una capa aparte).
- Los límites de caché de imágenes de build.
- Las cuotas de retención de logs.

Son temas distintos; consulta la documentación de Vercel.

## Fuentes

- Resumen de límites (function / Edge / ancho de banda / build / deploy): <https://vercel.com/docs/concepts/limits/overview>
- REST API: <https://vercel.com/docs/rest-api>
- Precios: <https://vercel.com/pricing>
- Runtime de Vercel Edge Functions: <https://vercel.com/docs/functions/edge-functions>
- Serverless Functions: <https://vercel.com/docs/functions/serverless-functions>
