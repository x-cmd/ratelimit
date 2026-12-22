---
x-title: Rate limits do BandwagonHost — porta, banda e conexões da VPS
x-desc: "Os equivalentes a rate limit no nível da VPS do BandwagonHost: porta de saída 25 (SMTP) bloqueada por padrão, tetos mensais de banda, velocidade da porta de rede, limites flexíveis de conexões simultâneas e a ausência de uma tabela pública de rate limits de API."
x-sidebar: Rate limits do BandwagonHost
x-keywords: bandwagonhost, vps, porta 25, smtp banda, limite de conexões, it7 networks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits do BandwagonHost'
      inLanguage: 'pt-BR'
      about: 'Equivalentes a rate limit no nível da VPS no BandwagonHost'
---

# Rate limits do BandwagonHost — porta, banda e conexões da VPS

O BandwagonHost (hoje parte da IT7 Networks) é um **provedor de hospedagem VPS**, não um serviço de API. O enquadramento de "rate limit" que funciona para Cloudflare / GitHub / Vercel não se aplica perfeitamente aqui — o que há são restrições no nível de conexão e de tráfego de saída que *de fato* parecem rate limits quando sua carga de trabalho as pressiona.

## Porta de saída 25 (SMTP) — a principal restrição

| Superfície | Limite | Observações |
| --- | --- | --- |
| TCP/25 de saída (SMTP) | **bloqueada por padrão** | Todos os planos VPS, conforme os termos de serviço do BandwagonHost |

A saída SMTP é, de longe, o motivo mais comum para as pessoas se depararem com "o servidor de e-mail não consegue enviar e-mail" em instâncias VPS do BandwagonHost. O bloqueio existe para impedir que o espaço de IPs seja usado abusivamente como fonte de spam.

**Alternativas:**

1. **Peça o desbloqueio ao suporte.** Justifique o caso de uso (e-mail transacional de uma aplicação conhecida, não envio em massa). O BandwagonHost analisa e desbloqueia caso a caso, por cliente. É o caminho mais limpo.

2. **Use um provedor de e-mail transacional.** SendGrid, Mailgun, Postmark, Amazon SES — todos oferecem endpoints SMTP aos quais sua VPS se conecta pela porta 587 (ou 465 com TLS), que **não** é bloqueada. O provedor se encarrega da entrega aos destinatários.

3. **Use um provedor baseado em API.** Mailgun / Postmark / SendGrid / SES têm APIs HTTP que não usam SMTP em momento algum. Sua VPS faz uma chamada HTTPS e o provedor entrega o e-mail.

Se você realmente precisa de saída SMTP direta, **peça o desbloqueio** — tentar contornar o bloqueio com portas personalizadas ou relay SMTP via Gmail é frágil e arriscado perante os termos de serviço.

## Tetos de banda

| Nível do plano | Tráfego de saída mensal | Porta de rede |
| --- | --- | --- |
| VPS de entrada (1 GB de RAM, SSD de 20 GB) | 1 TB / mês | 1 Gbps |
| VPS intermediária (2 GB de RAM, SSD de 40 GB) | 2 TB / mês | 1 Gbps |
| Planos especiais / maiores | varia | 10 Gbps (alguns) |

São **tetos flexíveis** — o BandwagonHost avisa você quando se aproxima do limite e pode cobrar pelo excedente nos planos maiores. Throttling rígido não é comum.

Se você serve um tráfego significativo a partir de uma VPS do BandwagonHost (serviço público, hospedagem de arquivos grandes), monitore a transferência mensal e planeje-se em torno do teto.

## Conexões simultâneas

| Superfície | Limite | Observações |
| --- | --- | --- |
| Conexões TCP simultâneas por VPS | varia, teto flexível | Depende do plano; nenhum número fixo publicado |

O BandwagonHost não publica um teto de conexões por plano. Na prática, o gargalo costuma ser:

- A RAM da VPS (cada conexão consome algum estado no kernel).
- A velocidade da porta compartilhada (1 Gbps = ~10k requisições simultâneas/s com keepalive HTTP/1.1).

Se sua carga de trabalho atingir um gargalo de conexões, **faça upgrade do plano da VPS** em vez de esperar que algum teto específico seja aumentado.

## API do painel de controle

A área do cliente do BandwagonHost (onde você gerencia as instâncias VPS) tem rate limits próprios na API interna, mas eles **não são documentados** e o uso para **automação é desencorajado**. Os termos de serviço informam explicitamente que o acesso automatizado à área do cliente é analisado manualmente.

Para gerenciar programaticamente instâncias VPS do BandwagonHost, **use a API do SolusVM** (o backend do painel de controle deles), se disponível no seu plano, ou **use SSH e ferramentas de gerenciamento de configuração** (Ansible, SaltStack, bash puro) para fazer o trabalho localmente na própria VPS.

## O que NÃO faz parte dos rate limits do BandwagonHost

Este artigo não cobre:

- Proteção contra DDoS (os termos de serviço do BandwagonHost tratam denúncias de abuso caso a caso).
- Tráfego de entrada (sem teto; isso é normal em um provedor de hospedagem).
- Limites de CPU / RAM (são especificações do plano VPS, não rate limits).
- Limites de I/O de armazenamento (dependem do plano).

São questões diferentes; veja os termos de serviço e a comparação de planos do BandwagonHost para mais detalhes.

## Fontes

- Termos de serviço (bloqueio da porta 25, tetos de banda, aplicação dos termos): <https://bandwagonhost.com/terms.php>
- Planos e preços (tetos de banda por nível, velocidade da porta): <https://bandwagonhost.com/cart.php>
- Informações de rede e datacenters: <https://bandwagonhost.com/>
- API do SolusVM (backend do painel de controle) — documentação de terceiros: <https://docs.solusvm.com/>
- IT7 Networks (empresa controladora): <https://www.it7.net/>

**Status de verificação**: aguardando o scraper de CI. O bloqueio da porta 25 e os tetos de banda derivam dos termos de serviço; os números por plano precisam ser conferidos na página atual do carrinho.
