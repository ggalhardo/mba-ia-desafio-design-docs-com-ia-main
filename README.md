# Desafio: Design Docs Gerados por IA - Sistema de Webhooks de Notificação de Pedidos

## Sobre o Desafio
Este repositório apresenta o pacote completo de documentação técnica (Design Docs) para a implementação da feature de **Sistema de Webhooks de Notificação de Pedidos** em um Order Management System (OMS) Node.js/TypeScript. A partir da transcrição de uma reunião técnica de 55 minutos (`TRANSCRICAO.md`) e da análise aprofundada do código-fonte existente (`src/`, `prisma/`), estruturou-se uma documentação de nível acionável cobrindo PRD, RFC, FDD, 6 ADRs arquiteturais, Tracker de Rastreabilidade e o registro detalhado da jornada de produção.

## Ferramentas de IA Utilizadas
- **Gemini 2.5 Flash / Copilot**: Utilizados como ferramentas principais de análise da transcrição, extração de requisitos, cruzamento com o código-fonte e redação estruturada dos documentos técnicos.
- **VS Code**: Ambiente de desenvolvimento para validação de caminhos reais, estruturação de arquivos Markdown e garantia de rastreabilidade.

## Workflow Adotado
O trabalho foi conduzido seguindo uma metodologia estrita spec-driven em 5 etapas principais:
1. **Análise de Contexto**: Leitura cruzada da transcrição (`TRANSCRICAO.md`) e do modelo de dados/código (`prisma/schema.prisma`, `src/modules/orders/order.service.ts`).
2. **ADRs (Decisões Arquiteturais)**: Produção inicial das 6 ADRs cobrindo as decisões centrais discutidas pelo time técnico.
3. **RFC (Request for Comments)**: Consolidação da proposta arquitetural de alto nível, alternativas descartadas e questões em aberto.
4. **FDD (Feature Design Document)**: Detalhamento de implementação, fluxos, contratos HTTP, matriz de erros e integração profunda com 4 arquivos reais do código base.
5. **PRD & Tracker**: Definição de escopo, métricas, requisitos e o Tracker de Rastreabilidade cruzando 100% dos itens com timestamps da transcrição ou caminhos do código.

## Prompts Customizados Utilizados
Durante a produção, utilizou-se prompts direcionados para evitar alucinações e garantir rigor técnico:

### Prompt 1: Extração e Rigor nas ADRs
```text
A partir da TRANSCRICAO.md e da codebase em src/, elabore um ADR no formato MADR para a decisão de [Tópico]. 
Certifique-se de referenciar arquivos reais da aplicação (como src/modules/orders/order.service.ts), listar pelo menos 1 alternativa real discutida na reunião com seu respectivo trade-off de descarte, e detalhar consequências positivas e negativas. Não invente restrições fora da transcrição.
```

### Prompt 2: Mapeamento de Integração FDD com Código Real
```text
Escreva a seção "Integração com o Sistema Existente" do FDD para o módulo de webhooks. 
Você DEVE nomear pelo menos 4 caminhos de arquivo reais do projeto base (ex: src/modules/orders/order.service.ts, src/shared/errors/app-error.ts, etc.) e explicar exatamente como o novo subsistema se conectará a cada um deles sem quebrar os padrões arquiteturais vigentes.
```

## Iterações e Ajustes
- **Iteração 1**: Na primeira geração do PRD, a IA incluiu itens de escopo genéricos como dashboards web e envio de emails. Após revisão crítica com base estrita na transcrição, esses itens foram movidos para a seção "Fora de Escopo" (visto que foram explicitamente descartados por Marcos e Larissa na call).
- **Iteração 2**: O formato inicial dos contratos no FDD estava sem headers de segurança. Foram feitas correções manuais e via prompts refinados para adicionar obrigatoriamente os headers `X-Event-Id`, `X-Signature`, `X-Webhook-Id` e `X-Timestamp`.

## Como Navegar pela Entrega
A ordem sugerida de leitura e validação da documentação é:
1. `docs/adrs/`: Decisões arquiteturais fundamentais (ADR-001 a ADR-006).
2. `docs/RFC.md`: Proposta técnica geral e alternativas consideradas.
3. `docs/FDD.md`: Especificação técnica de implementação e integração com o código.
4. `docs/PRD.md`: Requisitos de produto, métricas e escopo.
5. `docs/TRACKER.md`: Matriz de rastreabilidade cruzando cada item à sua origem na transcrição ou código.
