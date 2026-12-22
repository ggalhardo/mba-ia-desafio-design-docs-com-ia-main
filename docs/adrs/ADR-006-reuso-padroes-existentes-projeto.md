# ADR-006: Reuso Estrito dos Padrões Arquiteturais Existentes do Projeto

## Status
Aceito

## Contexto
O repositório base da aplicação (`src/`, `prisma/`, etc.) já possui uma arquitetura limpa bem definida baseada em módulos por domínio, tratamento centralizado de erros, logging estruturado com Pino e validações com Zod. Qualquer novo módulo precisa aderir rigorosamente a esses padrões para manter a coesão e manutenibilidade do código.

## Decisão
O módulo de webhooks (`src/modules/webhooks/`) seguirá exatamente os mesmos padrões arquiteturais já estabelecidos na base de código, reutilizando:
1. **Tratamento de Erros**: Classe base `AppError` e classes específicas mapeadas com códigos customizados com o prefixo `WEBHOOK_` (ex: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) capturadas pelo middleware central (`src/middlewares/error.middleware.ts`).
2. **Logging**: Instância global do `Pino` (`src/shared/logger/index.ts`).
3. **Validação**: Schemas Zod integrados com o middleware de validação (`src/middlewares/validate.middleware.ts`).
4. **Estrutura de Módulos**: Divisão padrão em `controller`, `service`, `repository`, `routes` e `schemas`.

## Alternativas Consideradas
Introduzir bibliotecas ou padrões de logging/erros diferentes para o subsistema de webhooks: Rejeitado por fragmentar a base de código e dificultar a depuração e monitoramento centralizado.

## Consequências
### Positivas
- Curva de aprendizado zero para os desenvolvedores que já conhecem a codebase.
- Integração nativa com middlewares de erro, logging e autenticação (`src/middlewares/auth.middleware.ts`).
- Manutenção da consistência arquitetural do OMS.

### Negativas
- Nenhuma.
