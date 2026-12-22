---
x-title: Rate limits da Vercel — execuções de funções, quotas de edge, REST API
x-desc: As quotas de functions / edge functions da Vercel por plano (100 GB-hr/mo no Hobby, 1 TB-hr/mo no Pro), a REST API com 1 RPS por predefinição, os cabeçalhos `ratelimit-*` em minúsculas da RFC 9745 e como conceber soluções em torno dos limites de execução de funções.
x-sidebar: Rate limits da Vercel
x-keywords: vercel, ratelimit, gb-hr, serverless function, edge function, largura de banda, deployments, rfc 9745
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits da Vercel'
      inLanguage: 'pt-PT'
      about: 'Rate limits de funções, edge e API da Vercel'
---

# Rate limits da Vercel — execuções de funções, quotas de edge, REST API

A Vercel tem um perfil diferente do de fornecedores centrados no rate limit da API, como a Cloudflare ou o GitHub. As principais restrições são o **orçamento de execução de funções** (memória × tempo × invocações) e a **largura de banda**, sendo o rate limit da API secundário.

## Limites do produto por plano

| Limite | Hobby (gratuito) | Pro | Enterprise |
| --- | --- | --- | --- |
| Execuções de serverless functions | 100 GB-hr / mês | 1,000 GB-hr / mês | personalizado |
| Timeout de serverless functions (predefinido) | 10s | 60s | 900s |
| Invocações de edge functions | 500,000 / mês | 5,000,000 / mês | personalizado |
| Tamanho do código de edge functions | 1 MB | 4 MB | personalizado |
| Largura de banda (Fast Data Transfer) | 100 GB / mês | 1 TB / mês | personalizado |
| Minutos de build | 100 / mês | 400 / mês | personalizado |
| Deployments (produção) | 100 / dia | 3,000 / dia | personalizado |
| Deployments de pré-visualização | ilimitados | ilimitados | ilimitados |

Os números acima são os limites publicados dos planos à data do conhecimento dos dados de treino; confirme-os em `vercel.com/docs/concepts/limits/overview`.

## Compreender as "GB-hours"

A quota de execução da Vercel é medida em **GB-hours**, definidas como:

```
GB-hours = (memory in GB) × (execution time in hours)
         × (number of invocations)
```

Exemplo: uma função configurada com 1 GB de memória, executada 100,000 vezes com uma duração média de 1 segundo:

```
1 GB × (1 / 3600) hours × 100,000 invocations
= 27.78 GB-hours
```

Uma quota de 100 GB-hours do plano Hobby permitiria ~3.6× esta carga. No plano Pro: 36×.

## REST API da Vercel

| Âmbito | Predefinição | Por |
| --- | --- | --- |
| REST API da Vercel | 1 req / sec | token |

A maioria dos endpoints REST da Vercel partilha esta predefinição. Os endpoints em lote (`/v13/bulk-deployments` etc.) permitem normalmente valores mais elevados. A API está documentada em `vercel.com/docs/rest-api`.

## Cabeçalhos que a Vercel emite

A REST API da Vercel utiliza a nomenclatura de cabeçalhos `RateLimit-*` em minúsculas, de acordo com o draft da IETF (RFC 9745):

```http
ratelimit-limit: 60
ratelimit-remaining: 59
ratelimit-reset: 60
retry-after: 60
```

É o formato de cabeçalhos mais limpo de todos os fornecedores deste repositório — `retry-after` é expresso em segundos (inteiro) e `ratelimit-*` segue exatamente o draft da IETF.

## Padrões práticos

### Escolher a memória e o timeout para caber no orçamento

Se estiver no Hobby (100 GB-hr/mo) e previr 1M de invocações/mês:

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

O compromisso: menos memória = menor custo por invocação, mas maior risco de falhas por OOM nos caminhos que consomem muita memória.

### Distinguir "limite do Hobby excedido" de "erro no código"

A Vercel devolve:
- HTTP 402 quando o limite do plano é excedido (as 100 GB-hr do Hobby).
- HTTP 500 em erros no código da função.
- HTTP 504 em timeouts da função.

É essencial distinguir estes casos: uma notificação de erro no código deve alertar quem está de prevenção; uma notificação de limite do plano excedido deve avisar a equipa de faturação / crescimento.

### Edge Functions vs Serverless Functions

Têm **quotas separadas**. Um projeto no Hobby dispõe de:
- 100 GB-hr/mo para Serverless Functions (Node.js / Python / Go / etc.)
- 500,000 invocações/mo para Edge Functions (isolates V8)

As Edge Functions são mais baratas por invocação, mas têm um limite rígido de 1MB para o tamanho do código e um modelo de execução diferente. Utilize Edge Functions para middleware executado no momento do pedido (autenticação, encaminhamento, atribuição de testes A/B) e Serverless Functions para caminhos de computação intensiva (processamento de imagens, geração de PDF).

## O que este artigo NÃO abrange

- A proteção DDoS da Vercel (camada separada).
- Os limites da cache de imagens de build.
- As quotas de retenção de logs.

São temas diferentes; consulte a documentação da Vercel.

## Fontes

- Visão geral dos limites (function / Edge / largura de banda / build / deploy): <https://vercel.com/docs/concepts/limits/overview>
- REST API: <https://vercel.com/docs/rest-api>
- Preços: <https://vercel.com/pricing>
- Runtime das Vercel Edge Functions: <https://vercel.com/docs/functions/edge-functions>
- Serverless Functions: <https://vercel.com/docs/functions/serverless-functions>
