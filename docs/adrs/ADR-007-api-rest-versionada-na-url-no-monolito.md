# ADR-007: API REST versionada na URL, dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relação:** relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em 2021-02-17 Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Beatriz precisaria de uma API, e "hoje tudo é Blade". `docs/ARQUITETURA.md` (julho de 2019) previa como próximo passo um app em React Native consumindo uma API GraphQL; esse caminho não foi o seguido, e as fontes não registram debate sobre GraphQL.

## Opções consideradas

1. **API REST dentro do monólito, em `routes/api.php`, com a versão na URL (`/api/v1/...`)** (escolhida). Beatriz: app de loja não força atualização e há paciente que ficará meses com a versão antiga, então o contrato não pode quebrar; se mudar muito, nasce uma `/api/v2` e a `v1` segue viva.
2. **Versão no header.** Marcos Teixeira disse ser mais "correto"; Beatriz concordou, mas preferiu a URL por ser mais fácil de enxergar no log e de rotear, e porque no app é só a base URL. Rafael: "vai de URL. simples".
3. **API GraphQL e/ou serviço separado.** Era o plano de 2019 em `docs/ARQUITETURA.md`; não foi discutido na conversa de 2021.

> **Needs Input:** por que o plano de GraphQL de 2019 foi abandonado. A conversa de 2021 parte direto para REST.

## Decisão

Expor o app do paciente por uma API REST versionada na URL (`/api/v1`), no mesmo monólito Laravel, com `routes/api.php` e controllers em `App\Http\Controllers\Api\V1`. Rafael: "REST, /api/v1, Sanctum com um token por dispositivo" (a autenticação está em [ADR-008](ADR-008-sanctum-com-token-por-dispositivo.md)). A `/api/v1` foi para produção em 2021-03-24.

## Consequências

### Positivas

- O contrato da v1 não quebra mesmo com apps antigos instalados. Em 2023-08-01 Beatriz registrou que o app 3.0 continuava usando `/api/v1` e não precisou de `v2` (`contexto/slack/arquitetura.md`).
- Reaproveita o monólito, os models e o tenancy existentes (ver [ADR-001](ADR-001-monolito-laravel-com-blade.md)).

### Negativas

- A API não é um serviço independente: escala e é implantada junto com o painel.
- O contrato precisa ser mantido por tempo indeterminado enquanto houver apps antigos em uso.

## Evidências

- Slack: `contexto/slack/arquitetura.md` (2021-02-17, 10:00 a 10:30; 2021-03-24; 2023-08-01).
- Commits: `c1f87bc` (horários livres do profissional), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `docs/ARQUITETURA.md`.
