# Decisões arquiteturais da Horalis (2019 a 2025)

Reconstrução, a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`), das decisões que moldaram a Horalis. Cada ADR cita commits e arquivos verificáveis e marca como **Needs Input** o que as fontes não respondem. O retrato do sistema de hoje está em [`../HLD.md`](../HLD.md) e em [`../c4/`](../c4/).

## Linha do tempo

| # | Decisão | Status | Data |
|---|---------|--------|------|
| 001 | [Monólito Laravel com telas em Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted | 2019-04-02 |
| 002 | [PostgreSQL como banco relacional](ADR-002-postgresql-como-banco-relacional.md) | Accepted | 2019-04-02 |
| 003 | [Um schema por clínica para isolar os dados](ADR-003-schema-por-clinica-para-isolamento-de-dados.md) | Superseded | 2019-04-02 |
| 004 | [Fila Redis e worker dedicado para os lembretes](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md) | Accepted | 2020-02-12 |
| 005 | [Interface CanalLembrete para os canais de lembrete](ADR-005-interface-canallembrete-para-canais-de-lembrete.md) | Accepted | 2020-03-10 |
| 006 | [SMS via Twilio como canal de lembrete](ADR-006-sms-via-twilio-como-canal-de-lembrete.md) | Accepted | 2020-03-10 |
| 007 | [API REST versionada na URL, dentro do monólito](ADR-007-api-rest-versionada-na-url-no-monolito.md) | Accepted | 2021-02-17 |
| 008 | [Laravel Sanctum com um token por dispositivo](ADR-008-sanctum-com-token-por-dispositivo.md) | Accepted | 2021-02-17 |
| 009 | [Migração da VPS para a AWS](ADR-009-migracao-da-vps-para-aws.md) | Accepted | 2021-06-07 |
| 010 | [Anexos no S3 com URL pré-assinada](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Accepted | 2021-08-10 |
| 011 | [Sessões no Redis](ADR-011-sessoes-no-redis.md) | Accepted | 2021-08-10 |
| 012 | [Criptografia de campos e hash HMAC do CPF](ADR-012-criptografia-de-campos-e-hash-hmac-do-cpf.md) | Accepted | 2022-05-04 |
| 013 | [Schema único com tenant_id e escopo global](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) | Accepted | 2022-05-20 |
| 014 | [WhatsApp como canal principal, com fallback para SMS](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md) | Accepted | 2023-09-12 |
| 015 | [WhatsApp pela Cloud API da Meta, sem intermediário](ADR-015-whatsapp-cloud-api-direta-da-meta.md) | Accepted | 2023-09-12 |

Marcos do histórico que não são ADR, mas ajudam a ler a linha do tempo: lançamento do MVP em 2019-07-01, incidente do deploy de 2022-04-12 (origem da reavaliação do tenancy), saída de Rafael Lima em 2024-06-28 e chegada da Camila Rocha em 2024-08-05 (`contexto/slack/arquitetura.md`).

## Relações entre as ADRs

Setas cheias: `supersedes`, `amends` e `depends on` (a seta parte de quem substitui, emenda ou depende). Seta tracejada: `relates to`.

```mermaid
flowchart TD
    A001["ADR-001<br/>Monólito Laravel com telas em Blade<br/>Accepted"]
    A002["ADR-002<br/>PostgreSQL como banco relacional<br/>Accepted"]
    A003["ADR-003<br/>Um schema por clínica para isolar os dados<br/>Superseded"]
    A004["ADR-004<br/>Fila Redis e worker dedicado para os lembretes<br/>Accepted"]
    A005["ADR-005<br/>Interface CanalLembrete para os canais de lembrete<br/>Accepted"]
    A006["ADR-006<br/>SMS via Twilio como canal de lembrete<br/>Accepted"]
    A007["ADR-007<br/>API REST versionada na URL, dentro do monólito<br/>Accepted"]
    A008["ADR-008<br/>Laravel Sanctum com um token por dispositivo<br/>Accepted"]
    A009["ADR-009<br/>Migração da VPS para a AWS<br/>Accepted"]
    A010["ADR-010<br/>Anexos no S3 com URL pré-assinada<br/>Accepted"]
    A011["ADR-011<br/>Sessões no Redis<br/>Accepted"]
    A012["ADR-012<br/>Criptografia de campos e hash HMAC do CPF<br/>Accepted"]
    A013["ADR-013<br/>Schema único com tenant_id e escopo global<br/>Accepted"]
    A014["ADR-014<br/>WhatsApp como canal principal, com fallback para SMS<br/>Accepted"]
    A015["ADR-015<br/>WhatsApp pela Cloud API da Meta, sem intermediário<br/>Accepted"]
    A003 -->|depends on| A002
    A013 -->|supersedes| A003
    A005 -.->|relates to| A004
    A006 -->|depends on| A005
    A014 -->|amends| A006
    A007 -.->|relates to| A001
    A008 -->|depends on| A007
    A008 -.->|relates to| A003
    A010 -->|depends on| A009
    A011 -->|depends on| A009
    A011 -.->|relates to| A004
    A013 -->|depends on| A012
    A014 -->|depends on| A005
    A015 -->|depends on| A014
