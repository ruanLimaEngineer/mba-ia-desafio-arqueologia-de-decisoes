# ADR-002: PostgreSQL como banco relacional

- **Status:** Accepted
- **Data:** 2019-04-02

## Contexto

A ata do kickoff de 2019-04-02 lista os "outros pontos de stack" do MVP em uma única linha por item, sem justificativa: "Banco: Postgres (o Rafael já deixou configurado)", hospedagem em uma VPS, SMTP do provedor, lembretes por cron e GitHub com `main` protegida (`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2). O primeiro commit do projeto já configura `DB_CONNECTION=pgsql` (`c5c258b`).

## Opções consideradas

Nenhuma alternativa de banco aparece nas fontes.

> **Needs Input:** quais bancos foram avaliados (por exemplo MySQL) e por que o PostgreSQL foi preferido. As fontes só registram que ele "já estava configurado" por Rafael. Falta ouvir quem participou do kickoff (Rafael Lima e Juliana Prado já deixaram a empresa; Helena Duarte ainda está).

## Decisão

Usar PostgreSQL como banco relacional da aplicação. O motivo não está registrado; o que está provado é a escolha e a data: ata de 2019-04-02 e configuração `pgsql` desde o commit inicial `c5c258b`.

## Consequências

### Positivas

- O banco dá suporte a schemas, recurso que o time usou logo em seguida para isolar as clínicas (ver [ADR-003](ADR-003-schema-por-clinica-para-isolamento-de-dados.md)).
- Permanece no HEAD: `docker-compose.yml` sobe `postgres:16.15-alpine` e `config/database.php` aponta para `pgsql`.

### Negativas

- Não há negativas registradas nas fontes.

## Evidências

- Ata: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack").
- Commit: `c5c258b` (projeto inicial, com `config/database.php` e `.env.example` em `pgsql`).
- Arquivos: `config/database.php`, `docker-compose.yml`.
