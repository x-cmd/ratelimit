---
x-title: Rate limits da Vercel — execuções de funções, cotas de Edge e REST API
x-desc: "Cotas de funções / edge functions por plano da Vercel (100 GB-hr/mo no Hobby, 1 TB-hr/mo no Pro), padrão de 1 RPS da REST API, cabeçalhos `ratelimit-*` em minúsculas da RFC 9745 e como projetar levando em conta os limites de execução de funções."
x-sidebar: Rate limits da Vercel
x-keywords: vercel, ratelimit, gb-hr, serverless function, edge function, banda, deployments, rfc 9745
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits da Vercel'
      inLanguage: 'pt-BR'
      about: 'Rate limits de funções, Edge e API da Vercel'
---

# Rate limits da Vercel — execuções de funções, cotas de Edge e REST API

A Vercel tem um perfil diferente de fornecedores como Cloudflare ou GitHub, nos quais o rate limit de API vem em primeiro lugar. As principais restrições são o **orçamento de execução de funções** (memória × tempo × invocações) e a **banda**, ficando o rate limit da API em segundo plano.

## Limites de produto por plano

| Limite | Hobby (gratuito) | Pro | Enterprise |
| --- | --- | --- | --- |
| Execuções de serverless functions | 100 GB-hr / mês | 1,000 GB-hr / mês | personalizado |
| Timeout de serverless function (padrão) | 10s | 60s | 900s |
| Invocações de edge functions | 500,000 / mês | 5,000,000 / mês | personalizado |
| Tamanho do código de edge function | 1 MB | 4 MB | personalizado |
| Banda (Fast Data Transfer) | 100 GB / mês | 1 TB / mês | personalizado |
| Minutos de build | 100 / mês | 400 / mês | personalizado |
| Deployments (produção) | 100 / dia | 3,000 / dia | personalizado |
| Deployments de preview | ilimitados | ilimitados | ilimitados |

Os números acima são os limites de plano publicados, conforme o conhecimento dos dados de treinamento; confira em `vercel.com/docs/concepts/limits/overview`.

## Entendendo os "GB-hours"

A cota de execução da Vercel é medida em **GB-hours**, definidos como:

```
GB-hours = (memory in GB) × (execution time in hours)
         × (number of invocations)
```

Exemplo: uma função configurada com 1 GB de memória, executada 100,000 vezes com duração média de 1 segundo cada:

```
1 GB × (1 / 3600) hours × 100,000 invocations
= 27.78 GB-hours
```

A cota de 100 GB-hours do plano Hobby comportaria ~3.6× essa carga de trabalho. No plano Pro: 36×.

## Vercel REST API

| Superfície | Padrão | Por |
| --- | --- | --- |
| Vercel REST API | 1 requisição / s | token |

A maioria dos endpoints REST da Vercel compartilha esse padrão. Endpoints em lote (`/v13/bulk-deployments` etc.) normalmente permitem mais. A API está documentada em `vercel.com/docs/rest-api`.

## Cabeçalhos que a Vercel emite

A REST API da Vercel usa nomes de cabeçalho `RateLimit-*` em minúsculas, seguindo o draft da IETF (RFC 9745):

```http
ratelimit-limit: 60
ratelimit-remaining: 59
ratelimit-reset: 60
retry-after: 60
```

Este é o formato de cabeçalho mais limpo entre todos os fornecedores deste repositório — `retry-after` é dado em segundos (inteiro) e `ratelimit-*` segue exatamente o draft da IETF.

## Padrões práticos

### Escolhendo memória e timeout para caber no orçamento

Se você está no Hobby (100 GB-hr/mo) e espera 1M de invocações/mês:

```
Memory × Time_per_invocation × 1M ≤ 100 GB-hours
```

Para 1M de invocações e 100 GB-hr:

```
Memory × Time ≤ 3.6 × 10⁻⁴ GB-hour
         = 1.3 second-GB per invocation

So a 256 MB function with 5s timeout = 1.28 GB-second,
which would exhaust budget at ~78k invocations/month.
A 128 MB function with 2s timeout = 0.256 GB-second, good
for ~390k invocations/month.
```

O trade-off: menos memória = menor custo por invocação, mas maior risco de falhas por OOM em caminhos que usam muita memória.

### Diferenciando "teto do Hobby excedido" de "erro de código"

A Vercel retorna:
- HTTP 402 quando o teto do plano é excedido (os 100 GB-hr do Hobby).
- HTTP 500 para erros no código da função.
- HTTP 504 para timeouts de função.

Diferenciar esses casos é essencial: uma notificação de erro de código deve acionar o plantonista; uma notificação de teto do plano excedido deve avisar o time de faturamento / growth.

### Edge Functions vs Serverless Functions

São **cotas separadas**. Um projeto no Hobby tem:
- 100 GB-hr/mo para Serverless Functions (Node.js / Python / Go / etc.)
- 500,000 invocações/mo para Edge Functions (isolates V8)

Edge Functions são mais baratas por invocação, mas têm um limite rígido de 1MB de código e um modelo de runtime diferente. Use Edge Functions para middleware em tempo de requisição (autenticação, roteamento, atribuição de testes A/B) e Serverless Functions para caminhos de processamento pesado (processamento de imagens, geração de PDF).

## O que este artigo NÃO cobre

- A proteção contra DDoS da Vercel (camada separada).
- Limites de cache de imagens de build.
- Cotas de retenção de logs.

São outros assuntos; consulte a documentação da Vercel.

## Fontes

- Visão geral dos limites (function / Edge / banda / build / deploy): <https://vercel.com/docs/concepts/limits/overview>
- REST API: <https://vercel.com/docs/rest-api>
- Preços: <https://vercel.com/pricing>
- Runtime das Edge Functions da Vercel: <https://vercel.com/docs/functions/edge-functions>
- Serverless Functions: <https://vercel.com/docs/functions/serverless-functions>
