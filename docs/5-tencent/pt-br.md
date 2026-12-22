---
x-title: Rate limits da Tencent Cloud API 3.0 — padrão de 20 QPS e cabeçalhos X-RateLimit-*
x-desc: "O padrão de 20 QPS por usuário da Tencent Cloud API 3.0; os cabeçalhos `X-RateLimit-Limit / Remaining / Window` (os mais próximos do draft `RateLimit-*` da IETF entre os provedores de nuvem chineses); e `DescribeApiRateLimit` para consultar cotas programaticamente."
x-sidebar: Rate limits da Tencent Cloud
x-keywords: tencent, ratelimit, qps, cloud api 3.0, x-ratelimit-limit, x-ratelimit-remaining, describleapiratelimit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits da Tencent Cloud API 3.0'
      inLanguage: 'pt-BR'
      about: 'Rate limits e cabeçalhos de resposta da Tencent Cloud API 3.0'
---

# Rate limits da Tencent Cloud API 3.0

A Cloud API 3.0 da Tencent Cloud segue a abordagem "padrão de 20 QPS + cabeçalhos `X-RateLimit-*` padronizados" — entre os provedores de nuvem chineses, é **a que mais se aproxima do draft `RateLimit-*` da IETF**. O código do cliente fica mais limpo que na Aliyun, e o formato é mais padronizado que o do Cloudflare.

## Limite global padrão

| Campo | Valor | Escopo |
| --- | --- | --- |
| QPS padrão | **20** | por usuário, por API |
| Janela | 1 segundo | deslizante |
| Agregado da conta | 1.000 QPS | todas as APIs somadas (típico) |

20 QPS é mais restrito que os 100 QPS da Aliyun. **A premissa padrão deve ser 20**, e não valores otimistas como 100 ou 200.

## Limites específicos por produto (verificação de CI pendente)

| Produto | Limite padrão | Observações |
| --- | --- | --- |
| CVM (Cloud Virtual Machine) | normalmente 50–100 QPS | varia por instância / região |
| CDB (Cloud Database) | normalmente 50 QPS | operações de escrita têm limite menor |
| COS (Object Storage) | mais alto | caminho por SDK independente |
| CDN | varia por endpoint | refresh / prefetch têm tetos diários |
| VPC | normalmente 50 QPS | |

Os números específicos precisam que `data/tencent.yaml` seja combinado com `DescribeApiRateLimit` para verificação.

## Cabeçalhos de resposta (os mais próximos do draft `RateLimit-*` da IETF)

A Tencent Cloud API retorna, na maioria dos endpoints:

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 18
X-RateLimit-Window: 1
Retry-After: 1
```

- `X-RateLimit-Limit` — teto da janela atual (20)
- `X-RateLimit-Remaining` — chamadas restantes na janela
- `X-RateLimit-Window` — duração da janela em segundos
- `Retry-After` — segundos de backoff, apenas no 429

A nomenclatura é quase idêntica à `RateLimit-Limit / Remaining / Reset` da RFC 9745, apenas com o prefixo `X-`.

## `DescribeApiRateLimit`: consulta programática de cotas

A Tencent Cloud disponibiliza `DescribeApiRateLimit` para **ler a configuração real de cotas da sua conta** para cada API. Isso é útil para:

- Antes do lançamento: consultar cada API que você vai usar e confirmar os limites reais (em vez de presumir o padrão de 20)
- Monitoramento: executar `DescribeApiRateLimit` periodicamente para acompanhar as cotas no nível da conta e da API

```sh
tccli cam DescribeApiRateLimit \
  --ApiName "DescribeInstances"
```

Exemplo de resposta:

```json
{
  "ApiName": "DescribeInstances",
  "MaxRequestNum": 20,
  "Strategy": "RegionLevel",
  "WindowSeconds": 1
}
```

## Notas de implementação no cliente

```python
import time
import requests

def call_tencent(url, headers, max_retries=5):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", "1"))
        # Tencent Cloud's Retry-After is integer seconds
        time.sleep(retry_after)
    raise RateLimitExceeded()
```

Três observações:

1. **`Retry-After` é um número inteiro de segundos**, não uma string HTTP-date.
2. **A janela é de 1 segundo.** Uma requisição com falha + 1 segundo de espera geralmente bastam. Backoff exponencial é desnecessário na Tencent; uma simples espera + nova tentativa funciona.
3. **Use `X-RateLimit-Remaining` para controlar o orçamento.** Não fique repetindo requisições para sondar a cota — uma requisição com falha consome uma unidade da cota.

## Principais diferenças em relação a Aliyun / Cloudflare / GitHub

| Campo | Cloudflare | GitHub | Aliyun | Tencent |
| --- | --- | --- | --- | --- |
| QPS padrão | 1200/5min | 5000/h | 100/s | **20/s** |
| Status HTTP | 429 | 429 | 400/403 | 429 |
| Detalhe do erro | `Retry-After` | `X-RateLimit-*` | campo `Code` | `X-RateLimit-*` |
| Formato dos cabeçalhos | próprio | draft completo | nenhum | **o mais próximo do draft** |

## Links de referência

- Documentação geral de rate limit das APIs: <https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>

Os números específicos precisam que o scraper de CI os grave em `data/tencent.yaml`.

## Fontes

- Documentação geral de rate limit da Cloud API 3.0: <https://cloud.tencent.com/document/product/301/30495>
- Referência da API `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>
- Rate limits por produto (procure na documentação da API de cada produto em "API Call Limits" ou "Usage Limits" — a documentação da Tencent Cloud normalmente os rotula como 调用限制 / 使用限制):
  - CVM: <https://cloud.tencent.com/document/product/213>
  - CDB: <https://cloud.tencent.com/document/product/236>
  - COS: <https://cloud.tencent.com/document/product/436>
  - VPC: <https://cloud.tencent.com/document/product/215>
