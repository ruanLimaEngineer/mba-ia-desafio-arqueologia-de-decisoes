# ADR-012: Criptografia de campos e hash HMAC do CPF

- **Status:** Accepted
- **Data:** 2022-05-04

## Contexto

Em 2022-05, enquanto o time avaliava unificar os dados das clínicas numa base só (ver [ADR-013](ADR-013-schema-unico-com-tenant-id-e-escopo-global.md)), a DPO externa Paula Mendes respondeu por e-mail em 2022-05-03: a unificação não é proibida pela LGPD, mas tira a proteção que hoje vem "de graça" pela separação física. Ela recomendou (1) criptografia em nível de campo para `cpf` e `notas_clinicas`; (2) a criptografia em repouso do banco gerenciado não basta, pois não protege contra acesso pela aplicação nem consulta mal escrita; (3) a busca por CPF precisa continuar, com um hash com chave guardado ao lado; (4) só unificar depois que a criptografia estiver em produção e os dados existentes convertidos (`contexto/emails/2022-05-03-dpo-criptografia.md`).

## Opções consideradas

- **Confiar apenas na criptografia em repouso do banco gerenciado.** Rejeitada pela DPO por não cobrir acesso via aplicação.
- **Criptografar `cpf` e `notas_clinicas` na aplicação, campo a campo, com `cpf_hash` para busca** (escolhida).
- **Criptografar depois da unificação.** Rejeitada pela DPO ("não recomendo fazer as duas coisas ao mesmo tempo nem criptografar depois").

## Decisão

Rafael Lima respondeu em 2022-05-04: "vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu". A ata de 2022-05-20 fixou a criptografia como condição para migrar. Implementação:

- cast `encrypted` em `cpf` (`Paciente`) e em `notas_clinicas` (`Agendamento`) — commit `1be1d22`;
- coluna `cpf_hash`, calculada por HMAC-SHA256 do CPF só com dígitos, com chave própria `CPF_HASH_KEY` — commit `98ff77d` e `app/Criptografia/HashCpf.php`;
- comando para converter os dados existentes — commit `1896d92`.

## Consequências

### Positivas

- Quem olhar a tabela diretamente vê texto cifrado; só a aplicação com a chave lê o dado.
- A busca por CPF continua funcionando pelo `cpf_hash`, e os testes cobrem criptografia e busca (`0b019de`).

### Negativas

- Os campos cifrados não são pesquisáveis diretamente; a busca depende do hash.
- A chave do hash precisa ficar fora do banco. No ambiente de desenvolvimento do repositório, `.env.example` traz uma chave fixa só para o seed.

Observação sobre as datas: a ata de 2022-05-20 diz que os casts e o `cpf_hash` estão em produção "desde 17/05", enquanto os commits dos casts e do hash são de 2022-05-10 e 2022-05-12 e o comando de conversão é de 2022-05-17. Não é divergência sobre o motivo; indica apenas que 17/05 é a data do comando de conversão dos dados existentes.

## Evidências

- E-mail: `contexto/emails/2022-05-03-dpo-criptografia.md` (mensagens de 2022-05-03 e 2022-05-04).
- Ata: `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
- Commits: `1be1d22`, `98ff77d`, `1896d92`, `0b019de`.
- Arquivos: `app/Criptografia/HashCpf.php`, `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Console/Commands/CriptografarDadosPacientes.php`.
