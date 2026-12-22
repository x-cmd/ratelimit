---
x-title: x-cmd/ratelimit — visão geral
x-desc: "Referência de rate limits de API e tetos de cota em Cloudflare, Aliyun, Tencent Cloud, GitHub, Vercel e BandwagonHost. Como consumir os dados, como ler o schema YAML e como os artigos por fornecedor estão organizados. **Independente de projeto; verificado onde indicado.**"
x-sidebar: Visão geral do x-cmd/ratelimit
x-keywords: ratelimit, rate limit, cota de API, qps, rpm, x-cmd/ratelimit, API de fornecedor, rate limit do github, rate limit do cloudflare
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'x-cmd/ratelimit — rate limits de API por fornecedor'
      inLanguage: 'pt-BR'
      about: 'Referência de rate limits de API por fornecedor'
---

# x-cmd/ratelimit — visão geral

Uma referência de rate limits de API e tetos de cota nos serviços que a equipe mais usa. Feita para engenheiros que já sabem o que é rate limiting e só querem os parâmetros — veja os artigos por fornecedor para se aprofundar, ou vá direto para `data/<vendor>.yaml` para a versão legível por máquina.

Esta página é o resumo em uma página. Os artigos abaixo detalham *como* os dados são estruturados, *qual* é o cenário de rate limit de cada fornecedor e *como* lidar com rate limits no código do cliente (backoff, leitura de cabeçalhos, estratégias de fallback).

## O que é este repositório

- **Referência rápida para engenheiros.** Você veio aqui consultar a "cota de API por usuário do Cloudflare" ou os "gatilhos do rate limit secundário do GitHub". Os dados estruturados ficam em `data/<vendor>.yaml`; os artigos por fornecedor ficam em `docs/`.
- **Atualizável a partir da fonte.** Cada YAML traz uma flag `verified` e uma URL `docs_source`. Um futuro job de workflow vai baixar novamente a documentação oficial de forma agendada, comparar com o YAML e abrir um PR quando os números oficiais mudarem.
- **Duas licenças.** Código, textos e scripts sob Apache 2.0 (`LICENSE`). As tabelas de dados em `data/` sob CC-BY-4.0 (`LICENSE-data`) — atribuição obrigatória, uso comercial permitido.

## Fornecedores cobertos

| Fornecedor | Escopo | Status | Artigo |
| --- | --- | --- | --- |
| **GitHub** | REST + GraphQL + Actions + secundário + **5 estratégias de download (release / HTML / archive / raw / CDN)** | verificado 2024-11 | [`2-github`](./2-github.en.md) |
| Cloudflare | REST API + tetos HTTP por produto | não verificado | [`3-cloudflare`](./3-cloudflare.en.md) |
| 阿里云 (Aliyun) | QPS por produto da OpenAPI | não verificado | [`4-aliyun`](./4-aliyun.en.md) |
| 腾讯云 (Tencent Cloud) | Cloud API 3.0 | não verificado | [`5-tencent`](./5-tencent.en.md) |
| Vercel | Function / Edge + REST API | não verificado | [`6-vercel`](./6-vercel.en.md) |
| BandwagonHost | Tetos no nível da VPS | não verificado | [`7-bandwagonhost`](./7-bandwagonhost.en.md) |
| Vários fornecedores | Cabeçalhos HTTP de rate limit, backoff | n/a | [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) |

## Como consumir

### Consulta direta ao YAML

Os dados, em YAML, são a fonte da verdade.

```sh
# Cloudflare per-user REST API quota
yq '.plans[].api_rate_limit' data/cloudflare.yaml

# GitHub REST authenticated quota
yq '.plans[] | select(.name == "Authenticated via PAT (REST)") | .api_rate_limit' data/github.yaml

# All vendors' header conventions at a glance
yq '.header_conventions' data/*.yaml
```

O `yq` é prático, mas não é obrigatório; o YAML pode ser lido sem problemas com Python, Ruby ou `awk`.

### Artigos detalhados por fornecedor

Cada fornecedor tem seu próprio artigo, com padrões práticos específicos (semântica dos cabeçalhos, convenções de códigos de erro, pegadinhas):

- [`2-github`](./2-github.en.md) — REST + GraphQL + Actions + Search + rate limits secundários, semântica dos cabeçalhos.
- [`3-cloudflare`](./3-cloudflare.en.md) — cota REST, diferença entre `cf-mitigated` e 429.
- [`4-aliyun`](./4-aliyun.en.md) — QPS por usuário da open API, o esquema de códigos de erro `Throttling.*`.
- [`5-tencent`](./5-tencent.en.md) — Cloud API 3.0, cabeçalhos `X-RateLimit-*`, `DescribeApiRateLimit`.
- [`6-vercel`](./6-vercel.en.md) — cotas de Function / Edge Function, padrão de 1 RPS da REST API, cabeçalhos da RFC 9745.
- [`7-bandwagonhost`](./7-bandwagonhost.en.md) — bloqueio da porta 25 da VPS, tetos de banda, limites de conexão.
- [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) — convenções de cabeçalhos HTTP de rate limit entre fornecedores, com referências cruzadas para os artigos por fornecedor.

## Status de verificação

Até que o scraper de CI fique pronto, todo YAML traz uma flag `verified`. O `github.yaml` está verificado (2024-11); os demais estão como `verified: false`, aguardando a primeira execução do scraper. A equipe faz a conferência cruzada manualmente antes de mudar a flag.

## O que ler em seguida

- [`RATELIMIT-RESEARCH.md`](../../RATELIMIT-RESEARCH.md) — notas de trabalho, incluindo o que a equipe já verificou e o que ainda está pendente.
- [`SKILL.md`](../../SKILL.md) — receitas para agentes de IA.
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — como contribuir com um novo fornecedor ou corrigir uma entrada existente.

## Fontes

Este artigo referencia as fontes de cada fornecedor listadas nos artigos 1–7. Padrões comuns a vários fornecedores:

- IETF RFC 9745 (draft do cabeçalho RateLimit-*, finalizado em 2024): <https://datatracker.ietf.org/doc/rfc9745/>
- RFC 6585 (origem do Retry-After): <https://datatracker.ietf.org/doc/html/rfc6585>
