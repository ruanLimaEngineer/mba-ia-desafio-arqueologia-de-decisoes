# Arqueologia de Decisões da Horalis

Reconstrução, a partir do código, do histórico do git e de rastros incompletos, das decisões arquiteturais da Horalis (2019 a 2025) e do retrato da arquitetura de hoje. O enunciado original está no repositório base: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes.

Regra de trabalho: nada entra num documento sem fonte. Todo hash citado existe neste fork e todo caminho existe no HEAD ou em algum commit da `main`; o que as fontes não respondem está marcado como **Needs Input**; quando as fontes divergem, a ADR diz qual adotou e por quê.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/adrs/README.md`](docs/adrs/README.md): linha do tempo das 15 ADRs, diagrama de relações (Mermaid) e os candidatos avaliados que não viraram ADR.
2. As ADRs em [`docs/adrs/`](docs/adrs/), de `ADR-001` a `ADR-015`, em ordem cronológica.
3. [`docs/HLD.md`](docs/HLD.md): a Horalis como ela está no HEAD, com links para as ADRs vigentes.
4. [`docs/c4/`](docs/c4/): `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers) e `horalis-c3.puml` (componentes do container da aplicação), os três do sistema de hoje.

Alterações deste trabalho ficam só em `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`.

## Ferramentas de IA e o papel de cada uma

- **Claude Code** (modelo Claude Sonnet 5.5): agente que leu o repositório, o `git log` e os rastros, rodou os comandos de verificação e escreveu os arquivos. Não usei os plugins do professor (marketplace de ADRs e C4): o gerador de ADRs gera fora do formato pedido neste desafio (status traduzidos, data em outro formato, sem commits) e o de C4 parte de um FDD que este repositório não tem; preferi escrever diretamente no formato do enunciado.
- **Python 3** (scripts locais): gerou os arquivos das ADRs a partir de uma estrutura de metadados (status, datas e relações num único lugar, para o índice e o diagrama saírem consistentes) e validou os hashes e caminhos citados.
- **Git** (`git cat-file -e`, `git log main -- <caminho>`): prova de cada evidência.
- **PlantUML** pela imagem Docker `plantuml/plantuml`, só para `-checkonly`: a máquina não tinha Java instalado.

## Como organizei o trabalho

1. **Conferi o ambiente do repositório**: clone completo (sem `--depth`, 163 commits), `origin` no meu fork, base em `683762f`.
2. **Li `contexto/LEIA-ME.md`** antes de tudo: o material é incompleto, algumas decisões aparecem sem discussão e as pessoas falam de memória.
3. **Li o histórico inteiro** (`git log` de 2019-04-01 a 2025-11-18) e marquei os commits que mudam a forma do sistema em vez de só mantê-lo.
4. **Li os rastros na ordem cronológica**: `docs/ARQUITETURA.md` (2019), ata do kickoff (2019-04-02), Slack `#arquitetura` e `#geral`, postmortem (2022-04-14), e-mail da DPO (2022-05-03) e ata de multi-tenancy (2022-05-20).
5. **Li o código do HEAD** (compose, configs, middleware, models, comandos, job, canais) para saber o que ainda existe.
6. **Fiz o mapeamento**: para cada candidato, perguntei se é estrutural, evidente e estável (regra dos 3 Es). Os que passaram viraram ADR; os demais foram para a lista de descartados.
7. **Escrevi as ADRs** com os metadados e as evidências, e **validei** hashes e caminhos por script.
8. **Escrevi o índice**, gerando a tabela e o Mermaid a partir dos mesmos metadados das ADRs.
9. **Escrevi o HLD** a partir do HEAD e **os C4**, compilando os três com `-checkonly`.
10. **Escrevi este README** por último.

## Prompts usados

Os prompts abaixo são os que de fato conduziram o trabalho.

**1. Diretiva de execução (resumida do texto original):**

```text
Execute o desafio de arqueologia de decisões. Comece por contexto/LEIA-ME.md, leia o git log
completo, docs/ARQUITETURA.md, os postmortems e os rastros. Todo hash e caminho citado DEVE
existir (verifique com git cat-file -e e git log -- <caminho>); nada de inventar. Produza de 8 a 16
ADRs MADR em português, com status do curso, relações com link nos dois lados, Needs Input onde as
fontes calam e divergências registradas. Produza também o índice com Mermaid e pelo menos 4
descartados pela regra dos 3 Es, o HLD do HEAD, os C4 níveis 1 a 3 e o README do processo. Altere
somente docs/adrs/, docs/HLD.md, docs/c4/ e README.md.
```

**2. Pergunta de verificação aplicada a cada afirmação sobre o "porquê":**

```text
Para esta frase da ADR: de qual arquivo, linha ou mensagem ela saiu? Se a resposta for "faz sentido"
ou "é o que costuma acontecer", troque por Needs Input. Se duas fontes dizem coisas diferentes,
escreva as duas, diga qual foi adotada e por quê. Se citei um commit, rode git cat-file -e; se citei
um arquivo, rode git log main --oneline -- <arquivo>.
```

Aplicada, ela produziu os Needs Input das ADRs 002, 005, 006, 007, 009, 010, 011, 014 e 015, e a divergência registrada na ADR-013.

## Erros que peguei durante o trabalho

1. **Suposição errada sobre onde ficam as notas clínicas.** A ata e o e-mail da DPO falam de "cpf e notas_clinicas com cast `encrypted`", e eu tinha assumido que os dois campos viviam em `Paciente`. Ao ler `app/Models/Paciente.php` só encontrei o cast de `cpf`; o `grep` por `notas_clinicas` apontou `app/Models/Agendamento.php` (e a migration `2019_04_18_171000_create_agendamentos_table.php`). A ADR-012 e o HLD ficaram com os dois models corretos.
2. **Afirmação sem prova sobre proxies confiáveis.** A primeira versão do HLD dizia que "a aplicação confia no proxy via `TrustProxies`". Ao abrir `app/Http/Middleware/TrustProxies.php`, vi que `$proxies` está sem valor e que só os cabeçalhos estão listados. Corrigi o texto da seção de escalabilidade e acrescentei o ponto à seção de riscos.
3. **Código de saída mascarado na validação dos diagramas.** Na primeira execução do `-checkonly` eu encadeei o comando com `tail`, e o `exit=0` impresso era do `tail`, não do PlantUML. Refiz a execução sem o `tail` e só então considerei que os três compilam (saída 0, sem erros).
4. **Candidatas a ADR que não aguentaram os 3 Es.** A primeira lista tinha também a remoção do canal de e-mail (`5b4aca3`) e o evento `AgendamentoStatusAlterado` (`8aad4ed`). Sem discussão nos rastros e com efeito restrito a um componente, não eram estruturais nem evidentes como decisão; foram para a lista de descartados do índice, com a evidência.

## Pontos que merecem confirmação humana

- **Motivo da migração para a AWS** (ADR-009) e **do uso de PostgreSQL** (ADR-002): não aparecem em nenhuma fonte.
- **Infraestrutura de produção atual**: o repositório só traz o ambiente de desenvolvimento; o HLD descreve a produção a partir de rastros de 2021 a 2024.
- **Papéis de usuário** (`admin`, `recepcao`, `profissional`) existem no cadastro, mas não foram encontradas regras de autorização por papel (HLD, riscos).
