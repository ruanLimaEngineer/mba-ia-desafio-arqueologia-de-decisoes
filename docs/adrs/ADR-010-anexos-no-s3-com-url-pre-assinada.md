# ADR-010: Anexos no S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relação:** depends on [ADR-009](ADR-009-migracao-da-vps-para-aws.md)

## Contexto

Em 2021-08-09 Thiago Fonseca subiu a segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento relatou que "o anexo sumiu": o exame enviado pela recepção dava 404, e Marcos Teixeira reproduzia o erro "uma vez sim, uma vez não". Juliana Prado explicou: os anexos iam para `storage/app/anexos`, disco local do servidor, e o upload caía numa instância e o download na outra. Rafael Lima mandou tirar a segunda instância por enquanto (`contexto/slack/arquitetura.md`, 2021-08-10).

## Opções consideradas

1. **Manter anexos em disco local** com uma só instância. Inviabiliza escalar a aplicação.
2. **Object storage S3 com download por URL pré-assinada** (escolhida).

Não há registro de outras alternativas (por exemplo, disco compartilhado).

> **Needs Input:** se outras formas de compartilhar o disco entre instâncias foram consideradas.

## Decisão

Gravar os anexos no S3 e entregar o download por URL pré-assinada (`temporaryUrl`) com expiração curta, de modo que o arquivo nunca fique público (Rafael, 2021-08-10). Thiago cria o bucket com bloqueio de acesso público e criptografia e uma role da aplicação só com put/get; Juliana implementa upload e download; Thiago cria o disco `s3` com um serviço S3 local no compose de desenvolvimento e um comando para copiar os anexos existentes. Em 2021-08-18, cerca de 41 mil arquivos foram copiados; em 2021-08-19 os arquivos locais foram apagados após conferência de contagem.

## Consequências

### Positivas

- Upload e download funcionam em qualquer instância (testado alternando instância em 2021-08-18).
- No HEAD o caminho do arquivo inclui o tenant (`tenants/{tenant_id}/agendamentos/{id}/...`) e a URL temporária expira em 10 minutos (`app/Anexos/ArmazenamentoAnexos.php`).

### Negativas

- Depende de um serviço externo e de uma ferramenta local de simulação no desenvolvimento. O Slack cita MinIO para o compose; no HEAD o `docker-compose.yml` usa a imagem `adobe/s3mock`, que cria o bucket `horalis-anexos`.

## Evidências

- Slack: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
- Commits: `72295a3` (disco s3 e serviço s3 local no compose), `1eec607` (anexos no s3 com url temporária), `220dd2e` (comando para migrar anexos locais para o s3).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`.
