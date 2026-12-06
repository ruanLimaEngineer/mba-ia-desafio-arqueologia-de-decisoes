# HLD: Horalis (estado atual)

Retrato da Horalis no HEAD do repositório, conferido no código e na configuração versionada. Onde uma afirmação vem de rastros (e não do código), isso está dito. As decisões que explicam as escolhas estão nas ADRs, indexadas em [`adrs/README.md`](adrs/README.md). Os diagramas C4 do mesmo sistema estão em [`c4/`](c4/).

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. Cada clínica (tenant) usa o painel web para gerir profissionais, serviços, disponibilidade, pacientes e agendamentos; o paciente usa um app mobile (fora deste repositório) que consome uma API versionada; e o sistema envia lembretes automáticos de consulta por WhatsApp, com SMS de fallback.

Objetivos técnicos do sistema, como o código os realiza:

- isolar os dados de cada clínica num banco compartilhado, por `tenant_id` e escopo global ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md));
- proteger CPF e notas clínicas com criptografia de campo ([ADR-012](adrs/ADR-012-criptografia-de-campos-e-hash-hmac-do-cpf.md));
- enviar lembretes de forma assíncrona e sem duplicidade ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md));
- permitir rodar várias instâncias da aplicação sem estado local (sessão e anexos fora do disco da aplicação).

## 2. Arquitetura geral

Monólito Laravel 10 / PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) com painel em Blade e API REST `/api/v1` no mesmo projeto ([ADR-007](adrs/ADR-007-api-rest-versionada-na-url-no-monolito.md)). Banco PostgreSQL ([ADR-002](adrs/ADR-002-postgresql-como-banco-relacional.md)), Redis para fila, sessão e cache ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), [ADR-011](adrs/ADR-011-sessoes-no-redis.md)) e armazenamento de objetos compatível com S3 para anexos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)).

```
Recepção/profissional --> nginx --> PHP-FPM (app) --> PostgreSQL
Paciente (app mobile) --> /api/v1 --^        |------> Redis (sessão, cache, fila)
                                              |------> S3 (anexos, URL pré-assinada)
scheduler (schedule:work) --> lembretes:enfileirar --> Redis --> worker --> WhatsApp / SMS
```

**Ambientes.**

- *Desenvolvimento (versionado em `docker-compose.yml`)*: `nginx`, `app` (PHP-FPM), `worker`, `scheduler`, `postgres` 16, `redis` 7.2 e `s3` (`adobe/s3mock`, com o bucket `horalis-anexos`). Os canais de lembrete usam o driver `log` por padrão.
- *Produção*: não está no repositório. Segundo os rastros, roda na AWS ([ADR-009](adrs/ADR-009-migracao-da-vps-para-aws.md)): RDS, ElastiCache, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker e Sentry (`docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md`, 2021-06-07 e 2024-02-07). A configuração atual dessa infraestrutura precisa ser confirmada com o time.

## 3. Componentes

| Componente | Responsabilidade | Onde |
|---|---|---|
| Painel web | Agenda do dia, agendamentos, pacientes, profissionais, anexos, lista de espera | `routes/web.php`, `app/Http/Controllers/`, `resources/views/` |
| API do paciente | Login por token, horários livres, listar, criar e cancelar agendamentos (`/api/v1`) | `routes/api.php`, `app/Http/Controllers/Api/V1/` |
| Tenancy | `TenantContext`, escopo global `TenantScope`, trait `BelongsToTenant`, middleware `IdentificarTenant` (alias `tenant`) | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` |
| Agenda | Cálculo de horários livres (bloqueios, disponibilidades, conflitos) | `app/Agenda/Disponibilidade.php` |
| Lembretes | Comando `lembretes:enfileirar`, job `EnviarLembreteAgendamento`, interface `CanalLembrete`, canais `WhatsAppCloud` e `SmsTwilio`, `CanalComFallback`, `FabricaDeCanais` | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/`, `app/Lembretes/`, `config/lembretes.php` |
| Anexos | Gravação no S3 e URL temporária | `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php` |
| Criptografia | Hash HMAC-SHA256 do CPF; casts `encrypted` | `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php` |
| Eventos de status | Evento `AgendamentoStatusAlterado` com listeners `RegistrarMudancaDeStatus` e `AvisarListaEspera` | `app/Events/`, `app/Listeners/`, `app/Providers/EventServiceProvider.php` |
| Relatórios e manutenção | `relatorios:faltas`, comando de criptografia de dados existentes | `app/Console/Commands/` |
| Agendamento de tarefas | `lembretes:enfileirar` a cada 10 minutos, sem sobreposição | `app/Console/Kernel.php` |

