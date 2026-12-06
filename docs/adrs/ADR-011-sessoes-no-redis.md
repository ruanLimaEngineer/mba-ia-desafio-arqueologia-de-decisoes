# ADR-011: Sessões no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relação:** depends on [ADR-009](ADR-009-migracao-da-vps-para-aws.md)
- **Relação:** relates to [ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

O mesmo incidente de 2021-08-10 (segunda instância da aplicação atrás do balanceador) explicou uma segunda reclamação do dia: usuários deslogados "do nada". Juliana Prado identificou que a sessão estava em arquivo (`storage/framework/sessions`), e trocar de instância fazia perder a sessão (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

Nas fontes só aparece a solução adotada.

> **Needs Input:** se outras alternativas (sessão em banco, sessão sticky no balanceador) foram avaliadas e por que foram descartadas.

## Decisão

Mover a sessão para o Redis. Rafael Lima: "sessão é só `SESSION_DRIVER=redis`, usa a conexão que já existe", referindo-se ao ElastiCache da migração para a AWS ([ADR-009](ADR-009-migracao-da-vps-para-aws.md)). A mudança foi aplicada no commit `4e96d46` (2021-08-17) e entrou em produção junto com a volta das duas instâncias (2021-08-18).

## Consequências

### Positivas

- Sessão compartilhada entre instâncias. O padrão permanece no HEAD: `config/session.php` usa `redis` como driver padrão.

### Negativas

- A sessão passa a depender da disponibilidade do Redis, o mesmo serviço usado pela fila de lembretes ([ADR-004](ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md)).

O commit também alterou `config/cache.php`, mas a conversa não menciona cache; a intenção dessa parte da mudança não está documentada.

## Evidências

- Slack: `contexto/slack/arquitetura.md` (2021-08-10, 10:46 a 11:13; 2021-08-18).
- Commit: `4e96d46` (sessões no redis).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
