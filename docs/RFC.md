# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados
- **Autor:** Larissa (Tech Lead)
- **Status:** Proposta / Em Revisão
- **Data:** 2026-05-19
- **Revisores:** Marcos (PM), Bruno (Engenheiro Pleno), Diego (Engenheiro Sênior), Sofia (Segurança)
- **ADRs Relacionadas:** [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-retry-com-backoff-e-dlq.md), [ADR-003](adrs/ADR-003-hmac-sha256-secret-por-endpoint.md), [ADR-004](adrs/ADR-004-at-least-once-com-x-event-id.md), [ADR-005](adrs/ADR-005-worker-em-processo-separado-polling.md), [ADR-006](adrs/ADR-006-reuso-padroes-existentes-projeto.md)

---

## 1. Resumo Executivo (TL;DR)
Esta RFC propõe a arquitetura técnica para a implementação do **Sistema de Webhooks de Notificação de Pedidos** no Order Management System (OMS). A solução atende a uma demanda urgente de clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) que atualmente realizam polling ineficiente em `GET /orders`. A arquitetura baseia-se no padrão **Transactional Outbox** em MySQL, worker dedicado em processo separado com polling de 2 segundos, política de retries com backoff exponencial (até 5 tentativas) com DLQ, autenticação criptográfica **HMAC-SHA256** com secret por endpoint e garantia de entrega **at-least-once** via header `X-Event-Id`.

---

## 2. Contexto e Problema
Atualmente, a plataforma não possui nenhum mecanismo de notificação externa. Clientes B2B dependem de requisições periódicas (`GET /orders`), gerando sobrecarga desnecessária na API, lentidão e risco de perda de oportunidades de negócio (com ameaça real de migração para concorrentes). O ciclo de vida do pedido (`src/modules/orders/order.service.ts`) já realiza transações complexas envolvendo estoque e histórico; portanto, qualquer mecanismo de notificação deve ser desacoplado e resiliente a falhas de rede dos parceiros.

---

## 3. Proposta Técnica (Visão Geral)
- **Persistência Transacional (Outbox)**: Inserção de eventos de mudança de status de pedidos (`webhook_outbox`) na mesma transação SQL Prisma que atualiza o pedido.
- **Processamento Assíncrono**: Worker isolado (`src/worker.ts`) executando polling a cada 2 segundos.
- **Resiliência e DLQ**: 5 tentativas com backoff progressivo (1m/5m/30m/2h/12h), seguido de envio para tabela de Dead Letter Queue (`webhook_dead_letter`) com replay manual via endpoint admin protegido.
- **Segurança**: Assinatura digital por HMAC-SHA256 (`X-Signature`), URLs estritamente HTTPS, secrets únicas por endpoint com rotação e grace period de 24 horas.
- **Idempotência**: Header `X-Event-Id` (UUID) para deduplicação no cliente (`at-least-once`).

---

## 4. Alternativas Consideradas
1. **Disparo HTTP Síncrono no OrderService**: Descartado devido ao risco de travamento da transação principal de pedidos em caso de lentidão ou queda do servidor cliente.
2. **Uso de Message Broker Externo (Redis Streams / RabbitMQ)**: Descartado por configurar *overengineering* para o tamanho atual do time e da operação, sendo o MySQL existente suficiente.
3. **Retry Infinito**: Descartado por acumular indefinidamente mensagens de clientes inativos ou com endpoints desativados.

---

## 5. Questões em Aberto
1. **Rate Limiting de Saída**: O volume de disparos simultâneos em picos de alteração de status em massa para um mesmo cliente deve ser limitado ou enviado livremente? (Decidido: monitorar em produção e implementar rate limiting em fase futura se necessário).
2. **Notificações por Email de Alerta**: Envio de alertas automáticos aos clientes após falhas consecutivas de webhook (Decidido: adiado para a fase 2).

---

## 6. Impacto e Riscos
- **Aumento de IO no MySQL**: Mitigado por índices dedicados e arquivamento futuro de eventos entregues.
- **Indisponibilidade de Clientes**: Mitigado pela política robusta de retries e DLQ.

---

## 7. Decisões Relacionadas (ADRs)
Ver conjunto completo em `docs/adrs/`.