## 4. Fluxo de requisição

**Painel (usuário da equipe).** nginx recebe a requisição e encaminha ao PHP-FPM; o middleware `auth` valida a sessão (guardada no Redis); `IdentificarTenant` busca o `Tenant` do `tenant_id` do usuário e o grava no `TenantContext`; os models com `BelongsToTenant` passam a filtrar por `tenant_id` e a preenchê-lo na criação; o controller responde com a view Blade.

**API do paciente.** O app faz `POST /api/v1/auth/token` com e-mail, senha, slug da clínica e nome do dispositivo e recebe um token Sanctum ([ADR-008](adrs/ADR-008-sanctum-com-token-por-dispositivo.md)). Nas demais rotas, `auth:sanctum` autentica o paciente e `tenant` identifica a clínica pelo `tenant_id` dele.

**Lembretes.** O `scheduler` executa `lembretes:enfileirar` a cada 10 minutos. Para cada clínica, o comando calcula "agora" no fuso da clínica (`Tenant::agora()`), seleciona agendamentos `agendado` ou `confirmado` ainda sem `lembrete_enviado_em` nas próximas 24 horas e despacha um job por agendamento, protegido por um lock de cache de uma hora. O `worker` consome a fila `notificacoes` e executa `EnviarLembreteAgendamento` (30 s de timeout, 3 tentativas, backoff de 30, 120 e 300 s), que envia pela cadeia WhatsApp e, em falha ou sem aceite, SMS ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)), e grava `lembrete_enviado_em`.

**Anexos.** O upload grava o arquivo no S3 em `tenants/{tenant_id}/agendamentos/{id}/{uuid}`; o download (`GET /anexos/{id}`) redireciona para uma URL pré-assinada que expira em 10 minutos.

## 5. Modelo de dados

