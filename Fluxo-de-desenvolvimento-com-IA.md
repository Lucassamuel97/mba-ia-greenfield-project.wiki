Esta página explica o passo a passo usado para construir a **Fase 03 (upload e processamento de vídeos)** do StreamTube com o Claude Code: o que cada comando faz, o que ele lê e escreve, por que a ordem importa e o que aconteceu de fato na fase. Serve de referência para repetir o fluxo nas próximas fases.

**Nesta página**

- [O fluxo em um diagrama](#o-fluxo-em-um-diagrama)
- [Por que usar este passo a passo](#por-que-usar-este-passo-a-passo)
- [O que cada comando faz](#o-que-cada-comando-faz)
- [Arquivos gerados e quem é dono de cada um](#arquivos-gerados-e-quem-é-dono-de-cada-um)
- [Peças de apoio](#peças-de-apoio)
- [Git Flow usado](#git-flow-usado)
- [Linha do tempo da Fase 03](#linha-do-tempo-da-fase-03)
- [Cuidados aprendidos na prática](#cuidados-aprendidos-na-prática)
- [Colinha para a próxima fase](#colinha-para-a-próxima-fase)
- [Glossário](#glossário)

## O fluxo em um diagrama

```mermaid
flowchart TD
    A["Base verde<br/>testes, tsc e lint passando"] --> R["/research<br/>levanta opções e recomenda"]
    R -->|"technical-decisions-*.md"| C["/plan-context<br/>consolida as fontes"]
    C -->|"context.md"| V{"/plan-validate<br/>clean ou dirty?"}
    V -->|"dirty"| S["/plan-resolve<br/>você decide cada pendência"]
    S -->|"decisões gravadas"| V
    V -->|"clean"| B["/plan-build<br/>escreve o plano com os SIs"]
    B -->|"phase-NN-slug.md"| T["/plan-test-specs<br/>cenários de teste E2E"]
    T -->|"specs/*.plan.md"| I["/implement<br/>um SI por vez"]
    I --> Q{"Testes do SI<br/>passam?"}
    Q -->|"não: corrige"| I
    Q -->|"sim: commit e próximo SI"| I
    Q -->|"todos os SIs concluídos"| F["Verificação final<br/>suíte completa, tsc e lint"]
    F --> P["Pull request<br/>feature → dev → main"]
```

Em uma frase: primeiro se decide **o que** construir e **com quais tecnologias**, depois se confere se as decisões fecham entre si, só então se escreve o plano, e o código vem por último, em passos pequenos que só avançam com teste passando.

## Por que usar este passo a passo

Pedir "implemente o upload de vídeos" direto para a IA funciona para coisas pequenas. Em uma fase inteira, o resultado costuma ser código que compila mas embute dezenas de decisões que ninguém tomou de propósito. O fluxo existe para evitar isso.

- **As decisões ficam com você, não com a IA.** O `/research` apresenta opções com prós e contras, e o `/plan-resolve` pergunta uma a uma. Na Fase 03 foram 18 decisões técnicas, todas registradas com a justificativa.
- **Cada etapa tem uma responsabilidade e um arquivo.** Quando algo sai errado, dá para saber em qual etapa o erro nasceu e corrigir só ali.
- **Problemas aparecem antes de existir código.** O `/plan-validate` achou ambiguidades que o enunciado deixava em aberto, como o que fazer com um upload abandonado. Resolver isso no papel custa uma resposta; resolver depois custa refatoração.
- **Há portões que não deixam pular etapa.** O `/plan-build` não roda se a validação não estiver `clean`, e o `/implement` não avança para o próximo passo com teste falhando.
- **O contexto da IA fica pequeno.** Sub-agentes leem os documentos grandes e devolvem só o resumo. O plano é construído a partir de um `context.md` enxuto, e não de todos os arquivos do projeto.
- **O trabalho é retomável.** O `progress.md` registra o que já foi feito. Na Fase 03 a máquina foi desligada duas vezes no meio do processo e bastou rodar o mesmo comando para continuar.
- **Tudo fica rastreável.** Cada passo do plano aponta para a decisão que o motivou, e cada etapa virou um commit próprio.

O custo é tempo: o planejamento da Fase 03 levou mais sessões do que a implementação. Para uma mudança pequena e bem entendida, como corrigir uma linha de configuração ou um trecho de documentação, o fluxo completo é exagero. Nesses casos foi usada uma branch `bugfix/*` ou `docs/*` com pull request, sem pipeline.

## O que cada comando faz

| # | Comando | Pergunta que responde | Escreve | Quem decide |
|---|---|---|---|---|
| 0 | `/research phase NN` | Quais são as opções? | `docs/decisions/technical-decisions-<slug>.md` | A IA recomenda |
| 1 | `/plan-context <slug>` | O que já sabemos? | `context.md` | Ninguém: só consolida |
| 2 | `/plan-validate <slug>` | Está coerente e completo? | `validation.md` (`clean` ou `dirty`) | Ninguém: só aponta |
| 3 | `/plan-resolve <slug>` | O que escolher em cada pendência? | Decisões, `context.md`, `validation.md`, `library-refs.md` | **Você** |
| 4 | `/plan-build <slug>` | Como construir? | `phase-NN-<slug>.md` (o plano) | Você revisa |
| 5 | `/plan-test-specs <slug>` | Quais cenários testar ponta a ponta? | `<subprojeto>/specs/*.plan.md` | Você revisa |
| 6 | `/implement <slug>` | Está funcionando? | Código, testes e `progress.md` | Você aprova cada passo |

As etapas 2 e 3 formam um ciclo: valida, resolve, valida de novo, até dar `clean`.

Esses comandos são skills do projeto, em `.claude/skills/`. Todos estão marcados para serem chamados só por você, digitando o comando no Claude Code. A IA não os dispara sozinha.

### 0. `/research`: levantar as opções

- **O que faz:** lê o escopo da fase em `docs/project-plan.md`, identifica cada ponto em que há mais de um caminho técnico e pesquisa as alternativas. Para cada ponto escreve uma TD (decisão técnica) com opções A, B, C, prós, contras e uma recomendação.
- **O que não faz:** não decide. Todas as TDs saem como pendentes.
- **Na Fase 03:** 18 TDs em `technical-decisions-phase-03-videos.md`, cobrindo storage, biblioteca S3, buckets, endpoints, forma de upload, limites, fila, worker, status do vídeo, FFmpeg, thumbnail, identificador público, streaming e estratégia de testes.
- **O que revisar:** se as opções são reais e se a recomendação se sustenta. A fila (TD-07) era a decisão realmente em aberto no enunciado, então foi a que mais precisou de justificativa.

### 1. `/plan-context`: juntar tudo em um arquivo

- **O que faz:** consolida em um `context.md` enxuto o escopo da fase, o índice e o detalhe das decisões, o que foi herdado das fases anteriores (decisões, convenções e funcionalidades adiadas) e os requisitos de teste do subprojeto.
- **Como faz:** dispara sub-agentes leitores em paralelo, um para cada fonte. Pergunta quais documentos de decisão avulsos devem entrar como herança.
- **Detalhe importante:** grava a data de modificação de cada fonte (`sources_mtime`). As etapas seguintes usam isso para saber se o contexto ficou desatualizado.
- **Na Fase 03:** 9 capacidades, 18 TDs, 21 decisões herdadas das Fases 01 e 02 e mais 6 de dois documentos avulsos (`openapi-docs-nestjs` e `next-frontend-config-base`).

### 2. `/plan-validate`: procurar furos

- **O que faz:** lê o `context.md` e procura inconsistências entre decisões, ambiguidades, decisões faltando, lacunas de dependência, conflitos com o que foi herdado e perguntas em aberto. Grava tudo em `validation.md` com o veredito `clean` ou `dirty`.
- **O que não faz:** não corrige nada. Ele só aponta.
- **Na Fase 03:**
  - 1ª rodada: `dirty` com 21 itens. Eram 18 perguntas em aberto (uma por TD ainda não decidida) e 3 ambiguidades reais. Esse primeiro `dirty` é esperado.
  - 2ª rodada: `dirty` com 2 itens novos, nascidos das próprias decisões: um conflito entre a TD-18 e o guia de testes, e os limites de upload sem valor confirmado.
  - 3ª rodada: `clean`.

### 3. `/plan-resolve`: decidir

- **O que faz:** pega cada item aberto do `validation.md` e pergunta o que fazer, com opções. Grava a resposta no documento de decisões, atualiza o `context.md` e marca o item como resolvido. Para cada biblioteca escolhida, busca a documentação atual no Context7 e guarda em `library-refs.md`.
- **Regra:** se faltar uma decisão inteira (um item `MD-N`), ele para e manda voltar ao `/research`.
- **Mudança depois de decidido:** entra como uma **revisão datada** dentro da própria TD, sem apagar o que estava antes.
- **Na Fase 03:** as 18 TDs seguiram a recomendação da pesquisa. As ambiguidades viraram regras concretas, por exemplo: limite de 10 GiB, partes de 64 MiB, apenas `video/mp4` e `video/webm`.

### 4. `/plan-build`: escrever o plano

- **O que faz:** transforma decisões em plano de execução, em duas partes com uma pausa no meio.
  - **Parte A, especificações técnicas:** modelo de dados, contratos da API, matriz de autorização, catálogo de erros e eventos/mensagens.
  - **Parte B, passos de implementação:** os SIs (cada um com ações técnicas, testes e critérios de aceite), o mapa de dependências entre eles e os entregáveis.
- **Portões:** aborta se a validação não estiver `clean` ou se alguma fonte mudou depois do `context.md`.
- **Na Fase 03:** 8 rotas em `/videos`, a tabela `videos`, o job `process-video` e 16 SIs, do `SI-03.1` (infraestrutura no Docker Compose) ao `SI-03.16` (contrato OpenAPI e documentação).
- **Atenção:** se o plano já existe, o comando roda em modo incremental e acrescenta SIs de emenda como pendentes. Veja [Cuidados aprendidos na prática](#cuidados-aprendidos-na-prática).

### 5. `/plan-test-specs`: cenários de teste ponta a ponta

- **O que faz:** para os SIs que expõem rotas ou telas, escreve os cenários de teste E2E em linguagem natural, em arquivos `specs/*.plan.md`. O `/implement` usa esses arquivos para escrever os testes.
- **Quando é obrigatório:** quando o plano deixa SIs marcados como pendentes de specs. Nesse caso o `/implement` se recusa a começar.
- **Na Fase 03:** 6 specs em `nestjs-project/specs/videos-*.plan.md`, com 35 cenários.

### 6. `/implement`: código e testes, um SI por vez

- **O que faz, para cada SI:** planeja o passo, implementa, escreve os testes, roda os testes daquele SI e, se falhar, tenta corrigir até 3 vezes. Depois atualiza o `progress.md` e **para**, esperando sua aprovação para o próximo.
- **Ao final:** roda a suíte completa, o `tsc --noEmit` e o lint.
- **Retomada:** se a sessão cair, rodar o mesmo comando continua do primeiro SI pendente.
- **Modo contínuo:** dá para pedir, no início, que ele siga todos os SIs sem parar, interrompendo só em falha ou quando precisar de uma escolha sua.
- **Na Fase 03:** 16 SIs concluídos, um commit por SI. A suíte foi de 144 para 394 testes unitários e de integração, e de 52 para 87 testes E2E.

## Arquivos gerados e quem é dono de cada um

Cada arquivo pertence a uma etapa. Outras etapas podem ler ou ajustar, mas nunca recriar.

| Arquivo | Criado por | Para que serve |
|---|---|---|
| `docs/decisions/technical-decisions-phase-03-videos.md` | `/research` (alterado pelo `/plan-resolve`) | As 18 decisões, com opções, escolha e revisões |
| `docs/phases/phase-03-videos/context.md` | `/plan-context` | Tudo o que o plano precisa saber, em um lugar só |
| `docs/phases/phase-03-videos/validation.md` | `/plan-validate` | Lista de problemas e o veredito `clean`/`dirty` |
| `docs/phases/phase-03-videos/library-refs.md` | `/plan-resolve` | Documentação atual das bibliotecas escolhidas |
| `docs/phases/phase-03-videos/phase-03-videos.md` | `/plan-build` | O plano: especificações, SIs, dependências, entregáveis |
| `nestjs-project/specs/videos-*.plan.md` | `/plan-test-specs` | Cenários dos testes E2E |
| `docs/phases/phase-03-videos/progress.md` | `/implement` | Andamento por SI, escolhas além do plano e o que não foi verificado |

O `progress.md` é o melhor lugar para entender **por que** o código ficou como ficou: cada SI registra o que foi decidido na hora e o que ficou sem verificação.

## Peças de apoio

### Sub-agentes (`.claude/agents/`)

São leitores especializados que o `/plan-context` dispara. Cada um lê uma fonte grande e devolve só um resumo estruturado, para a conversa principal não carregar os documentos inteiros.

| Sub-agente | O que lê | O que devolve |
|---|---|---|
| `plan-reader` | `docs/project-plan.md` | O escopo da fase alvo e um resumo das fases vizinhas |
| `decisions-reader` | Documentos de decisão da fase | Índice das TDs com status e escolha |
| `decisions-detail-reader` | Os mesmos documentos | A recomendação e as bibliotecas de cada TD decidida |
| `decisions-correlator` | O cabeçalho de todos os documentos de decisão | Lista dos documentos avulsos possivelmente relacionados |
| `phases-reader` | Fases anteriores | Convenções, decisões herdadas e funcionalidades adiadas |
| `inventory-digest-reader` | Inventário de telas | Resumo de telas e componentes (não usado na Fase 03, que não tem tela) |

### Regras (`.claude/rules/`)

Arquivos curtos de convenção que o Claude Code carrega quando edita um arquivo do tipo correspondente. Exemplos: controllers, DTOs, entidades, services, testes, migrations e queries do TypeORM, JWT e TypeScript estrito. É por isso que o código novo saiu no mesmo padrão das Fases 01 e 02 sem precisar repetir instruções.

### Skills de referência

Diferentes dos comandos do pipeline, estas a IA consulta sozinha quando o assunto aparece.

| Skill | Conteúdo |
|---|---|
| `testing-guide-nestjs-project` | O que testar em cada tipo de artefato e em qual camada (unitário, integração, E2E) |
| `nestjs-best-practices` | Padrões de arquitetura do NestJS |
| `typeorm` | Entidades, migrations, queries e transações |
| `testing-guide-next-frontend`, `next-best-practices`, `vercel-react-best-practices`, `playwright-cli` | Equivalentes para o frontend |

### Servidores MCP (`.mcp.json`)

| Servidor | Para que serve |
|---|---|
| `context7` | Busca a documentação atual das bibliotecas, para a IA não depender do que lembra de versões antigas |
| `postgres` | Permite consultar o banco de desenvolvimento |

### `CLAUDE.md`

Há dois: o da raiz (visão do projeto, Git Flow, definição de pronto, regra de rede do Docker) e o de `nestjs-project/` (comandos, convenções de teste e, desde a Fase 03, a seção de vídeos). São lidos em toda sessão, então precisam refletir o código. Atualizá-los faz parte da entrega de cada fase.

### Comandos que existem mas não foram usados na Fase 03

| Comando | Para que serve |
|---|---|
| `/decide` | Porta de entrada para uma necessidade em texto livre: verifica se já existe decisão e encaminha para revisão, substituição ou decisão nova |
| `/screen-inventory` | Levanta as telas e componentes de uma fase a partir do Figma. Entra antes do `/plan-context` em fases com tela |
| `/plan-rule-author` | Cria regras customizadas para as etapas do pipeline |
| `/generate-test-guide` | Gera o guia de testes de um subprojeto |
| `/plan-phase`, `/implement-phase` | Planejam e implementam uma fase em um comando só. A Fase 03 usou o pipeline por etapas |

## Git Flow usado

- **Branches:** `main` (estável) e `dev` (integração). Todo trabalho parte da `dev` em `feature/*`, `bugfix/*` ou `docs/*` e volta por pull request. Nada é commitado direto na `main`.
- **Um commit por etapa do pipeline e um por SI** na branch da fase. O histórico mostra a ordem real em que as coisas aconteceram.
- **Primeiro a base, depois a fase.** Antes de começar, os problemas herdados (lint e isolamento de testes) foram corrigidos em uma `bugfix/*` separada, para a fase começar com tudo passando.

| PR | Branch | O que entregou |
|---|---|---|
| #1 | `bugfix/baseline-lint-tests` → `dev` | Lint e isolamento dos testes herdados das Fases 01 e 02 |
| #2 | `bugfix/migrations-enum-drop` → `dev` | Teste de migrations apaga só os enums que ele gerencia |
| #3 | `docs/testing-guide-real-storage` → `dev` | Guia de testes passa a exigir storage em servidor S3 real |
| #4 | `feature/phase-03-videos` → `dev` | A Fase 03 inteira: planejamento e os 16 SIs |
| #5 | `dev` → `main` | Fase 03 na `main` |
| #6 | `bugfix/env-example-mail-from` → `dev` | `.env.example` que impedia o Compose de subir em instalação nova |
| #7 | `docs/claude-md-videos` → `dev` | Seção de vídeos nos dois `CLAUDE.md` |
| #8 | `docs/phase-03-context-refresh` → `dev` | Contexto e validação atualizados após as revisões da TD-05 |
| #9 | `dev` → `main` | Fechamento da Fase 03 na `main` |

## Linha do tempo da Fase 03

| Data dos commits (2026) | O que aconteceu |
|---|---|
| 27/11 | Enunciado adicionado, MCP `context7` configurado e base corrigida (PR #1) |
| 30/11 | Correção do teste de migrations (PR #2) |
| 01/12 | `/research`, `/plan-context`, primeira `/plan-validate` (`dirty`, 21 itens) e `/plan-resolve` com as 18 decisões |
| 09/12 | Segunda validação (`dirty`, 2 itens), novo `/plan-resolve`, validação `clean`, `/plan-build` (16 SIs), `/plan-test-specs` (6 specs), guia de testes (PR #3) e SI-03.1 a SI-03.4 |
| 10/12 | SI-03.5: entidade `Video` e migration |
| 11/12 | SI-03.6 a SI-03.16, verificação final, correção de um erro 500 encontrado na revisão e Fase 03 na `dev` e na `main` (PR #4 e #5) |
| 12/12 | Correções de fechamento (PR #6 a #9) e teste de instalação do zero |

### Duas decisões que mudaram no caminho

O plano não é imutável. O que importa é registrar a mudança no lugar certo.

- **Limpeza de uploads abandonados (TD-05, revisão de 09/12).** O plano previa uma regra de ciclo de vida no bucket. Durante o SI-03.3 descobriu-se que o MinIO recusa essa regra. A implementação parou, a escolha foi feita (usar a limpeza nativa do MinIO, 7 dias) e ficou registrada como revisão da decisão.
- **Upload descartado pelo storage (TD-05, revisão de 12/12).** A revalidação apontou que nenhuma decisão dizia o que as rotas respondem para um rascunho cujo upload o storage já apagou. O comportamento já implementado e testado foi registrado como revisão, sem mudar código.

### Como o resultado foi conferido

Os comandos rodaram em uma sessão do Claude Code no terminal. Uma segunda sessão, separada, revisou cada resultado: leu o código de cada SI, rodou de novo a suíte completa, o `tsc` e o lint, e fez um envio real de vídeo de ponta a ponta com o worker do Docker Compose. Essa revisão independente encontrou coisas que a sessão de implementação tinha deixado passar, como uma rota que respondia 500 em vez de 409 e uma informação errada no `progress.md`.

Antes da entrega, o repositório foi clonado em uma pasta nova e o README foi seguido do zero. Foi assim que apareceu o `.env.example` quebrado.

## Cuidados aprendidos na prática

- **Comece com a base verde.** Rode testes, `tsc` e lint antes do `/research`. Se já houver falha, corrija em uma branch separada. Senão você não sabe se uma falha futura é sua ou herdada.
- **O primeiro `dirty` é normal.** Enquanto as TDs estão pendentes, cada uma conta como um item aberto.
- **Não edite as fontes no meio do planejamento.** Mexer no documento de decisões, no `project-plan.md` ou no guia de testes depois do `/plan-context` deixa o contexto desatualizado, e o `/plan-validate` e o `/plan-build` abortam até o `/plan-context` rodar de novo. O `/implement` não faz essa checagem.
- **Não rode o `/plan-build` em uma fase já implementada sem querer reabri-la.** Ele entra em modo incremental e cria SIs de emenda pendentes, o que exige `/plan-test-specs` e `/implement` de novo. Para registrar um comportamento que já existe, basta uma revisão na TD e um ajuste pontual no plano.
- **Mudou uma decisão durante a implementação? Pare e registre.** A mudança entra como revisão datada na TD, e o plano é ajustado para citá-la.
- **Teste contra serviços reais.** Storage e fila foram testados contra o MinIO e o Redis do Compose, com buckets e prefixo de fila só de teste. Uma URL assinada só está provada quando a requisição é feita de verdade.
- **Rode todo comando `npm` dentro do container.** No host, as variáveis de ambiente e a versão do Node são outras.
- **Leia o que a IA diz que não verificou.** Os relatórios de cada SI listam escolhas além do plano e pontos não testados. É ali que estão os riscos.
- **Teste a instalação do zero antes de entregar.** O que funciona na sua máquina pode depender de um `.env` que só você tem.

## Colinha para a próxima fase

```text
# 0. Base verde, a partir da dev atualizada
git switch dev && git pull
git switch -c feature/phase-04-<slug>
docker compose exec nestjs-api npm test
docker compose exec nestjs-api npm run test:e2e
docker compose exec nestjs-api npx tsc --noEmit
docker compose exec nestjs-api npm run lint

# 1. Planejamento (no Claude Code)
/research phase 04
/plan-context <slug>
/plan-validate <slug>        # dirty na primeira vez
/plan-resolve <slug>         # você decide
/plan-validate <slug>        # repetir com o resolve até dar clean
/plan-build <slug>
/plan-test-specs <slug>      # se o plano tiver rotas ou telas

# 2. Implementação
/implement <slug>            # aprovar cada SI

# 3. Fechamento
# - atualizar os CLAUDE.md e o README com o que a fase entregou
# - PR feature → dev, depois dev → main
```

O `<slug>` é o nome que o `/research` dá ao documento de decisões, por exemplo `phase-03-videos`. Faça um commit ao fim de cada etapa e de cada SI. Se a fase tiver telas, rode o `/screen-inventory` antes do `/plan-context`.

## Glossário

| Termo | Significado |
|---|---|
| **TD** | *Technical Decision*. Um ponto de decisão com opções, recomendação e escolha. Ex.: `TD-07` (fila) |
| **SI** | *Step Implementation*. Um passo do plano, pequeno o bastante para implementar e testar de uma vez. Ex.: `SI-03.5` |
| **OQ** | *Open Question*. Uma TD ainda sem decisão |
| **AMB** | Ambiguidade: algo que o escopo não define e que muda a implementação |
| **IC** | Inconsistência entre decisões ou entre uma decisão e outra fonte |
| **MD** | *Missing Decision*. Falta uma decisão inteira; exige voltar ao `/research` |
| **`clean` / `dirty`** | Veredito da validação. Só `clean` libera o `/plan-build` |
| **`sources_mtime`** | Datas de modificação das fontes, gravadas nos artefatos para detectar contexto desatualizado |
| **Revisão** | Ajuste datado dentro de uma TD já decidida, sem trocar a opção escolhida |
| **Slug** | Nome curto que identifica a fase ou tarefa nos arquivos, como `phase-03-videos` |
| **Definition of Done** | Suíte completa passando, `tsc --noEmit` com saída 0 e lint sem erros |
