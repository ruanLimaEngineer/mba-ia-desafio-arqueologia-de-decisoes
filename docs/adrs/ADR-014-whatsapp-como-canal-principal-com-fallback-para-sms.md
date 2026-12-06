# ADR-014: WhatsApp como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relação:** amends [ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md)
- **Relação:** depends on [ADR-005](ADR-005-interface-canallembrete-para-canais-de-lembrete.md)

## Contexto

Desde 2020 o SMS era o canal dos lembretes ([ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md)), com Helena Duarte pedindo WhatsApp desde então. Em 2023-09-12 Rafael Lima anunciou no #geral que, a partir daquele dia, o WhatsApp era o canal principal em todas as clínicas e o SMS ficava como fallback. Os números do piloto (40 clínicas, julho e agosto de 2023): faltas de 18% para 11% (`contexto/slack/geral.md`, 2023-09-12).

## Opções consideradas

1. **Ficar só no SMS.** Thiago Fonseca perguntou por que não. Rafael: o SMS é caro por mensagem e o paciente o lê muito menos que o WhatsApp; o piloto mostrou 18% de faltas como referência.
2. **WhatsApp como canal principal, com SMS de fallback** (escolhida).

> **Needs Input:** quem e quando decidiu rodar o piloto de julho e agosto de 2023. O Slack só traz o resultado do piloto, e o começo da implementação no repositório é de 2023-09-05 (`174d1ba`).

## Decisão

O WhatsApp passa a ser o canal principal. Só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes. Entrou como mais uma implementação de `CanalLembrete` ([ADR-005](ADR-005-interface-canallembrete-para-canais-de-lembrete.md)), com uma cadeia `CanalComFallback` que tenta o WhatsApp e cai para o SMS (commit `16d93d2`). O aceite fica no cadastro do paciente no painel (commit `e1dc55f`); no app, na versão seguinte.

Esta decisão emenda a [ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md): o SMS continua existindo, mas deixa de ser o canal principal.

## Consequências

### Positivas

- Queda de faltas de 18% para 11% no piloto, conforme Rafael. Helena pôde divulgar o número "nas clínicas do piloto".
- Quase nenhuma mudança no job (Marcos Teixeira).

### Negativas

- O envio por WhatsApp depende do consentimento do paciente e de template aprovado; na ausência ou em falha, o SMS (mais caro por mensagem, segundo Rafael) é usado.

## Evidências

- Slack: `contexto/slack/geral.md` (2023-09-12, 10:00 a 10:32).
- Commits: `16d93d2` (whatsapp como canal principal com fallback para sms), `e1dc55f` (opt-in de whatsapp no cadastro do paciente), `0e38e8f` (teste do fallback).
- Arquivos: `app/Lembretes/CanalComFallback.php`, `config/lembretes.php`, `app/Lembretes/FabricaDeCanais.php`.
