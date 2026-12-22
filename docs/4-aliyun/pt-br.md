---
x-title: Rate limits da Aliyun OpenAPI — padrão de 100 QPS e os códigos de erro Throttling
x-desc: "O rate limit padrão de 100 QPS por usuário da Aliyun OpenAPI; limites menores específicos de produto (ECS/RAM/CDN); os códigos de erro fora da RFC 6585 `Throttling.User / Throttling.Api / Throttling.CloudBox`; notas de implementação no cliente."
x-sidebar: Rate limits da Aliyun
x-keywords: aliyun, ratelimit, qps, openapi, throttling, código de erro, ecs, ram, cdn
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits da Aliyun OpenAPI'
      inLanguage: 'pt-BR'
      about: 'Rate limits por produto e códigos de erro da Aliyun OpenAPI'
---

# Rate limits da Aliyun OpenAPI

O rate limit da Aliyun difere do Cloudflare e do GitHub em um ponto essencial: **não há o cabeçalho padrão `Retry-After` da RFC 6585**. A Aliyun usa um esquema próprio de códigos de erro para indicar qual nível de rate limit foi atingido, e os clientes precisam interpretar o corpo da resposta para tratar cada nível.

## Limite global padrão

| Campo | Valor | Escopo |
| --- | --- | --- |
| QPS padrão | **100** | por usuário, por API |
| Janela | 1 segundo | deslizante |

A maioria dos endpoints da OpenAPI segue esse padrão. Mas **algumas APIs publicam um limite específico menor** — você não pode presumir que "100 QPS vale para tudo".

## Limites específicos por produto (verificação de CI pendente)

| Produto / API | Limite padrão | Observações |
| --- | --- | --- |
| ECS `CreateInstance` | 60 / minuto | Operações de criação costumam ter limites menores |
| ECS `RunCommand` | menor | A execução de comandos tem controles extras |
| RAM (usuários / grupos) | varia | O RAM normalmente tem cota própria |
| CDN refresh / prefetch | 100 / dia por domínio | Operações de escrita têm tetos diários |

> ⚠️ Todos os números acima estão marcados como `verified: false` — o scraper de CI precisa buscar a documentação oficial de cada produto e fazer a conferência cruzada antes da publicação. **Sempre confira na página atual do produto antes de colocar a integração no ar.**

## Esquema de códigos de erro (fora da RFC 6585)

A Aliyun OpenAPI NÃO retorna HTTP 429 para rate limiting. Quando o limite é acionado, ela retorna `HTTP 400` ou `HTTP 403`, e o campo `Code` no corpo da resposta indica qual nível foi atingido:

```json
{
  "RequestId": "...",
  "HostId": "...",
  "Code": "Throttling.User",
  "Message": "..."
}
```

Os três valores de `Code`:

| Code | Gatilho |
| --- | --- |
| `Throttling.User` | Rate limit por usuário atingido |
| `Throttling.Api` | Rate limit global por API atingido (outros tenants também estão no máximo) |
| `Throttling.CloudBox` | Rate limit por instância / por região atingido |

**Principal armadilha**: os clientes não podem decidir se devem tentar de novo apenas pelo status HTTP — é preciso interpretar o campo `Code` do corpo.

## Notas de implementação no cliente

```python
import time
import json
import requests

def call_aliyun(action, params, ak, sk):
    for attempt in range(5):
        response = requests.post(
            f"https://{params.pop('product')}.aliyuncs.com",
            params={"Action": action, **params}
        )
        body = response.json()
        code = body.get("Code", "")
        if not code.startswith("Throttling"):
            return body
        if code == "Throttling.User":
            time.sleep(1 + attempt)
        elif code == "Throttling.Api":
            time.sleep(5 + attempt * 2)
        elif code == "Throttling.CloudBox":
            time.sleep(60)
        else:
            raise RuntimeError(f"unexpected throttling: {code}")
    raise RuntimeError("rate limited after 5 tries")
```

Três pontos de atenção:

1. **Ramifique pelo campo `Code`.** `Throttling.User` (nível de usuário) se recupera em 1 segundo; `Throttling.Api` (nível de API) precisa de mais tempo; `Throttling.CloudBox` (nível de recurso) pode exigir dezenas de segundos.
2. **Diferencie o padrão do produto do limite real.** 100 QPS é o padrão, mas produtos específicos (criação no ECS, RDS, SLB) têm limites menores dedicados. Mantenha os valores reais por produto em `data/aliyun.yaml`.
3. **Não dependa de `Retry-After`.** A Aliyun não o emite; interpretar o campo `Code` é o único caminho confiável.

## Principais diferenças em relação a Cloudflare / GitHub

| Campo | Cloudflare | GitHub | Aliyun |
| --- | --- | --- | --- |
| Código de status HTTP | 429 | 429 | 400 / 403 |
| Detalhe do erro | cabeçalho `Retry-After` | cabeçalhos `X-RateLimit-*` | campo `Code` do corpo |
| Cota uniforme entre produtos? | sim (1200/5min) | parcial (core 5000, search 30) | não (por produto) |

## Links de referência

- Rate limits da API do ECS: <https://help.aliyun.com/document_detail/25485.html>
- Limites gerais da OpenAPI: veja a seção "Usage limits" de cada produto
- Limites da API do RAM: veja a documentação do produto RAM

Os números específicos precisam que o scraper de CI os grave em `data/aliyun.yaml`.

## Fontes

- Documentação geral de rate limit da OpenAPI: <https://help.aliyun.com/document_detail/146726.html>
- Rate limits da API do ECS: <https://help.aliyun.com/document_detail/25485.html>
- Limites da API do RAM: veja o índice da documentação do produto RAM <https://help.aliyun.com/product/28625.html>
- Limites de refresh / prefetch do CDN: <https://help.aliyun.com/document_detail/27256.html>
- Referência de códigos de erro (`Throttling.*`): <https://help.aliyun.com/document_detail/315526.html>
