# ADR-008: Laravel Sanctum com um token por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relação:** depends on [ADR-007](ADR-007-api-rest-versionada-na-url-no-monolito.md)
- **Relação:** relates to [ADR-003](ADR-003-schema-por-clinica-para-isolamento-de-dados.md)

## Contexto

Na mesma conversa de 2021-02-17 sobre a API do app do paciente, Beatriz Nogueira propôs autenticação por JWT com `tymon/jwt-auth`, que usava em empregos anteriores. Juliana Prado levantou o problema de revogação: se o paciente perde o celular ou a clínica bloqueia o paciente, como derrubar um token stateless (`contexto/slack/arquitetura.md`, 2021-02-17).

## Opções consideradas

1. **JWT (`tymon/jwt-auth`) com blacklist em cache ou token curto com refresh.** Rafael observou que isso "reinventa sessão em cima de jwt".
2. **Laravel Sanctum** (escolhida): token opaco guardado no banco, revogar é apagar a linha; é oficial do Laravel e evita uma dependência de terceiro (Beatriz).

## Decisão

Autenticar a API com Laravel Sanctum, com um token por dispositivo. Como o paciente faz login antes de a clínica ser conhecida, o login recebe o slug da clínica e o app envia o header `X-Clinica`; a tabela `personal_access_tokens` fica no schema da clínica e o middleware ajusta o `search_path` antes do Sanctum (Rafael, 2021-02-18). Essa parte do desenho mudou com a unificação do banco: o tenant passou a ser identificado pelo dono do token (commit `9356b12`, 2022-07-12; ver [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)).

## Consequências

### Positivas

- Revogação simples (apagar o token), a necessidade que motivou a escolha.
- Sem dependência externa de JWT.

### Negativas

- Os tokens ficam no banco e exigem consulta a cada requisição autenticada (consequência do modelo de token opaco; não foi discutida nas fontes).
- No HEAD `config/sanctum.php` mantém `expiration` como `null`; uma migration de 2023 acrescentou a coluna `expires_at` (`database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`). As fontes não explicam o uso dessa coluna.

## Evidências

- Slack: `contexto/slack/arquitetura.md` (2021-02-17, 10:20 a 10:30; 2021-02-18, 15:12 e 15:20).
- Commits: `4381c6b` (instala sanctum), `e75f608` (login do paciente por token), `9356b12` (tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
