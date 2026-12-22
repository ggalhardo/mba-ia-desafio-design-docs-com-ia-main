# ADR-001: Padrão Outbox no MySQL para Notificações de Webhook

## Status
Aceito

## Contexto
A aplicação precisa notificar sistemas B2B externos quando o status de um pedido muda. Mudar status de pedidos no `OrderService` (veja `src/modules/orders/order.service.ts`) já executa transações pesadas atualizando `orders`, inserindo em `order_status_history` e decrementando o estoque na tabela `products`. Disparar requisições HTTP síncronas durante essa transação traria acoplamento severo, latência elevada e riscos de inconsistência em caso de falha ou lentidão do endpoint externo do cliente.

## Decisão
Adotar o padrão **Transactional Outbox** utilizando o banco de dados MySQL existente via Prisma (`prisma/schema.prisma`). Quando o status de um pedido for alterado, o evento correspondente será inserido na tabela `webhook_outbox` dentro da mesma transação SQL (`prisma.$transaction`) que persiste a mudança de status do pedido. Um worker em processo separado fará o consumo assíncrono desses eventos.

## Alternativas Consideradas
1. **Disparo HTTP Síncrono no Service**: Rejeitado pois qualquer indisponibilidade ou lentidão do cliente causaria timeout ou falha na transação de mudança de status do pedido.
2. **Pub/Sub ou Message Broker Externo (ex. Redis Streams / RabbitMQ)**: Rejeitado por introduzir nova infraestrutura para um time pequeno, configurando *overengineering*, sendo que o MySQL existente já suporta a carga transacional e volumetria esperada.

## Consequências
### Positivas
- Garantia de atomicidade: se o status do pedido é alterado, o evento de webhook é garantidamente registrado na outbox.
- Ausência de dependência de infraestrutura externa adicional (sem brokers extras).
- Simplicidade operacional e facilidade de auditoria via SQL padrão.

### Negativas
- Aumento do volume de gravações no MySQL (mitigado por particionamento lógico via status e arquivamento futuro de registros entregues).
