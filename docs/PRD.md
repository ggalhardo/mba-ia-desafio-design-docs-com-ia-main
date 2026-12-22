# PRD (Product Requirements Document): Sistema de Webhooks de Notificação de Pedidos

## 1. Resumo e Contexto da Feature
A funcionalidade introduz um sistema robusto de Webhooks outbound no Order Management System (OMS) para notificar sistemas de clientes B2B em tempo real sempre que houver alteração de status em seus pedidos. A iniciativa responde a solicitações diretas de clientes estratégicos (Atlas Comercial, MaxDistribuição e Nova Cargo) que atualmente utilizam polling ineficiente em `GET /orders`.

## 2. Problema e Motivação
Atualmente, clientes precisam consultar periodicamente o endpoint de listagem de pedidos para detectar alterações de status. Isso gera carga desnecessária na infraestrutura, latência alta e insatisfação dos parceiros comerciais, com risco real de churn e perda de contratos.

## 3. Público-Alvo e Cenários de Uso
- **Público-alvo**: Desenvolvedores e arquitetos de sistemas integrados dos clientes B2B.
- **Cenários de uso**:
  - Cadastro, listagem e remoção de endpoints de webhook pelos clientes via API.
  - Recebimento automático e em tempo real (delay < 10s) de eventos de mudança de status (`PAID`, `SHIPPED`, etc.).
  - Auditoria e consulta do histórico de entregas de webhooks.

## 4. Objetivos e Métricas de Sucesso
- **Métrica 1**: Redução de 90% nas chamadas de polling `GET /orders` realizadas pelos clientes B2B participantes até 30 dias após o lançamento.
- **Métrica 2**: Taxa de entrega bem-sucedida de webhooks superior a 99.5% após ciclo de retries.
- **Métrica 3**: Latência fim-a-fim inferior a 10 segundos entre a mudança de status no OMS e o recebimento pelo cliente.

## 5. Escopo
### Incluso
- CRUD completo de configuração de webhooks (URL, filtros de status, secrets).
- Padrão Transactional Outbox integrado à transação de mudança de status de pedidos.
- Worker assíncrono em polling de 2 segundos.
- Política de 5 tentativas com backoff exponencial e Dead Letter Queue (DLQ).
- Autenticação por HMAC-SHA256 (`X-Signature`) e ID de evento (`X-Event-Id`).
- Endpoint administrativo para replay manual de DLQ.

### Fora de Escopo (Itens Descartados ou Adiados)
1. **Dashboard visual front-end**: Painel gráfico para gerenciamento de webhooks e logs por parte do cliente (descartado para esta fase; integração exclusivamente via API REST e documentação no portal).
2. **Notificações por email de alerta**: Envio de alertas automáticos por email após falhas consecutivas de webhook (adiado para a fase 2).
3. **Rate limiting de saída e retries infinitos**: Descartados por complexidade desnecessária na primeira entrega.

## 6. Requisitos Funcionais (FR)
- **FR-01**: O sistema deve permitir que clientes cadastrem endpoints de webhook informando URL HTTPS e lista de status desejados.
- **FR-02**: O sistema deve gerar automaticamente uma secret criptográfica única por endpoint no momento do cadastro.
- **FR-03**: O sistema deve permitir a listagem, edição e remoção de webhooks cadastrados.
- **FR-04**: O sistema deve disparar notificações automáticas sempre que o status de um pedido de um cliente for alterado.
- **FR-05**: O sistema deve garantir a entrega no padrão *at-least-once*, incluindo o header `X-Event-Id` UUID em cada requisição.
- **FR-06**: O sistema deve assinar cada payload de webhook usando HMAC-SHA256 e enviar a assinatura no header `X-Signature`.
- **FR-07**: O sistema deve registrar o histórico de entregas de cada webhook para consulta via endpoint `GET /webhooks/:id/deliveries`.
- **FR-08**: O sistema deve disponibilizar um endpoint administrativo protegido por role `ADMIN` para replay manual de mensagens na DLQ (`POST /admin/webhooks/dead-letter/:id/replay`).

## 7. Requisitos Não Funcionais (NFR)
- **NFR-01**: A latência de entrega dos webhooks não deve exceder 10 segundos no pior caso.
- **NFR-02**: Toutes as URLs de webhook cadastradas devem utilizar estritamente o protocolo HTTPS.
- **NFR-03**: O tamanho do payload do webhook não deve ultrapassar o limite de 64KB.
- **NFR-04**: O worker de processamento deve operar em processo separado da API principal para garantir isolamento de falhas.

## 8. Decisões e Trade-offs Principais
- Adoção de Outbox no MySQL em vez de Message Broker externo (priorizando simplicidade operacional frente a infraestrutura distribuída complexa).
- Delegação da responsabilidade de idempotência ao cliente através do `X-Event-Id` (evitando protocolo de *exactly-once* bidimensional custoso).

## 9. Dependências
- Disponibilidade do módulo de pedidos (`src/modules/orders`) e banco MySQL com Prisma.

## 10. Riscos e Mitigação
- **Risco 1**: Indisponibilidade prolongada do servidor do cliente B2B.
  - *Probabilidade*: Média | *Impacto*: Médio | *Mitigação*: Política de 5 tentativas com backoff exponencial progressivo até 12 horas e posterior envio para DLQ.
- **Risco 2**: Sobrecarga da tabela Outbox no MySQL por alto volume de pedidos.
  - *Probabilidade*: Baixa | *Impacto*: Alto | *Mitigação*: Criação de índices otimizados e planejamento de arquivamento periódico (purge) de registros antigos.

## 11. Critérios de Aceite
- Todos os 8 requisitos funcionalizados validados por testes de integração e unitários.
- Aprovação formal na revisão de segurança liderada por Sofia (HMAC e secrets).

## 12. Estratégia de Testes e Validação
- Testes unitários para cálculo de backoff, assinatura HMAC e validação de schemas Zod.
- Testes de integração cobrindo a transação atômica Outbox e o fluxo completo do worker.
