# Tracker de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook com URL HTTPS e filtros de status | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Geração automática de secret única por endpoint | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | CRUD (listar, editar, remover) de webhooks | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Disparo automático de notificações na mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Garantia at-least-once com header X-Event-Id UUID | TRANSCRICAO | [09:24] Diego |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Assinatura HMAC-SHA256 no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Consulta de histórico de entregas (GET /webhooks/:id/deliveries) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Replay manual de DLQ via endpoint protegido ADMIN | TRANSCRICAO | [09:18] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência de entrega inferior a 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Uso obrigatório de protocolo HTTPS nas URLs | TRANSCRICAO | [09:23] Sofia |
| RFC-PROP-01 | docs/RFC.md | Decisão | Padrão Outbox em MySQL para transacionalidade atômica | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | docs/RFC.md | Decisão | Worker em processo separado com polling de 2 segundos | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-01 | docs/RFC.md | Trade-off / Alternativa | Rejeição de disparo HTTP síncrono no OrderService | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Trade-off / Alternativa | Rejeição de Message Broker externo (overengineering) | TRANSCRICAO | [09:07] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em Aberto | Rate limiting de saída para grandes volumes | TRANSCRICAO | [09:38] Diego |
| FDD-FLUX-01 | docs/FDD.md | Fluxo / Integração | Inserção na outbox dentro da transação em OrderService | CODIGO | src/modules/orders/order.service.ts |
| FDD-FLUX-02 | docs/FDD.md | Fluxo / Integração | Reutilização de tratamento de erros com AppError | CODIGO | src/shared/errors/app-error.ts |
| FDD-FLUX-03 | docs/FDD.md | Fluxo / Integração | Uso de logger estruturado Pino | CODIGO | src/shared/logger/index.ts |
| FDD-FLUX-04 | docs/FDD.md | Fluxo / Integração | Validação de schemas com Zod e validate middleware | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-FLUX-05 | docs/FDD.md | Fluxo / Integração | Registro de rotas e autenticação JWT middleware | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-CONT-01 | docs/FDD.md | Contrato HTTP | Endpoint POST /webhooks para cadastro | TRANSCRICAO | [09:31] Marcos |
| FDD-CONT-02 | docs/FDD.md | Contrato HTTP | Endpoint GET /webhooks para listagem | TRANSCRICAO | [09:33] Bruno |
| FDD-CONT-03 | docs/FDD.md | Contrato HTTP | Endpoint GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-CONT-04 | docs/FDD.md | Contrato HTTP | Endpoint POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:18] Diego |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Adoção do padrão Transactional Outbox em MySQL | TRANSCRICAO | [09:06] Diego |
| ADR-002 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Decisão | 5 tentativas, backoff progressivo (1m/5m/30m/2h/12h) e DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003 | docs/adrs/ADR-003-hmac-sha256-secret-por-endpoint.md | Decisão | Autenticação HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:20] Sofia |
| ADR-004 | docs/adrs/ADR-004-at-least-once-com-x-event-id.md | Decisão | Garantia at-least-once com header X-Event-Id | TRANSCRICAO | [09:24] Diego |
| ADR-005 | docs/adrs/ADR-005-worker-em-processo-separado-polling.md | Decisão | Worker em processo separado com polling de 2s | TRANSCRICAO | [09:09] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-padroes-existentes-projeto.md | Decisão | Reuso estrito dos padrões existentes da codebase | CODIGO | src/modules/orders/order.service.ts |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Disponibilidade e isolamento de falhas de rede no worker | TRANSCRICAO | [09:12] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Segurança criptográfica e integridade HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia |
| RISK-01 | docs/PRD.md / RFC.md | Risco | Indisponibilidade prolongada do endpoint parceiro (Mitigado por Retry/DLQ) | TRANSCRICAO | [09:15] Diego |
| RISK-02 | docs/PRD.md / RFC.md | Risco | Sobrecarga na tabela Outbox por volume massivo (Mitigado por polling e indexes) | TRANSCRICAO | [09:10] Diego |
| ERR-01 | docs/FDD.md | Matriz de Erros | WEBHOOK_NOT_FOUND (404) | CODIGO | src/modules/webhooks |
| ERR-02 | docs/FDD.md | Matriz de Erros | WEBHOOK_INVALID_URL (400) | CODIGO | src/modules/webhooks |
| ERR-03 | docs/FDD.md | Matriz de Erros | WEBHOOK_SECRET_REQUIRED (400) | CODIGO | src/modules/webhooks |
| ERR-04 | docs/FDD.md | Matriz de Erros | WEBHOOK_MAX_RETRIES_EXCEEDED (500/DLQ) | CODIGO | src/modules/webhooks |
