# ADR-002: Política de Retry com Backoff Exponencial e DLQ

## Status
Aceito

## Contexto
Endpoints de clientes B2B podem apresentar indisponibilidades temporárias, manutenções planejadas ou instabilidades de rede. Caso uma tentativa de envio de webhook falhe, o sistema não pode descartar o evento nem tentar infinitamente sem controle de intervalo.

## Decisão
Implementar uma política rígida de **5 tentativas** de reenvio com **backoff exponencial** nos seguintes intervalos progressivos: 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas (totalizando cerca de 15 horas de janela de recuperação). Após esgotar as 5 tentativas sem sucesso, o evento será movido para uma Dead Letter Queue (`webhook_dead_letter`) em tabela separada, contendo o payload, o motivo da falha e o timestamp. O reprocessamento da DLQ exigirá ação manual administrativa via endpoint protegido por role `ADMIN`.

## Alternativas Consideradas
1. **Retry Infinito**: Rejeitado pois acumularia eventos pendentes indefinidamente em caso de abandono ou desativação do endpoint pelo cliente.
2. **Retry Agressivo (ex: 3 tentativas em 30 minutos)**: Rejeitado por ser insuficiente para cobrir janelas reais de manutenção planejada de clientes (que podem durar até 2 horas).

## Consequências
### Positivas
- Resiliência alta contra quedas temporárias de sistemas parceiros.
- Preservação da performance da outbox principal isolando registros permanentemente falhos na DLQ.
- Controle administrativo explícito para replay manual.

### Negativas
- Eventos com falhas recorrentes ocupam espaço na tabela até a conclusão do ciclo de tentativas (mitigado por limpeza e arquivamento).
