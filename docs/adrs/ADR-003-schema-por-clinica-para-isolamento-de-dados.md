# ADR-003: Um schema por clínica para isolar os dados

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relação:** depends on [ADR-002](ADR-002-postgresql-como-banco-relacional.md)
- **Relação:** superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto

Como o sistema guardaria dados de saúde de pacientes, que a LGPD trata como dados sensíveis, o advogado da empresa (Dr. Otávio) recomendou, segundo a ata do kickoff de 2019-04-02, que os dados de cada clínica ficassem isolados da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica para outra (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3). `docs/ARQUITETURA.md` repete o motivo: "Essa foi a orientação do advogado da empresa".

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`), com as mesmas tabelas em cada um (escolhida).
2. **Banco único com coluna `clinica_id` em cada tabela**, filtrada nas consultas. Descartada na ata pelo risco de vazamento: basta uma consulta sem o filtro para mostrar dados de outra clínica.

## Decisão

Isolar cada clínica em seu próprio schema do PostgreSQL. A aplicação identifica a clínica pelo usuário logado e troca o `search_path` da conexão a cada requisição. Rafael ficou responsável por rodar as migrations em todos os schemas e por criar o schema de uma clínica nova. Implementação: middleware `DefinirSchemaTenant` e migrations separadas em `database/migrations/tenant` (`7a4da6a`), comando `tenants:migrate` (`797ec44`) e comando `tenants:criar` (`47031f4`).

## Consequências

### Positivas

- Uma consulta esquecida sem filtro não enxerga outra clínica (motivo registrado na ata).

### Negativas

- O custo de migração cresce com o número de clínicas. O postmortem de 2022-04-12 mostra o efeito: `tenants:migrate` passou por 380 schemas em cerca de 5h30, e todas as clínicas tiveram erro 500 em algum momento (`docs/postmortems/2022-04-12-deploy-travado.md`). Esse incidente originou a reavaliação do modelo e a troca descrita na [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md).
- Toda migration de tabela da clínica precisava ir para `database/migrations/tenant`; se fosse para a pasta normal, a tabela só existia em `public` (`docs/ARQUITETURA.md`).

## Evidências

- Ata: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas").
- Commits: `7a4da6a`, `797ec44`, `47031f4`.
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php` e `database/migrations/tenant` (ambos removidos depois, presentes no histórico da `main`); `docs/postmortems/2022-04-12-deploy-travado.md`.