Todas as tabelas de clínica ficam no schema `public` com `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)).

| Tabela | Conteúdo principal |
|---|---|
| `tenants` | `nome`, `slug` (único), `timezone` (padrão `America/Sao_Paulo`) |
| `users` | Equipe da clínica: `tenant_id`, `name`, `email`, `password`, `papel` (`admin`, `recepcao`, `profissional`); e-mail único por clínica |
| `profissionais`, `servicos` | Profissionais (`especialidade`, `registro`, `ativo`) e serviços (`duracao_minutos`) |
| `disponibilidades`, `bloqueios` | Faixas semanais por profissional e dias bloqueados (por profissional ou da clínica) |
| `pacientes` | `nome`, `cpf` (cifrado), `cpf_hash`, `telefone`, `email`, `data_nascimento`, `senha` (login do app), `aceita_whatsapp` |
| `agendamentos` | Paciente, profissional, serviço, `inicio`, `fim`, `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (cifrada), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` |
| `anexos` | `agendamento_id`, `caminho` no S3, `nome_original`, `tipo`, `tamanho` |
| `lista_espera` | Paciente, profissional e serviço opcionais, `data_desejada`, `avisado_em` |
| `personal_access_tokens`, `failed_jobs` | Tokens Sanctum e jobs com falha |

## 6. Interfaces públicas

**API `/api/v1`** (limite de 60 requisições por minuto por usuário ou IP):

| Método e rota | Função |
|---|---|
| `POST /api/v1/auth/token` | Login do paciente, devolve token |
| `GET /api/v1/horarios` | Horários livres de um profissional e serviço em uma data |
| `GET /api/v1/agendamentos` | Agendamentos do paciente (paginado) |
| `POST /api/v1/agendamentos` | Cria agendamento (409 se o horário foi ocupado, 422 se fora da agenda) |
| `DELETE /api/v1/agendamentos/{id}` | Cancela um agendamento do próprio paciente |

**Painel web** (login por e-mail e senha): `/login`, `/agenda`, `/agendamentos/novo`, `PATCH /agendamentos/{id}/status`, `/agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes` (com busca), `/profissionais`, `/lista-espera`. **Saúde:** `GET /health`.

**Integrações externas:** WhatsApp Cloud API da Meta, chamada direta ([ADR-015](adrs/ADR-015-whatsapp-cloud-api-direta-da-meta.md)); Twilio para SMS ([ADR-006](adrs/ADR-006-sms-via-twilio-como-canal-de-lembrete.md)); S3 para anexos; Sentry para erros.

## 7. Escalabilidade

- Sem estado local: sessão e cache no Redis, anexos no S3, fila no Redis. Isso permite várias instâncias atrás de um balanceador (`app/Http/Middleware/TrustProxies.php` lê os cabeçalhos `X-Forwarded-*` e o do ELB da AWS, mas a lista de proxies confiáveis, `$proxies`, está sem valor no código).
- Lembretes escalam pelo número de workers; o lock por agendamento evita enfileiramento duplicado.
- Migrations rodam uma vez, independentemente do número de clínicas.
- Limites conhecidos: o banco é um único PostgreSQL compartilhado por todas as clínicas; a busca de pacientes é feita no próprio banco (a maior clínica tem cerca de 30 mil pacientes, `contexto/slack/geral.md`, 2023-06-06).

## 8. Segurança

- **Isolamento entre clínicas:** `TenantScope` filtra todas as consultas dos models com `BelongsToTenant`; testes em `tests/Feature/Tenancy/`. Consultas que fujam do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) exigem revisão ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados na aplicação; busca por CPF pelo `cpf_hash` (HMAC-SHA256, chave `CPF_HASH_KEY`) ([ADR-012](adrs/ADR-012-criptografia-de-campos-e-hash-hmac-do-cpf.md)).
- **Autenticação:** sessão (Redis) para a equipe; tokens opacos Sanctum, um por dispositivo, para pacientes ([ADR-008](adrs/ADR-008-sanctum-com-token-por-dispositivo.md)).
- **Anexos:** nunca públicos; entrega por URL pré-assinada de 10 minutos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)). Upload limitado a 10 MB e aos tipos pdf, jpg, jpeg, png e txt.

## 9. Observabilidade

- **Erros:** Sentry (`config/sentry.php`, integração em `app/Exceptions/Handler.php`).
- **Logs:** canal `stderr` configurável por `LOG_CHANNEL`; mudanças de status e avisos à lista de espera são registrados em log.
- **Lembretes:** falhas por canal são logadas com aviso e `FalhaNoEnvioDoLembrete` marca o job como falho; `failed_jobs` guarda as falhas.
- **Saúde:** `GET /health`; o contêiner `app` tem healthcheck de prontidão.
- Não há métricas nem tracing no repositório.

## 10. Riscos

1. **Papéis sem autorização.** O campo `users.papel` (`admin`, `recepcao`, `profissional`) é gravado e exibido no painel, mas nenhuma regra de autorização por papel foi encontrada nos controllers ou rotas; todo usuário autenticado da clínica acessa as mesmas telas.
2. **Isolamento depende da disciplina do código.** Qualquer uso de SQL cru ou `withoutGlobalScopes` pode vazar dados entre clínicas (mitigado por testes, [ADR-013](adrs/ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)).
3. **Redis como ponto único para fila e sessão.** Uma indisponibilidade derruba lembretes e logins ([ADR-004](adrs/ADR-004-fila-redis-e-worker-dedicado-para-lembretes.md), [ADR-011](adrs/ADR-011-sessoes-no-redis.md)).
4. **Dependência de provedores de mensagens.** Falha da Meta ou do Twilio atrasa lembretes; o fallback cobre só a falha do WhatsApp ([ADR-014](adrs/ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)).
5. **Tokens Sanctum sem expiração configurada.** `config/sanctum.php` mantém `expiration` nulo ([ADR-008](adrs/ADR-008-sanctum-com-token-por-dispositivo.md)).
6. **Produção fora do repositório.** A infraestrutura real (AWS) não está versionada; este HLD a descreve a partir de rastros de 2021 a 2024.
7. **Documentação de arquitetura antiga.** `docs/ARQUITETURA.md` (julho de 2019) está desatualizado em vários pontos (infraestrutura, isolamento de dados, canais de lembrete, sessões e anexos); usar este HLD e as ADRs como referência.
8. **Chave do hash do CPF em desenvolvimento.** `.env.example` traz uma chave fixa de desenvolvimento; ela não deve ser usada fora do ambiente local.
9. **Proxies confiáveis sem valor definido.** `TrustProxies::$proxies` está nulo no código; atrás de balanceador, os cabeçalhos `X-Forwarded-*` só são honrados se a lista for configurada em outro lugar (não encontrado nas fontes).
