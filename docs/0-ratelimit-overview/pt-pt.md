---
x-title: x-cmd/ratelimit — visão geral
x-desc: Referência dos rate limits de API e limites de quota da Cloudflare, Aliyun, Tencent Cloud, GitHub, Vercel e BandwagonHost. Como consumir os dados, como ler o esquema YAML e como estão organizados os artigos por fornecedor. **Independente de projetos; verificado quando assinalado.**
x-sidebar: Visão geral do x-cmd/ratelimit
x-keywords: ratelimit, rate limit, quota de API, qps, rpm, x-cmd/ratelimit, API de fornecedores, github rate limit, cloudflare rate limit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'x-cmd/ratelimit — rate limits de APIs de fornecedores'
      inLanguage: 'pt-PT'
      about: 'Referência de rate limits de APIs de fornecedores'
---

# x-cmd/ratelimit — visão geral

Uma referência dos rate limits de API e limites de quota dos serviços que a equipa mais utiliza. Destina-se a engenheiros que já sabem o que é o rate limiting e só querem os parâmetros — consulte os artigos por fornecedor para uma análise detalhada, ou vá diretamente a `data/<vendor>.yaml` para a versão legível por máquina.

Esta página é o resumo numa só página. Os artigos abaixo aprofundam *como* os dados estão estruturados, *qual* é a política de rate limiting de cada fornecedor e *como* tratar os rate limits no código do cliente (backoff, análise de cabeçalhos, estratégias de recurso).

## O que é este repositório

- **Referência rápida para engenheiros.** Veio aqui procurar a "quota de API por utilizador da Cloudflare" ou o "que desencadeia os rate limits secundários do GitHub". Os dados estruturados estão em `data/<vendor>.yaml`; os artigos por fornecedor estão em `docs/`.
- **Atualizável a partir da origem.** Cada YAML inclui uma flag `verified` e um URL `docs_source`. Um futuro job de workflow vai voltar a obter periodicamente a documentação oficial, compará-la com o YAML e abrir um PR quando os números na origem mudarem.
- **Duas licenças.** Código, prosa e scripts sob Apache 2.0 (`LICENSE`). As tabelas de dados em `data/` sob CC-BY-4.0 (`LICENSE-data`) — atribuição obrigatória, uso comercial permitido.

## Fornecedores abrangidos

| Fornecedor | Âmbito | Estado | Artigo |
| --- | --- | --- | --- |
| **GitHub** | REST + GraphQL + Actions + secundários + **5 estratégias para transferir ficheiros (release / HTML / archive / raw / CDN)** | verificado 2024-11 | [`2-github`](./2-github.en.md) |
| Cloudflare | REST API + limites HTTP por produto | não verificado | [`3-cloudflare`](./3-cloudflare.en.md) |
| 阿里云 (Aliyun) | QPS por produto da OpenAPI | não verificado | [`4-aliyun`](./4-aliyun.en.md) |
| 腾讯云 (Tencent Cloud) | Cloud API 3.0 | não verificado | [`5-tencent`](./5-tencent.en.md) |
| Vercel | Function / Edge + REST API | não verificado | [`6-vercel`](./6-vercel.en.md) |
| BandwagonHost | Limites ao nível do VPS | não verificado | [`7-bandwagonhost`](./7-bandwagonhost.en.md) |
| Comum a vários fornecedores | Cabeçalhos HTTP de rate limit, backoff | n/a | [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) |

## Como consumir

### Consulta direta do YAML

Os dados, em YAML, são a fonte de verdade.

```sh
# Cloudflare per-user REST API quota
yq '.plans[].api_rate_limit' data/cloudflare.yaml

# GitHub REST authenticated quota
yq '.plans[] | select(.name == "Authenticated via PAT (REST)") | .api_rate_limit' data/github.yaml

# All vendors' header conventions at a glance
yq '.header_conventions' data/*.yaml
```

O `yq` é prático, mas não obrigatório; o YAML é facilmente analisado com Python, Ruby ou `awk`.

### Análise detalhada por fornecedor

Cada fornecedor tem o seu próprio artigo sobre os padrões práticos que lhe são específicos (semântica dos cabeçalhos, convenções de códigos de erro, armadilhas):

- [`2-github`](./2-github.en.md) — REST + GraphQL + Actions + Search + rate limits secundários, semântica dos cabeçalhos.
- [`3-cloudflare`](./3-cloudflare.en.md) — quota REST, distinção entre `cf-mitigated` e 429.
- [`4-aliyun`](./4-aliyun.en.md) — QPS por utilizador da API aberta, o esquema de códigos de erro `Throttling.*`.
- [`5-tencent`](./5-tencent.en.md) — Cloud API 3.0, cabeçalhos `X-RateLimit-*`, `DescribeApiRateLimit`.
- [`6-vercel`](./6-vercel.en.md) — quotas de Function / Edge Function, REST API com 1 RPS por predefinição, cabeçalhos RFC 9745.
- [`7-bandwagonhost`](./7-bandwagonhost.en.md) — bloqueio da porta 25 no VPS, limites de largura de banda, limites de ligações.
- [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) — convenções de cabeçalhos HTTP de rate limit entre fornecedores, com referências cruzadas para os artigos por fornecedor.

## Estado da verificação

Enquanto o scraper de CI não estiver construído, cada YAML inclui uma flag `verified`. O `github.yaml` está verificado (2024-11); os restantes têm `verified: false` e aguardam a primeira execução do scraper. A equipa faz a verificação cruzada manualmente antes de alterar a flag.

## O que ler a seguir

- [`RATELIMIT-RESEARCH.md`](../../RATELIMIT-RESEARCH.md) — notas de trabalho, incluindo o que a equipa já verificou e o que continua pendente.
- [`SKILL.md`](../../SKILL.md) — receitas para agentes de IA.
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — como contribuir com um novo fornecedor ou corrigir uma entrada existente.

## Fontes

Este artigo remete para as fontes por fornecedor indicadas em cada um dos artigos 1–7. Normas comuns a vários fornecedores:

- IETF RFC 9745 (draft dos cabeçalhos RateLimit-*, finalizado em 2024): <https://datatracker.ietf.org/doc/rfc9745/>
- RFC 6585 (origem do Retry-After): <https://datatracker.ietf.org/doc/html/rfc6585>
