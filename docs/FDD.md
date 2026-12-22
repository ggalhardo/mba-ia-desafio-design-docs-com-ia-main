# Feature Design Document (FDD): Sistema de Webhooks de Notificação de Pedidos

## 1. Contexto e Motivação Técnica
O Order Management System (OMS) precisa notificar sistemas externos B2B em tempo real (< 10 segundos) sobre mudanças de status nos pedidos. A implementação exige alta confiabilidade, transacionalidade atômica com o banco de dados, isolamento de falhas de rede de terceiros e segurança criptográfica.

## 2. Objetivos Técnicos
- Garantir transacionalidade zero-perda via padrão Outbox.
- Processamento assíncrono com worker em polling de 2s.
- Confiabilidade com 5 retries (backoff exponencial) e DLQ.
- Assinatura HMAC-SHA256 e validação de HTTPS.

## 3. Escopo e Exclusões
- **Incluso**: CRUD de webhooks, outbox, worker, retries, DLQ, replay admin, logs, métricas e tracing.
- **Excluído**: Dashboard visual front-end, notificações por email, rate limiting de saída (adiados).

## 4. Fluxos Detalhados
1. **Geração (Outbox)**: `OrderService.changeStatus` executa `prisma.$transaction`. Atualiza `orders`, insere em `order_status_history`, decrementa estoque e insere registro na tabela `webhook_outbox` se o cliente possuir webhook ativo para o status.
2. **Processamento (Worker)**: `src/worker.ts` roda em loop (polling a cada 2s), seleciona eventos pendentes, assina o payload com HMAC-SHA256 usando a secret do endpoint, injeta headers customizados e envia via HTTP POST com timeout de 10s.
3. **Retry e DLQ**: Em caso de falha HTTP ou timeout, incrementa tentativas, calcula próximo `nextRetryAt` (1m, 5m, 30m, 2h, 12h). Na 5ª falha, move o evento para `webhook_dead_letter`.
4. **Replay**: Administrador (`ROLE ADMIN`) executa `POST /admin/webhooks/dead-letter/:id/replay`, que re-insere o evento na outbox como pendente.

## 5. Contratos Públicos (Endpoints HTTP)

### 5.1 Cadastrar Webhook
- **POST** `/webhooks`
- **Headers**: `Authorization: Bearer <JWT>`, `Content-Type: application/json`
- **Request Body**:
  ```json
  {
    "customerId": "cust_uuid_456",
    "url": "https://partner.com/webhook",
    "statusFilter": ["PAID", "SHIPPED"]
  }
  ```
- **Response Status**: `201 Created`
- **Response Body**:
  ```json
  {
    "id": "wh_uuid_123",
    "customerId": "cust_uuid_456",
    "url": "https://partner.com/webhook",
    "secret": "whsec_abc123secret",
    "statusFilter": ["PAID", "SHIPPED"],
    "active": true,
    "createdAt": "2026-05-19T10:00:00.000Z"
  }
  ```

### 5.2 Listar Webhooks
- **GET** `/webhooks`
- **Headers**: `Authorization: Bearer <JWT>`
- **Response Status**: `200 OK`
- **Response Body**:
  ```json
  [
    {
      "id": "wh_uuid_123",
      "customerId": "cust_uuid_456",
      "url": "https://partner.com/webhook",
      "statusFilter": ["PAID", "SHIPPED"],
      "active": true,
      "createdAt": "2026-05-19T10:00:00.000Z"
    }
  ]
  ```

### 5.3 Histórico de Entregas
- **GET** `/webhooks/:id/deliveries`
- **Headers**: `Authorization: Bearer <JWT>`
- **Response Status**: `200 OK`
- **Response Body**:
  ```json
  {
    "webhookId": "wh_uuid_123",
    "deliveries": [
      {
        "id": "del_uuid_999",
        "eventId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
        "attempt": 1,
        "statusCode": 200,
        "success": true,
        "requestBody": {
          "eventType": "order.status_changed",
          "orderId": "ord_uuid_789"
        },
        "responseBody": "OK",
        "createdAt": "2026-05-19T10:00:02.000Z"
      }
    ]
  }
  ```

