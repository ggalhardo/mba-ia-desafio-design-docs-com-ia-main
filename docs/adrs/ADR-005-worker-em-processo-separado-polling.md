# ADR-005: Worker em Processo Separado com Polling de 2 Segundos

## Status
Aceito

## Contexto
O processamento e envio assíncrono dos webhooks precisa ocorrer de forma isolada para evitar que falhas ou lentidões externas afetem o ciclo de vida da API principal do OMS. Além disso, a latência máxima acordada com os clientes é de até 10 segundos, sendo desejável um tempo de entrega abaixo de 10 segundos.

## Decisão
Implementar o worker de processamento de webhooks (`webhook.worker.ts`) como um **processo Node.js separado** da API principal (com entrypoint próprio em `src/worker.ts` e script NPM dedicado), conectado ao mesmo banco de dados MySQL via Prisma Client instanciado independentemente. O worker executará uma estratégia de **polling em loop a cada 2 segundos**, buscando lotes de eventos pendentes na tabela de outbox.

## Alternativas Consideradas
Worker em Thread/Task embutida na própria instância da API: Rejeitado pois caso a API principal reinicie ou sofra crash, o worker interno seria interrompido ou perderia o contexto de execução contínua.

## Consequências
### Positivas
- Isolamento completo de falhas entre a API HTTP e o processamento de background.
- Atendimento rigoroso ao requisito de latência inferior a 10 segundos (latência de polling de 2s).
- Simplicidade de implantação sem dependência de message brokers pesados.

### Negativas
- Consumo constante de conexões de banco e CPU pelo loop de polling (mitigado por batching otimizado e índices adequados na tabela outbox).
