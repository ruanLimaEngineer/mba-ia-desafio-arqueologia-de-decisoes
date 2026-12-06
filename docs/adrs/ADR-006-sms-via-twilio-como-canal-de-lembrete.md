# ADR-006: SMS via Twilio como canal de lembrete

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relação:** depends on [ADR-005](ADR-005-interface-canallembrete-para-canais-de-lembrete.md)
- **Relação:** amended by [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)

## Contexto

Em 2020-03-10 Helena Duarte relatou que, depois de conversar com seis clínicas, todas diziam o mesmo: o paciente não lê o e-mail. A Odonto Vila Mariana mediu que as faltas subiram para 22% em fevereiro. As clínicas pediam SMS e, muitas, WhatsApp (`contexto/slack/arquitetura.md`, 2020-03-10). Até então o lembrete era enviado por e-mail.

## Opções consideradas

1. **Continuar só no e-mail e melhorar texto e horário**, com lembretes 24h e 2h antes (proposta de Marcos Teixeira). Descartada por Helena (o paciente não abre o e-mail, não é questão de horário) e por Rafael ("ficar só no e-mail não resolve as faltas").
2. **WhatsApp.** Adiado: Juliana Prado apontou que o WhatsApp oficial era "bem burocrático"; Helena pediu apenas que o sistema ficasse preparado (ver [ADR-005](ADR-005-interface-canallembrete-para-canais-de-lembrete.md)).
3. **SMS por provedor externo** (escolhida). Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro".

> **Needs Input:** quais outros provedores de SMS foram comparados com o Twilio. A conversa só registra que Rafael "olhou o Twilio".

## Decisão

Adicionar o SMS como canal de lembrete, usando a API do Twilio como implementação de `CanalLembrete`. Entrou em produção em 2020-03-16, primeiro nas três clínicas parceiras originais e, no restante, na semana seguinte (Marcos Teixeira).

## Consequências

### Positivas

- Atende o pedido das clínicas por um canal que o paciente lê. Custo por mensagem na ordem de centavos, segundo Marcos (planilha enviada à Helena, sem valores nas fontes).

### Negativas

- Dependência de um provedor externo. Em 2024-03-12 uma instabilidade do Twilio (timeouts) deixou jobs de lembrete presos e alguns repetidos, o que levou a ajustar timeout, tentativas e backoff (`contexto/slack/arquitetura.md`, 2024-03-12; commit `83763e2`).
- Em 2023 o SMS deixou de ser o canal principal e virou fallback, com custo por mensagem e menor leitura citados por Rafael como motivos ([ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)).

## Evidências

- Slack: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16).
- Commits: `8aad430` (canal de sms, twilio), `ecca671` (config dos lembretes no env).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
