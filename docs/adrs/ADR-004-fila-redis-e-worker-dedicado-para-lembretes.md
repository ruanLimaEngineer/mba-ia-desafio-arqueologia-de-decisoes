# ADR-004: Fila Redis e worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12

## Contexto

Em 2020-02-11 a Clínica Movimento reclamou de pacientes recebendo o lembrete duas ou três vezes. Marcos Teixeira achou a causa no log: o comando `lembretes:enviar` rodou 14 minutos, mais do que o intervalo de 10 minutos do cron, e duas execuções pegaram os mesmos agendamentos. Juliana explicou que o envio era síncrono, com uma conexão SMTP por e-mail, e que o SMTP da VPS ficava lento à tarde (`contexto/slack/arquitetura.md`, 2020-02-11). Em 2019 o comando rodava em 20 segundos para três clínicas.

## Opções consideradas

1. **`withoutOverlapping` no schedule como paliativo.** Evita a duplicação, mas a execução seguinte só pula e os lembretes atrasam: não resolve o tempo. Ficou como complemento.
2. **Fila com driver `database`.** Descartada por Rafael: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, que já ficava apertado na VPS à tarde, e havia dúvida sobre em qual schema a tabela ficaria.
3. **Fila SQS.** Descartada: a empresa não estava na AWS, e Rafael não abriria conta só para ter fila ("se um dia a gente for pra lá a gente revê").
4. **Fila Redis com worker dedicado** (escolhida).

## Decisão

Mover o envio para uma fila Redis consumida por um worker em contêiner separado. O comando passa a se chamar `lembretes:enfileirar`: seleciona o que deve sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` (separada da `default`). Para não despachar duas vezes caso o worker atrase, usa-se um lock de cache por agendamento (sugestão de Marcos e Juliana). O `withoutOverlapping` permaneceu no schedule. Em produção (2020-02-17) o worker roda num contêiner `worker` com supervisor reiniciando em caso de queda.

## Consequências

### Positivas

- O comando de enfileirar passou a rodar em cerca de 3 segundos (Juliana, 2020-02-17) e não houve nova reclamação de duplicidade até o dia seguinte (Marcos, 2020-02-18).
- A mudança permitiu trocar o canal de envio sem mexer no enfileiramento (ver [ADR-005](ADR-005-interface-canallembrete-para-canais-de-lembrete.md)).

### Negativas

- Passa a existir um serviço adicional (Redis) e um processo adicional (worker) a operar. No HEAD, `docker-compose.yml` mantém `redis` e `worker` (`php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`).
- Comportamento sob falha do provedor precisou ser ajustado depois (timeout, tentativas e backoff, commit `83763e2`, 2024-03-12); essa calibração é um ajuste de parâmetros e não uma nova decisão.

## Evidências

- Slack: `contexto/slack/arquitetura.md`, mensagens de 2020-02-11 e 2020-02-12 (discussão) e 2020-02-17 (produção).
- Commits: `e4cf1d5` (redis e worker no docker-compose), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `8142e75` (evita lembrete duplicado na fila).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
