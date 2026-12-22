# ADR-003: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação

## Status
Aceito

## Contexto
Como os webhooks trafegam pela internet pública, os sistemas clientes B2B precisam validar a autenticidade das requisições e garantir que o payload não foi adulterado em trânsito. O uso de uma secret global para toda a plataforma representaria um risco sistêmico inaceitável em caso de vazamento.

## Decisão
Adotar o padrão **HMAC-SHA256** para assinar o corpo (`body`) de cada requisição de webhook. Cada endpoint cadastrado possuirá uma **secret única** gerada automaticamente pelo sistema. A assinatura será enviada no header `X-Signature`. Adicionalmente, será suportada a rotação de secrets com um *grace period* de 24 horas, durante o qual a secret antiga permanecerá ativa em paralelo para permitir que o cliente migre suas chaves sem downtime. O cadastro de URLs com protocolo HTTP simples será rejeitado por validação estrita (exigindo HTTPS obrigatório).

## Alternativas Consideradas
1. **Secret Global Única da Plataforma**: Rejeitado pois o comprometimento de um único cliente comprometeria a segurança de toda a operação de webhooks.
2. **Autenticação Básica (Basic Auth) ou Bearer Token fixo**: Rejeitado por não garantir integridade e proteção contra adulteração de payload e replay attacks.

## Consequências
### Positivas
- Segurança robusta e isolada por endpoint.
- Proteção contra adulteração de payloads e validação criptográfica direta pelo cliente.
- Suporte a rotação segura sem interrupção de entregas (*grace period*).

### Negativas
- Necessidade de implementação de rotinas de criptografia e gerenciamento de chaves no backend e no painel/API de gerenciamento.
