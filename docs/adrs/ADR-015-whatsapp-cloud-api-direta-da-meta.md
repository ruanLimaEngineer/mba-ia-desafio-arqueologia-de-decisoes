# ADR-015: WhatsApp pela Cloud API da Meta, sem intermediário

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relação:** depends on [ADR-014](ADR-014-whatsapp-como-canal-principal-com-fallback-para-sms.md)

## Contexto

Ao anunciar o WhatsApp como canal principal, Rafael Lima foi questionado por Thiago Fonseca: por que a integração direta com a Cloud API da Meta e não por um BSP (provedor de soluções de WhatsApp), que ele julgava o caminho mais comum (`contexto/slack/geral.md`, 2023-09-12, 10:20).

## Opções consideradas

1. **Contratar um BSP.** Juliana Prado: foram olhados dois BSPs; ambos cobram por mensagem em cima do que a Meta já cobra, e seria mais um intermediário guardando dado de paciente.
2. **Integrar direto à Cloud API da Meta** (escolhida). Rafael: a integração direta ficou simples, com template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

> **Needs Input:** quais foram os dois BSPs comparados e os valores. A conversa não os nomeia.

## Decisão

Enviar os lembretes por WhatsApp chamando diretamente a Cloud API da Meta, sem BSP. A implementação é o canal `WhatsAppCloud`, com versão da API, token, identificador do número e nome do template configurados em `config/lembretes.php`. Entrou no commit `174d1ba` (2023-09-05).

## Consequências

### Positivas

- Sem custo de intermediário por mensagem nem terceiro adicional com dados de pacientes (motivos de Juliana).
- Integração enxuta: uma chamada HTTP por lembrete.

### Negativas

- A empresa passa a depender diretamente da versão da API da Meta (`versao_api` na configuração) e do processo de aprovação de templates no gerenciador da Meta.

## Evidências

- Slack: `contexto/slack/geral.md` (2023-09-12, 10:20 a 10:27).
- Commit: `174d1ba` (canal de whatsapp pela cloud api).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `config/lembretes.php`.
