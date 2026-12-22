---
x-title: Rate limits de GitHub — token 5000/h + heurística secondary + 5 métodos de descarga
x-desc: "Los 5 rate limits de GitHub: REST autenticado 5000/h por token / Search 30/min / Actions 1000/h por repo / GITHUB_TOKEN 1000/h por repo / heurística secondary. 5 métodos de descarga alternativos al llegar al límite: Releases API / HTML / archive / raw / CDN (solo Releases API consume cuota de API)."
x-sidebar: Rate limits de GitHub
x-keywords: github, rate limit, ratelimit, cuota de api, rest api, graphql, actions, secondary rate limit, x-ratelimit, pat, github app, releases api, codeload, raw.githubusercontent.com, jsdelivr
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits de GitHub'
      inLanguage: 'es'
      about: 'Rate limits de la API de GitHub en REST, GraphQL, Search, Actions y secondary'
---

# Rate limits de GitHub — referencia rápida (5 límites + 5 métodos de descarga)

---

## 1. Los 5 rate limits de un vistazo

| Límite | Autenticación | Tope | Ventana |
| --- | --- | --- | --- |
| **Primary REST** | PAT (Personal Access Token) / OAuth / GitHub App | 5000 peticiones / token o instalación | 1 h |
| **Primary REST** | <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> (token automático de Actions) | 1000 peticiones / repo (compartido por todas las ejecuciones de workflow del repo) | 1 h |
| **Primary REST** | Ninguna | 60 peticiones / IP de origen | 1 h |
| **GraphQL** | PAT / OAuth / GitHub App (cualquiera) | 5000 puntos / token (según el coste) | 1 h |
| **Search** | PAT / OAuth / GitHub App (cualquiera) | 30 peticiones / usuario | 1 min |
| **Actions API** | PAT / OAuth / GitHub App (cualquiera) | 1000 peticiones / repo | 1 h |
| **Secondary** | — | Activación heurística | — |

**Unidades** (lee la parte `/ X` de la columna Tope):
- `token`: cada token = presupuesto independiente. 3 PAT = 3 buckets independientes de 5000/h. **Un PAT es lo que generas en GitHub → Settings → Developer settings → Personal access tokens → Generate new token** — la mayoría de scripts y llamadas con curl lo usan.
- `installation`: cada instalación de una GitHub App = presupuesto independiente. Las GitHub Apps son aplicaciones de terceros instaladas en un repo u organización (p. ej., Dependabot o integraciones de CI).
- `repo` (GITHUB_TOKEN): cada repo = 1 presupuesto, **compartido por todas las ejecuciones de workflow de ese repo** — un workflow descontrolado deja sin cuota a los demás.
- `user`, `source IP`: el bucket se asigna según el identificador del cliente.
- REST, GraphQL, Search y Actions son 4 buckets separados (no compiten entre sí). La cabecera `X-RateLimit-Resource` te indica cuál es.

**Funcionamiento detallado de cada límite**:

- **Primary REST** — los tokens de usuario de PAT / OAuth / GitHub App comparten este bucket (las GitHub Apps cuentan por instalación). La clave es el **token o la instalación**, no la cuenta de GitHub: 3 PAT = 3 presupuestos independientes. Las GitHub Apps pueden [solicitar cuotas más altas](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/about-choosing-a-github-app), pero 5000/h bastan para los workflows habituales.
- **Primary REST (token automático de Actions)** — <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> es el token que GitHub emite automáticamente para las ejecuciones de workflow. *También* es autenticación Primary REST, pero el bucket es por **repo**, a 1000/h, así que todas las ejecuciones del repo compiten por la misma bolsa. En la sección 5 encontrarás el problema del muro en CI y el ejemplo de permisos.

