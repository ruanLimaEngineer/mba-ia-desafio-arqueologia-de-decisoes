# ADR-005: Interface CanalLembrete para os canais de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relação:** relates to [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

Em 2020-03-10, ao decidir acrescentar SMS aos lembretes (ver [ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md)), Helena Duarte pediu que o sistema ficasse "preparado" para um futuro WhatsApp. Rafael Lima respondeu que o job não chamaria o provedor diretamente (`contexto/slack/arquitetura.md`, 2020-03-10). Os lembretes já passavam pela fila ([ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).

## Opções consideradas

1. **O job chamar o provedor de SMS direto.** Rejeitada por Rafael na própria conversa.
2. **Interface `CanalLembrete` com `enviar($paciente, $mensagem)`**, com o e-mail como uma implementação e o SMS como outra (escolhida).

Não há registro de outras alternativas.

> **Needs Input:** se a escolha entre canais por clínica foi considerada além do "um canal pra todo mundo, configurado no .env", que Rafael definiu como solução "por enquanto simples". As fontes não dizem por que a configuração por clínica foi adiada, nem se chegou a ser avaliada.

## Decisão

Introduzir uma interface `CanalLembrete` e fazer o job depender dela, não de um provedor. Cada canal (e-mail, SMS, e mais tarde WhatsApp) é uma implementação. Por enquanto um único canal para todas as clínicas, escolhido por configuração em `.env` (commit `ecca671`, "config dos lembretes no env").

## Consequências

### Positivas

- Um novo canal entra como mais uma implementação, sem mexer no job. Isso se confirmou em 2023, quando Marcos Teixeira disse que o WhatsApp "entrou como mais uma implementação do `CanalLembrete`" e Juliana Prado comentou que "a interface de 2020 se pagou" (`contexto/slack/geral.md`, 2023-09-12; ver [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)).

### Negativas

- Não há negativas registradas nas fontes.

## Evidências

- Slack: `contexto/slack/arquitetura.md` (2020-03-10, 10:24 a 10:30) e `contexto/slack/geral.md` (2023-09-12, 10:05 e 10:06).
- Commits: `850b301` (interface de canal pros lembretes), `ecca671` (config dos lembretes no env).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`.