```

## Candidatos avaliados que não viraram ADR (regra dos 3 Es)

Uma decisão pede ADR quando é **estrutural** (molda mais de um componente), **evidente** (está no código ou nos rastros) e **estável** (vale por tempo suficiente). Os itens abaixo foram avaliados e ficaram de fora:

| Candidato | Evidência | Por que não pede ADR |
|-----------|-----------|----------------------|
| Upgrades de Laravel/PHP (6, 8, 9 e 10) | `5f57d55` (Laravel 6, 2019-12-10), `2069974` (Laravel 8, 2021-01-12), `9cae2ef` (Laravel 9, 2022-09-13), `40d1dc9` (Laravel 10 e PHP 8.2, 2023-07-11) | Manutenção de versão da mesma arquitetura: não é estrutural e é recorrente, não estável. Em 2023-07-05 Rafael registrou que "a api não mudou nada pra fora" (`contexto/slack/arquitetura.md`). |
| Troca do php-cs-fixer pelo Pint | `d179407` e `97ab0bf` (2023-01-10); aviso de Marcos Teixeira em `contexto/slack/geral.md` (2023-01-10) | Ferramenta de formatação: não é estrutural, não afeta nenhum componente em execução. |
| Teste do Meilisearch com Laravel Scout | `a08461f`, `0494bd3`, `8629f57`; reverts `307e564`, `a9de541`, `c99efbb` (2023-06-06); `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Experimento com prazo de duas semanas, revertido na `main`: nunca foi estável e não deixou nada no HEAD. O resultado (não compensou) está no Slack. |
| Hotfix do horário dos lembretes (UTC x fuso da clínica) | `81c9949` (2022-11-08); `contexto/slack/geral.md` (2022-11-08) | Correção de bug, sem escolha entre alternativas arquiteturais; o cálculo do "agora" no fuso de cada clínica vive em `Tenant::agora()` (`app/Models/Tenant.php`). |
| Janela de deploy fora do horário comercial e sem deploy na sexta | `docs/postmortems/2022-04-12-deploy-travado.md` (ações); `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2021-08-13) | Norma de processo, não decisão de arquitetura do software. |
| Ajuste de timeout, tentativas e backoff dos jobs | `83763e2` (2024-03-12); `contexto/slack/arquitetura.md` (2024-03-12) | Calibração de parâmetros do job existente depois de um incidente, dentro de um componente (a decisão estrutural é a [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)). |
| Remoção do canal de e-mail dos lembretes | `5b4aca3` (2023-12-05) | Remoção de uma implementação que deixou de ser usada depois da [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md); a interface permanece. O motivo exato não consta nas fontes (Needs Input), mas o efeito fica dentro de um componente. |
| Remoção do mailhog e fixação de versões de infra | `9ca4b39` (2024-06-11), `ea99585`, `3962b4f`, `c83bd4a`, `989d7cc` | Ajustes do ambiente de desenvolvimento e versões de imagens: não estrutural. |
| Evento `AgendamentoStatusAlterado` e listeners | `8aad4ed`, `9c5c3ab` (2022-10-04 e 2022-10-06) | Mecanismo interno do módulo de agenda e da lista de espera, sem discussão registrada e sem efeito sobre outros componentes; não é evidente como decisão. |
| Extração do serviço de disponibilidade | `e3b2252` (2025-01-21), `8cd4f7d` (2025-02-18) | Refatoração dentro de um componente (`app/Agenda/Disponibilidade.php`). |
| Intenções de `docs/ARQUITETURA.md` (API GraphQL, microsserviço de agenda em 2020) | `docs/ARQUITETURA.md`, seção "Próximos passos"; `dd800dc` | Planos que nunca foram implementados nem decididos: não são evidentes no código. A API do app seguiu outro caminho ([ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md)). |
| Adoção do Sentry | `2bc64ae` (2019-09-10); `config/sentry.php` | Registrada só pelo commit, sem discussão nem alternativas; ferramenta de suporte à observabilidade, sem efeito estrutural na aplicação. Se o time considerar relevante, vira ADR com Needs Input. |

## Decisões com Needs Input e divergências

- **Needs Input:** [ADR-002](ADR-002-postgresql-como-banco-relacional.md) (por que PostgreSQL), [ADR-005](ADR-005-interface-canallembrete-para-canais-de-lembrete.md), [ADR-006](ADR-006-sms-via-twilio-como-canal-de-lembrete.md), [ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md), [ADR-009](ADR-009-migracao-da-vps-para-aws.md) (motivo e alternativas da AWS), [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md), [ADR-011](ADR-011-sessoes-no-redis.md), [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md) e [ADR-015](ADR-015-whatsapp-cloud-api-direta-da-meta.md).
- **Divergência entre fontes:** [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md) (motivo da unificação: deploy x economia, adotada a ata de 2022-05-20) e [ADR-009](ADR-009-migracao-da-vps-para-aws.md) (`docs/ARQUITETURA.md` desatualizado em relação ao Slack e ao postmortem).