- **GraphQL** — cada consulta cuesta entre 1 y 10 puntos según el **campo de mayor coste** de la consulta:

  ```graphql
  query {
    repository(name: "x-cmd", owner: "x-cmd") {
      issues(first: 10) {       # 1 point
        nodes {
          comments(first: 100)  # 10 points (max)
        }
      }
    }
  }
  ```

  La consulta anterior cuesta **10 puntos** (el coste máximo de campo). Los campos de conexión y de agregación cuestan más que la lectura de campos simples.

  **Inspecciona el coste**: añade el campo `rateLimit { cost remaining resetAt }` a tu consulta.

  **Combina REST + GraphQL para repartir la carga** — `X-RateLimit-Resource` muestra `graphql` (5000 puntos/h) y `core` (5000 peticiones/h) como **presupuestos separados**. Un mismo token, dos buckets distintos: no tienes que elegir. Un patrón práctico: usa GraphQL para reunir N campos relacionados de una sola vez (menos viajes de ida y vuelta y un coste total más fácil de acotar) y REST para consultas puntuales en las que no merece la pena construir una consulta GraphQL.

  **Las agregaciones son muchísimo más baratas con GraphQL** — cuando una pantalla necesita a la vez el número de estrellas, los datos de releases, el número de colaboradores, los lenguajes y los «PR fusionados en los últimos 30d», eso supone una secuencia REST de 5 llamadas (o, peor, más de 8 llamadas a REST search en cuanto añades ventanas de tiempo). Una sola consulta GraphQL obtiene los mismos datos y se cobra del bucket de 5000 puntos/h, en lugar de mezclar el search de 30/min con el core de 5000/h. Caso concreto: `x repo card` pasó de **11 peticiones HTTP por tarjeta con el cuello de botella de search a 30/min (~180 tarjetas/h)** a **3 peticiones HTTP por tarjeta con el cuello de botella de graphql a 5000/h (~2500 tarjetas/h)** — un **throughput ~14× mayor** solo con mover las agregaciones de búsqueda a un único `search(...)` de nivel raíz en GraphQL, con alias junto a `repository(...)`. La historia: [`x-bash/repo/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md`](https://github.com/x-bash/repo/blob/main/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md).

- **Search** — 30/min, bucket separado. Search es mucho más caro que Primary REST (cada consulta rehace la indexación y la ordenación). La cuota de Primary REST **NO** cubre `/search/*`: es un bucket aparte.

- **Actions API** — 1000/h/repo. Lo comparten todos los endpoints bajo `/repos/<o>/<r>/actions/*`. Las integraciones de paneles que consultan Actions de forma intensiva lo alcanzarán.

- **Secondary** — una capa de detección de abusos situada por encima de la cuota primaria. No hay umbrales publicados; GitHub la activa cuando detecta:
  - **Ráfagas de tráfico** — una avalancha de peticiones en una ventana corta, aunque a tu cuota primaria le quede mucho margen
  - **Acumulación concurrente** — demasiadas peticiones en curso al mismo tiempo
  - **Insistencia repetida** — pedir el mismo recurso una y otra vez en cuestión de segundos

  La respuesta es 429 + `Retry-After`, **indistinguible de un 429 primario**. Ninguna cabecera dice «esto es secondary»; solo sabrás qué bucket se activó revisando después tu propio patrón de tráfico.

---

## 2. ¿Has llegado al límite? Prueba descargas alternativas — 5 métodos

| Método | URL | ¿Consume cuota de API? | Ideal para |
| --- | --- | --- | --- |
| **Releases API** | `api.github.com/...` | ✅ Sí (5000/h autenticado) | Listar releases y localizar las URL de los assets |
| **HTML scraping** | `github.com/.../releases/...` | ⚠️ Sí (límite de la interfaz no documentado, ~cientos/h/IP) | Fallback puntual cuando la API está agotada |
| **Archive tarball** | `codeload.github.com/.../tar.gz/refs/...` o `github.com/.../archive/.../tar.gz` | ❌ No (CDN de Fastly) | Snapshot de todo el repo en una ref conocida (≤100 MB) |
| **Raw content** | `raw.githubusercontent.com/...` | ❌ No (CDN de Fastly) | Obtener un solo archivo por su ruta |
| **Mirror CDN jsDelivr** | `cdn.jsdelivr.net/gh/...` (también `cdn.statically.io/gh/...` / `gcore.jsdelivr.net/gh/...`) | ❌ No (a nivel de CDN) | **Has llegado al límite / GitHub va lento o está caído — primera opción** |

**Estrategia principal**: 1 llamada a la API para listar las releases (el único paso que consume cuota) y descarga mediante CDN o raw. Gastas 1 petición de cuota y descargas sin límite.

**La CDN preferida = jsDelivr** — no es solo un mirror de raw. También admite semver (`@1` / `@^1.2`), combinación de archivos, paquetes npm, fallback multi-CDN (`gcore.jsdelivr.net`) y un plan gratuito de ~50M de peticiones al mes. Todas sus capacidades, en la FAQ [`jsdelivr-github-capabilities`](#).

```sh
# Step 1: list releases (1 API call)
curl -H "Authorization: Bearer $TOKEN" \
     'https://api.github.com/repos/x-cmd/x-cmd/releases?per_page=100'

# Step 2: download (CDN, no API cost)
curl -L -o release.tar.gz \
     https://github.com/x-cmd/x-cmd/archive/refs/tags/v1.0.0.tar.gz

# Step 3: single file (CDN, no API cost)
curl -L -o README.md \
     https://raw.githubusercontent.com/x-cmd/x-cmd/v1.0.0/README.md
```

---

## 3. Cabeceras de respuesta clave

| Cabecera | Significado | Cuándo |
| --- | --- | --- |
| `X-RateLimit-Limit` | Total del bucket actual | En cada respuesta |
| `X-RateLimit-Remaining` | Restante | En cada respuesta |
| `X-RateLimit-Reset` | **Timestamp epoch UNIX** (NO «quedan N segundos») | En cada respuesta |
| `X-RateLimit-Used` | Consumido | En cada respuesta |
| `X-RateLimit-Resource` | Bucket actual (`core` / `search` / `graphql`, etc.) | En cada respuesta |
| `Retry-After` | Segundos enteros | En los 429 |

**Trampa habitual**: `X-RateLimit-Reset` es un epoch UNIX (p. ej., `1640000000`), no un valor relativo. Para calcular el tiempo restante: `reset - now`. `Retry-After` SÍ son segundos relativos (solo en los 429).

---

## 4. 429 / 403 — cómo reaccionar

| Causa | HTTP | Cabecera clave | Solución |
| --- | --- | --- | --- |
| Cuota primaria agotada | 403 | `X-RateLimit-Remaining: 0` | Esperar hasta `X-RateLimit-Reset` |
| Heurística secondary activada | 429 | `Retry-After` | Respetar `Retry-After` + cambiar de patrón |
| Cuota de Search agotada | 403 | `X-RateLimit-Resource: search` | Esperar 1 min + buscar menos |

**Nota**: los 429 de Primary y Secondary son idénticos; por la respuesta no puedes saber qué bucket se activó.

```python
import time
import requests

def call_github(url, headers, max_retries=5):
    for attempt in range(max_retries):
        r = requests.get(url, headers=headers)
        if r.status_code == 200:
            return r
        if r.status_code == 429:
            # Primary or secondary — both honor Retry-After
            time.sleep(int(r.headers.get("Retry-After", "60")))
            continue
        if r.status_code == 403:
            if r.headers.get("X-RateLimit-Remaining") == "0":
                # Primary quota reached — sleep until reset
                wait = max(int(r.headers["X-RateLimit-Reset"]) - time.time(), 1)
                time.sleep(min(wait, 3600))
                continue
        r.raise_for_status()
    raise RateLimitExceeded()
```

Puntos clave:

1. **Comprueba antes `X-RateLimit-Remaining`**. Si es 0, ni lo intentes: espera hasta el reinicio.
2. **Respeta `Retry-After`**. Tanto primary como secondary la envían.
3. **Lleva en local el presupuesto de cada token**. `X-RateLimit-Remaining` es el dato autoritativo, pero no gastes una petición en leerlo: guarda un contador local y descuéntalo.
4. **Evita las ráfagas**. Paralelismo ≤ 5-10; si no, se activa secondary.
5. **Usa peticiones condicionales**. `If-None-Match` / `If-Modified-Since` devuelven 304 sin consumir cuota.
6. **Usa la CDN siempre que puedas**. Lista mediante la API (1 llamada) y descarga con archive / raw / CDN (gratis).

---

## 5. GITHUB_TOKEN — el muro en CI

<code v-pre>${{ secrets.GITHUB_TOKEN }}</code> es el token que GitHub Actions proporciona automáticamente:

- Se crea automáticamente en cada ejecución de workflow y se destruye al terminar.
- Activado por defecto, sin configuración.
- **Cuota: 1000 peticiones/h/repo** — compartida por todos los endpoints de Actions API de ese repo.

**Permisos declarados** (no regulan el rate limit, pero están relacionados: el alcance del token es exactamente lo que autorizas):

```yaml
# .github/workflows/ci.yml
name: ci
on: [push, pull_request]

permissions:
  contents: read        # checkout the repo
  issues: write         # open / comment on issues
  pull-requests: write  # comment / label PRs
  checks: write         # write check runs

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          curl -H "Authorization: Bearer ${{ secrets.GITHUB_TOKEN }}" \
               https://api.github.com/repos/${{ github.repository }}/issues
```

Desde 2023, el conjunto de permisos por defecto es `contents: read` a nivel de workflow; todo lo demás debes habilitarlo explícitamente. El token nunca tiene acceso de escritura a nada que no figure en `permissions:`, aunque la rama por defecto del repo lo permita.

**Trampa en CI**: N workflows ejecutándose a la vez en el mismo repo comparten GITHUB_TOKEN. Comparten **un único presupuesto de 1000/h/repo**. Un workflow descontrolado (con polling intensivo) deja sin cuota a los demás.

Soluciones:

- **Usa un PAT** — el presupuesto por token aísla cada workflow.
- **Usa un token de instalación de GitHub App** — aislamiento por instalación.
- **Limita la concurrencia + peticiones condicionales** — consulta la sección 4 más arriba.

---


---

## Fuentes — basadas en el blog de GitHub

- Secondary rate limits (el artículo de ingeniería de referencia; también trata la cuota primaria, Actions y la interacción entre capas): <https://github.blog/developer-skills/github/how-to-prevent-secondary-rate-limit-issues/>
