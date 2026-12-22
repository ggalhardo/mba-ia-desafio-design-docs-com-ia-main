# Specification: Webhooks Contracts & Tracker Enhancement

## User Intent
Atualizar os contratos públicos no FDD (`docs/FDD.md`) para incluir:
1. Payloads de exemplo nos endpoints `GET /webhooks` e `GET /webhooks/:id/deliveries` (além de completar os quatro exemplos exigidos).
2. Adicionar `customerId` no cadastro (`POST /webhooks`), conforme definido na reunião às 09:32 (no body ou path; no body/request schema e contrato).
3. Completar o Tracker (`docs/TRACKER.md`) para cobrir NFR-03, NFR-04, riscos e matriz de erros, elevando a cobertura/completude acima de 80%.

## Invariants & Requirements (IDs)
- **ORD-01**: O endpoint `POST /webhooks` deve incluir obrigatoriamente o campo `customerId` no payload de requisição e resposta.
- **ORD-02**: Os endpoints `GET /webhooks` e `GET /webhooks/:id/deliveries` no `docs/FDD.md` devem conter exemplos claros e completos de payload JSON de resposta, totalizando quatro exemplos documentados (`POST /webhooks`, `GET /webhooks`, `GET /webhooks/:id/deliveries`, `POST /admin/webhooks/dead-letter/:id/replay` ou payload enviado).
- **ORD-03**: O `docs/TRACKER.md` deve cobrir explicitamente itens NFR-03, NFR-04, riscos e a matriz de erros mapeada, garantindo cobertura de rastreabilidade superior a 80%.

## Answers
- **Q1**: O `customerId` em `POST /webhooks` deve vir no body da requisição?
  - *Answer*: Sim, no body JSON conforme o padrão de requisições POST da aplicação.
- **Q2**: Quais NFRs adicionais devem ser cobertos no Tracker?
  - *Answer*: NFR-03 (Disponibilidade e Tolerância a Falhas do Worker) e NFR-04 (Segurança e Criptografia HMAC-SHA256).
- **Q3**: Quais riscos devem ser mapeados no Tracker?
  - *Answer*: Risco de indisponibilidade do endpoint parceiro (mitigado por retry/DLQ) e risco de estouro de outbox/dead-letter (mitigado por monitoramento).

## Out of Scope
- Alterações no código fonte de implementação dos repositories ou services de clientes/pedidos (a menos que estritamente necessário para sincronizar documentação/contrato).
- Criação de nova interface front-end.
