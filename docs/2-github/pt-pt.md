---
x-title: Rate limits do GitHub — token 5000/hr + heurística secundária + 5 formas de transferir ficheiros
x-desc: "Os 5 rate limits do GitHub: REST autenticada 5000/hr por token / Search 30/min / Actions 1000/hr por repo / GITHUB_TOKEN 1000/hr por repo / heurística secundária. 5 formas alternativas de transferir ficheiros quando se atinge o limite: Releases API / HTML / archive / raw / CDN (só a Releases API conta para a quota da API)."
x-sidebar: Rate limits do GitHub
x-keywords: github, rate limit, ratelimit, quota de API, rest api, graphql, actions, secondary rate limit, x-ratelimit, pat, github app, releases api, codeload, raw.githubusercontent.com, jsdelivr
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits do GitHub'
      inLanguage: 'pt-PT'
      about: 'Rate limits da API do GitHub em REST, GraphQL, Search, Actions e secundários'
---

# Rate limits do GitHub — referência rápida (5 limites + 5 formas de transferir)

---

## 1. Os 5 rate limits num relance

| Limite | Autenticação | Máximo | Janela |
| --- | --- | --- | --- |
| **REST primário** | PAT (Personal Access Token) / OAuth / GitHub App | 5000 req / token ou installation | 1 hr |
| **REST primário** | <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> (token automático do Actions) | 1000 req / repo (partilhado por todas as execuções de workflow no repo) | 1 hr |
| **REST primário** | Nenhuma | 60 req / IP de origem | 1 hr |
| **GraphQL** | PAT / OAuth / GitHub App (qualquer um) | 5000 pontos / token (baseado no custo) | 1 hr |
| **Search** | PAT / OAuth / GitHub App (qualquer um) | 30 req / utilizador | 1 min |
| **Actions API** | PAT / OAuth / GitHub App (qualquer um) | 1000 req / repo | 1 hr |
| **Secundário** | — | Acionamento heurístico | — |

**Legenda das unidades** (leia a parte `/ X` da coluna Máximo):
- `token`: cada token = orçamento independente. 3 PATs = 3 buckets independentes de 5000/hr. **O PAT é o que se gera em GitHub → Settings → Developer settings → Personal access tokens → Generate new token** — a maioria dos scripts e chamadas curl utiliza-o.
- `installation`: cada instalação de uma GitHub App = orçamento independente. As GitHub Apps são aplicações de terceiros instaladas num repo/org (por exemplo, Dependabot, integrações de CI).
- `repo` (GITHUB_TOKEN): cada repo = 1 orçamento, **partilhado por todas as execuções de workflow nesse repo** — um workflow descontrolado deixa os restantes sem quota.
- `user`, `source IP`: bucket por identificador do cliente.
- REST, GraphQL, Search e Actions são 4 buckets separados (não competem entre si). O cabeçalho `X-RateLimit-Resource` indica qual está em causa.

**Funcionamento detalhado de cada limite**:

- **REST primário** — os tokens de utilizador PAT / OAuth / GitHub App partilham todos este bucket (as GitHub Apps contam por instalação). A chave é o **token ou a installation**, não a conta GitHub — 3 PATs = 3 orçamentos independentes. As GitHub Apps podem [pedir quotas mais elevadas](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/about-choosing-a-github-app), mas 5000/hr chegam para os fluxos de trabalho habituais.
- **REST primário (token automático do Actions)** — <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> é o token que o GitHub emite automaticamente para as execuções de workflow. *Também* é autenticação REST primária, mas o bucket é por **repo**, com 1000/hr, pelo que todas as execuções de workflow no repo competem pela mesma reserva. Consulte a Secção 5 para a história da barreira na CI e o exemplo de permissões.

