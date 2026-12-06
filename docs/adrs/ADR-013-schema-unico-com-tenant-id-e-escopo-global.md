# ADR-013: Schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relação:** supersedes [ADR-003](ADR-003-schema-por-clinica-para-isolamento-de-dados.md)
- **Relação:** depends on [ADR-012](ADR-012-criptografia-de-campos-e-hash-hmac-do-cpf.md)

## Contexto

Em 2022-04-12 o deploy da release 2.14 (campo de convênio) travou: `tenants:migrate` passou por 380 schemas, cerca de 50 segundos cada, e levou cerca de 5h30. Parte das clínicas ficou com erro 500 até seu schema ser migrado (`docs/postmortems/2022-04-12-deploy-travado.md`). Uma das ações foi "Avaliar o modelo de multi-tenancy", cumprida na reunião de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`), com dois problemas a resolver: o tempo de migration cresce com o número de clínicas (380 então, mais de 600 previstas até o fim de 2023) e o deploy tem estado misto.

## Opções consideradas

1. **Manter um schema por clínica e rodar as migrations em paralelo.** Protótipo de Juliana Prado: 8 processos reduziriam de 5h30 para perto de 50 minutos. Descartada: só reduz o tempo, que continua crescendo com o número de clínicas; o estado misto continua; paralelismo limitado pela carga do banco (Thiago Fonseca: índices em tabelas grandes em paralelo podem derrubar o desempenho).
2. **Um banco por clínica.** Descartada: piora a migração e a gestão de conexões, com o limite de conexões do RDS já uma preocupação.
3. **Schema único com Row Level Security (RLS) do Postgres.** Descartada: conflito com o pool de conexões (a variável de sessão pode vazar entre requisições) e falta de domínio da equipe. Rafael registrou que a ideia pode ser revisitada.
4. **Schema único com coluna `tenant_id` e escopo global na aplicação** (escolhida).

## Decisão

Unificar as tabelas das clínicas no schema `public`, com `tenant_id` em cada uma. Uma trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e o preenche na criação; um middleware identifica a clínica do usuário logado (ou do token, na API); `tenants:migrate` deixa de existir e volta o `php artisan migrate` comum. A migração só começaria depois da criptografia de campos em produção ([ADR-012](ADR-012-criptografia-de-campos-e-hash-hmac-do-cpf.md)). A janela de sábado foi concluída em 2022-06-27 com contagens batendo em todas as tabelas (Thiago, `contexto/slack/arquitetura.md`).

Esta decisão substitui a [ADR-003](ADR-003-schema-por-clinica-para-isolamento-de-dados.md).

## Consequências

### Positivas

- A migration roda uma vez só, qualquer que seja o número de clínicas, e o deploy deixa de ter estado misto.

### Negativas

- Uma consulta que escape do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigações da ata: testes de isolamento e revisão obrigatória desses usos; no HEAD existem `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` e `tests/Feature/Tenancy/IdentificarTenantTest.php`.
- A separação física deixa de existir, o que torna a criptografia de campos ainda mais relevante.

## Divergência entre fontes sobre o motivo

- A ata de 2022-05-20 e o postmortem dão como motivo o tempo de deploy e o estado misto. Na mesma ata, Rafael pediu para não vender a mudança como economia: o menor número de conexões e de metadados podia permitir uma instância RDS menor, efeito colateral "bem-vindo", "não foi motivo da escolha".
- Em 2023-10-17, no #geral, Helena Duarte escreveu "a unificação do banco foi pra economizar no RDS", e Thiago Fonseca confirmou que a conta caiu (`contexto/slack/geral.md`).
- **Fonte adotada:** a ata de 2022-05-20 (com o postmortem), por ser contemporânea da decisão, escrita por quem a tomou e por registrar explicitamente o que não foi o motivo. A mensagem de 2023 descreve um resultado observado, usado para um slide do conselho, e não o critério de escolha.

## Evidências

- Ata: `contexto/atas/2022-05-20-reuniao-tenancy.md`; Postmortem: `docs/postmortems/2022-04-12-deploy-travado.md`.
- Slack: `contexto/slack/arquitetura.md` (2022-06-27) e `contexto/slack/geral.md` (2023-10-17).
- Commits: `396964c` (escopo global), `e75b0d0` (middleware `IdentificarTenant`), `08fab1a` (tabelas no schema public com `tenant_id`), `f60eb60` (comando para copiar os dados), `827b1b7` (remove schema por clínica), `9356b12` (tenant pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
