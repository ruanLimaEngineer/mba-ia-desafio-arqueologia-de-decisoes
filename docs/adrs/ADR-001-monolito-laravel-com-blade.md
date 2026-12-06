# ADR-001: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

No kickoff técnico de 2019-04-02 o time (Helena Duarte, Rafael Lima e Juliana Prado) precisava entregar um MVP de agendamento para três clínicas parceiras em três meses, com uso em produção no começo de julho de 2019. A ata registra que Rafael e Juliana dominavam PHP/Laravel e que o escopo do MVP era composto de formulários e listagens, sem necessidade de interface muito dinâmica (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2). O primeiro commit do repositório já nasce em Laravel 5.8 (`c5c258b`).

## Opções consideradas

1. **Monólito PHP/Laravel com telas renderizadas no servidor em Blade** (escolhida).
2. **Back-end em Node com uma SPA em React.** Descartada na ata: ninguém do time tinha experiência real com a combinação e o prazo do MVP não comportava a curva de aprendizado. Rafael comentou que poderia fazer sentido rever se houvesse app ou front mais rico, "mas não agora".

## Decisão

Construir a Horalis como um monólito Laravel com as telas em Blade, sem front-end separado e sem build de JavaScript. O commit `92b00f0` ("remove frontend do skeleton, vamos de blade puro") materializa a decisão no dia seguinte à ata, e `docs/ARQUITETURA.md` a descreve como "monólito Laravel (5.8) com as telas renderizadas no servidor em Blade".

## Consequências

### Positivas

- Um único projeto para manter, com o time já fluente na stack, que é o motivo registrado na ata.
- No HEAD o painel continua em Blade (`resources/views/`) e o framework evoluiu por upgrades de versão até Laravel 10 / PHP 8.2 (`composer.json`).

### Negativas

- O front fica acoplado ao back-end. A própria ata já admitia rever a decisão caso surgisse app ou front mais rico; o app do paciente acabou sendo atendido por uma API dentro do mesmo monólito, e não por um projeto separado (ver [ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md)).

## Evidências

- Ata: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Stack e forma de construir o sistema").
- Commits: `c5c258b` (projeto inicial, Laravel 5.8) e `92b00f0` (remove frontend do skeleton, vamos de blade puro).
- Arquivos: `composer.json`, `resources/views/`, `docs/ARQUITETURA.md`.
