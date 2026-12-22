# ADR-004: Garantia At-Least-Once com Identificador de Evento (X-Event-Id)

## Status
Aceito

## Contexto
Em ambientes distribuídos e integrações assíncronas via HTTP, falhas de rede transitórias podem exigir reentregas de webhooks. Garantir *exactly-once delivery* exigiria uma coordenação complexa de estado distribuído entre o nosso OMS e os sistemas de dezenas de clientes B2B, o que é inviável e considerado *overengineering*.

## Decisão
Adotar o modelo de entrega **At-Least-Once** (padrão de mercado utilizado por plataformas como Stripe e GitHub). Cada evento gerado na outbox receberá um identificador único universal (`event_id` do tipo UUID), enviado obrigatoriamente no header `X-Event-Id` da requisição HTTP. Ficará a cargo do sistema cliente realizar a deduplicação utilizando este identificador.

## Alternativas Consideradas
1. **Garantia Exactly-Once**: Rejeitado por exigir protocolo de confirmação distribuído bidirecional excessivamente complexo e frágil em integrações externas B2B.
2. **At-Most-Once (Sem Retries)**: Rejeitado por causar perda de eventos em caso de instabilidades momentâneas de rede ou quedas do cliente.

## Consequências
### Positivas
- Confiabilidade alta na entrega de mensagens sem perda de dados.
- Arquitetura simples, desacoplada e escalável.

### Negativas
- Transferência da responsabilidade de idempotência/deduplicação para os sistemas clientes (mitigada por documentação clara no portal do desenvolvedor).