- **GraphQL** — cada consulta custa 1-10 pontos, consoante o **campo de custo mais elevado** da consulta:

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

  A consulta acima custa **10 pontos** (o custo máximo entre os campos). Os campos de ligação e de agregação custam mais do que a simples leitura de campos.

  **Inspecionar o custo**: acrescente o campo `rateLimit { cost remaining resetAt }` à consulta.

  **Combine REST + GraphQL para distribuir a carga** — o `X-RateLimit-Resource` expõe `graphql` (5000 pontos/hr) e `core` (5000 req/hr) como **orçamentos separados**. O mesmo token, dois buckets diferentes — não é preciso escolher apenas um. Um padrão prático: utilize GraphQL para obter N campos relacionados de uma só vez (menos idas e voltas e custo total mais fácil de limitar) e REST para consultas pontuais em que não compensa construir uma consulta GraphQL.

  **As agregações são drasticamente mais baratas via GraphQL** — quando um ecrã precisa, em simultâneo, do número de estrelas, informação de releases, número de contribuidores, linguagens e "PRs integrados nos últimos 30 dias", isso representa uma sequência de 5 chamadas REST (ou pior, 8+ chamadas de pesquisa REST quando se acrescentam janelas temporais). Uma única consulta GraphQL obtém os mesmos dados e é contabilizada no bucket de 5000 pontos/hr, em vez de combinar a pesquisa a 30/min com o core a 5000/h. Caso concreto: o `x repo card` passou de **11 pedidos HTTP por cartão, com o estrangulamento na pesquisa a 30/min (~180 cartões/hr)**, para **3 pedidos HTTP por cartão, com o estrangulamento no graphql a 5000/h (~2500 cartões/hr)** — um aumento de **~14× no débito**, apenas por mover as agregações de pesquisa para um único `search(...)` GraphQL ao nível da raiz, com alias ao lado de `repository(...)`. História: [`x-bash/repo/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md`](https://github.com/x-bash/repo/blob/main/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md).

- **Search** — 30/min, bucket separado. A pesquisa é muito mais dispendiosa do que o REST primário (cada consulta repete a indexação e a ordenação). A quota REST primária **NÃO** abrange `/search/*` — bucket separado.

- **Actions API** — 1000/hr/repo. Todos os endpoints sob `/repos/<o>/<r>/actions/*` partilham este limite. As integrações de dashboards que consultam intensivamente o Actions vão atingi-lo.

- **Secundário** — uma camada de deteção de abusos sobreposta à quota primária. Não há limiares publicados; o GitHub aciona-a quando deteta:
  - **Picos de tráfego** — uma avalanche de pedidos numa janela curta, mesmo que a quota primária ainda tenha bastante margem
  - **Acumulação concorrente** — demasiados pedidos em curso ao mesmo tempo
  - **Insistência repetida** — pedir o mesmo recurso vezes sem conta em poucos segundos

  A resposta é 429 + `Retry-After`, **indistinguível de um 429 primário**. Nenhum cabeçalho diz "isto é secundário"; só é possível saber qual bucket disparou analisando depois o próprio padrão de tráfego.

---

## 2. Atingiu o limite? Experimente outras formas de transferir — 5 métodos

| Método | URL | Conta para a quota da API? | Ideal para |
| --- | --- | --- | --- |
| **Releases API** | `api.github.com/...` | ✅ Sim (5000/hr autenticado) | Listar releases, encontrar URLs de assets |
| **HTML scraping** | `github.com/.../releases/...` | ⚠️ Sim (limite da UI não documentado, ~centenas/hr/IP) | Recurso pontual quando a API está esgotada |
| **Tarball de arquivo** | `codeload.github.com/.../tar.gz/refs/...` ou `github.com/.../archive/.../tar.gz` | ❌ Não (Fastly CDN) | Snapshot do repo inteiro numa ref conhecida (≤100 MB) |
| **Conteúdo raw** | `raw.githubusercontent.com/...` | ❌ Não (Fastly CDN) | Obter um único ficheiro pelo caminho |
| **Espelho CDN jsDelivr** | `cdn.jsdelivr.net/gh/...` (também `cdn.statically.io/gh/...` / `gcore.jsdelivr.net/gh/...`) | ❌ Não (ao nível da CDN) | **Limite atingido / GitHub lento / em baixo — primeira escolha** |

**Estratégia base**: 1 chamada à API para listar releases (o único passo que conta para a quota) e transferência via CDN ou raw. A quota da API gasta 1 pedido; as transferências são ilimitadas.

**CDN de primeira escolha = jsDelivr** — não é apenas um espelho raw. Também suporta semver (`@1` / `@^1.2`), combinação de ficheiros, pacotes npm, fallback multi-CDN (`gcore.jsdelivr.net`) e um nível gratuito de ~50M pedidos/mês. Todas as capacidades estão descritas na FAQ [`jsdelivr-github-capabilities`](#).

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

## 3. Principais cabeçalhos de resposta

| Cabeçalho | Significado | Quando |
| --- | --- | --- |
| `X-RateLimit-Limit` | Total do bucket atual | Em todas as respostas |
| `X-RateLimit-Remaining` | Restante | Em todas as respostas |
| `X-RateLimit-Reset` | **Timestamp UNIX epoch** (NÃO são "N segundos restantes") | Em todas as respostas |
| `X-RateLimit-Used` | Utilizado | Em todas as respostas |
| `X-RateLimit-Resource` | Bucket atual (`core` / `search` / `graphql` etc.) | Em todas as respostas |
| `Retry-After` | Segundos inteiros | Em respostas 429 |

**Armadilha**: `X-RateLimit-Reset` é UNIX epoch (por exemplo, `1640000000`), não um valor relativo. Para calcular o tempo restante: `reset - now`. O `Retry-After`, esse sim, é expresso em segundos relativos (apenas em 429).

---

## 4. 429 / 403 — como reagir

| Causa | HTTP | Cabeçalho principal | Solução |
| --- | --- | --- | --- |
| Quota primária atingida | 403 | `X-RateLimit-Remaining: 0` | Aguardar até `X-RateLimit-Reset` |
| Heurística secundária acionada | 429 | `Retry-After` | Respeitar `Retry-After` + mudar o padrão de acesso |
| Quota de pesquisa atingida | 403 | `X-RateLimit-Resource: search` | Aguardar 1 min + pesquisar menos |

**Nota**: os 429 primários e secundários têm um aspeto idêntico — a resposta não permite saber qual bucket disparou.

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

Pontos a reter:

1. **Verifique `X-RateLimit-Remaining` antes de enviar**. Se for 0, nem vale a pena — aguarde até à reposição.
2. **Respeite `Retry-After`**. Tanto o limite primário como o secundário o definem.
3. **Controle localmente o orçamento de cada token**. O `X-RateLimit-Remaining` é a referência oficial, mas não gaste um pedido só para o ler — guarde um contador local e vá decrementando.
4. **Evite picos**. Paralelismo ≤ 5-10, caso contrário o limite secundário dispara.
5. **Utilize pedidos condicionais**. Com `If-None-Match` / `If-Modified-Since`, obtém-se um 304 sem consumir quota.
6. **Recorra à CDN sempre que possível**. Liste através da API (1 chamada) e transfira via archive / raw / CDN (gratuito).

---

## 5. GITHUB_TOKEN — a barreira na CI

<code v-pre>${{ secrets.GITHUB_TOKEN }}</code> é o token fornecido automaticamente pelo GitHub Actions:

- Criado automaticamente em cada execução de workflow; destruído quando a execução termina.
- Ativo por predefinição, sem configuração necessária.
- **Quota: 1000 req/hr/repo** — partilhada por todos os endpoints da Actions API nesse repo.

**Permissões declaradas** (não regulam o rate limit, mas estão relacionadas — o alcance do token é exatamente o que for autorizado):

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

Desde 2023, o conjunto de permissões predefinido ao nível do workflow é `contents: read` — tudo o resto tem de ser ativado explicitamente. O token nunca tem acesso de escrita a nada que não esteja listado em `permissions:`, mesmo que o ramo predefinido do repo o permita.

**Armadilha na CI**: N workflows em execução simultânea no mesmo repo partilham o GITHUB_TOKEN. Partilham o **mesmo orçamento de 1000/hr/repo**. Um workflow descontrolado (polling intensivo) deixa os restantes sem quota.

Soluções:

- **Utilize antes um PAT** — o orçamento por token isola cada workflow.
- **Utilize um installation token de uma GitHub App** — isolamento por instalação.
- **Limite a concorrência + pedidos condicionais** — consulte a Secção 4 acima.

---


---

## Fontes — com base no blogue do GitHub

- Rate limits secundários (o artigo de engenharia de referência — aborda também a quota primária, o Actions e a interação entre as camadas): <https://github.blog/developer-skills/github/how-to-prevent-secondary-rate-limit-issues/>