### 5.4 Replay de DLQ (Admin)
- **POST** `/admin/webhooks/dead-letter/:id/replay`
- **Headers**: `Authorization: Bearer <JWT (ADMIN)>`, `Content-Type: application/json`
- **Response Status**: `200 OK`
- **Response Body**: `{ "success": true, "message": "Webhook event replayed successfully" }`

### 5.5 Payload de Webhook Enviado ao Cliente
- **POST** `<partner-url>`
- **Headers**:
  - `Content-Type: application/json`
  - `X-Event-Id: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d`
  - `X-Webhook-Id: wh_uuid_123`
  - `X-Signature: sha256=a5f8...`
  - `X-Timestamp: 1716112800`
- **Request Body**:
  ```json
  {
    "eventId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "eventType": "order.status_changed",
    "timestamp": "2026-05-19T10:00:00.000Z",
    "orderId": "ord_uuid_789",
    "orderNumber": "ORD-2026-0001",
    "customerId": "cust_uuid_456",
    "fromStatus": "PENDING",
    "toStatus": "PAID",
    "totalCents": 15000
  }
  ```

## 6. Matriz de Erros Previstos
| Código de Erro | Status HTTP | Descrição / Motivo |
|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 Not Found | Endpoint de webhook especificado não foi encontrado. |
| `WEBHOOK_INVALID_URL` | 400 Bad Request | URL fornecida é inválida ou não utiliza protocolo HTTPS obrigatório. |
| `WEBHOOK_SECRET_REQUIRED` | 400 Secret Required | Falha ao gerar ou recuperar secret criptográfica. |
| `WEBHOOK_MAX_RETRIES_EXCEEDED` | 500 Internal Error | Evento esgotou tentativas e foi movido para DLQ. |
| `WEBHOOK_UNAUTHORIZED` | 401 Unauthorized | Token JWT inválido ou ausente. |
| `WEBHOOK_FORBIDDEN` | 403 Forbidden | Usuário sem privilégio ADMIN para reprocessamento de DLQ. |

## 7. Estratégias de Resiliência
- **Timeouts**: 10 segundos por requisição HTTP do worker.
- **Retries com Backoff Exponencial**: 1m -> 5m -> 30m -> 2h -> 12h (5 tentativas).
- **DLQ**: Isolamento de falhas definitivas.

## 8. Observabilidade
- **Métricas**: Contador de webhooks enviados com sucesso, falhas, eventos na DLQ e latência de entrega.
- **Logs**: Uso do Pino estruturado (`src/shared/logger/index.ts`) logando disparos, falhas, tentativas e auditorias de replay admin.
- **Tracing**: Propagação de correlation IDs e `X-Event-Id`.

## 9. Dependências e Compatibilidade
Node.js 18+, MySQL 8.0+, Prisma ORM, bibliotecas nativas de crypto (`crypto.createHmac`).

## 10. Critérios de Aceite Técnicos
- Transação atômica outbox funcional em testes unitários e de integração.
- Worker processando eventos com sucesso em até 2s.
- Validação HMAC-SHA256 correta e rejeição de URLs HTTP simples.

## 11. Riscos e Mitigação
- **Crescimento da Outbox**: Mitigado por índices e futuras políticas de purge/arquivamento de 30 dias.
- **Indisponibilidade de Terceiros**: Mitigado por retries e DLQ.

## 12. Integração com o Sistema Existente
Para integrar o módulo de webhooks sem alterar a arquitetura base, as seguintes modificações em arquivos existentes foram mapeadas:
1. `src/modules/orders/order.service.ts`: O método `changeStatus` será estendido para invocar uma função transacional `publishWebhookEvent(tx, order, fromStatus, toStatus)` dentro do `prisma.$transaction`, garantindo atomicidade estrita entre a mudança de status do pedido e a criação do evento na outbox.
2. `src/shared/errors/http-errors.ts`: Reutilização das classes de erro e adição dos erros específicos com prefixo `WEBHOOK_*`.
3. `src/middlewares/error.middleware.ts`: O middleware central continuará capturando e formatando automaticamente todos os erros gerados pelo novo módulo.
4. `src/routes/index.ts`: Registro das novas rotas do módulo de webhooks (`/webhooks` e `/admin/webhooks`) no roteador central da API.
