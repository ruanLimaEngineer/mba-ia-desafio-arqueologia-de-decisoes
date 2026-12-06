# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07

## Contexto

Até 2021 a Horalis rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, e backup diário feito pelo provedor (`docs/ARQUITETURA.md`). Em 2021-06-07, ao apresentar o novo responsável por infraestrutura (Thiago Fonseca), Rafael Lima registrou no canal #arquitetura: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (`contexto/slack/arquitetura.md`, 2021-06-07). A conversa que levou à decisão não está nas fontes.

## Opções consideradas

> **Needs Input:** quais alternativas foram avaliadas (outros provedores, ficar na VPS, outra topologia) e quais foram as razões de custo, disponibilidade ou escala por trás da migração. As fontes só registram o resultado. Falta ouvir Rafael Lima (já desligado) ou Helena Duarte, que acompanhou o negócio.

## Decisão

Migrar a produção da VPS para a AWS, com PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker em execução na AWS. Sinais de implementação no repositório: configuração para rodar atrás de load balancer (`69b2887`, 2021-05-11), remoção do script de deploy da VPS (`cad4e26`, 2021-06-08) e scheduler em contêiner próprio (`d93c79b`, 2021-06-15). O postmortem de 2022 confirma a topologia: RDS com uma instância, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache e Sentry (`docs/postmortems/2022-04-12-deploy-travado.md`).

## Consequências

### Positivas

- A aplicação passou a rodar atrás de um balanceador (`69b2887`) e, em 2021-08-09, com uma segunda instância (Thiago Fonseca, 2021-08-10); o postmortem de 2022 confirma duas instâncias atrás do balanceador.
- Disponibilizou Redis gerenciado (ElastiCache), reaproveitado para sessões ([ADR-011](ADR-011-sessoes-no-redis.md)).

### Negativas

- A primeira instância adicional expôs que anexos e sessões ainda eram locais ao servidor, causando 404 intermitente em anexos e logouts inesperados em 2021-08-10 (mesmas ADRs acima).
- O repositório só carrega o ambiente de desenvolvimento em Docker Compose; a descrição da produção vem de rastros (Slack e postmortem), e por isso a topologia atual precisa ser confirmada.

## Divergência entre fontes

`docs/ARQUITETURA.md` (atualizado pela última vez em julho de 2019) descreve a infraestrutura em uma VPS, com sessões em arquivo, anexos em disco local e deploy por `scripts/deploy.sh`. Essa descrição está superada pela mensagem de 2021-06-07 e pelo postmortem de 2022. Adotou-se o Slack de 2021 e o postmortem de 2022 por serem posteriores e por descreverem a mesma topologia.

## Evidências

- Slack: `contexto/slack/arquitetura.md` (2021-06-07).
- Commits: `69b2887`, `cad4e26`, `d93c79b`.
- Arquivos: `docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (removido; presente no histórico).
