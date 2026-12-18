# Arqueologia de Decisões Arquiteturais — Horalis

Reconstrução das decisões arquiteturais históricas (2019–2025) e documentação da arquitetura atual (`HEAD`) da plataforma **Horalis**, produzidas para o desafio do módulo **Design Docs com IA** (MBA IA — Full Cycle).

> Enunciado original do desafio: disponível no repositório base [`devfullcycle/mba-ia-desafio-arqueologia-de-decisoes`](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) (preservado integralmente no histórico deste fork no commit `683762ff17c93179b597bb06c703a80d82d82d06`).

---

## 1. Como Navegar pela Entrega (Ordem Sugerida de Leitura)

Toda a documentação produzida concentra-se exclusivamente nos artefatos abaixo, mantendo intactos o código-fonte, os testes, as configurações e os rastros originais:

```text
.
├── README.md                          # Este documento: metodologia, condução da IA, prompts e verificações
└── docs/
    ├── adrs/
    │   ├── README.md                  # Porta de entrada das ADRs: linha do tempo, grafo Mermaid e descartes (3 Es)
    │   └── ADR-001-... a ADR-015-...  # 15 decisões arquiteturais em formato MADR (2019 a 2023/2025)
    ├── HLD.md                         # High Level Design do sistema como está hoje (HEAD), linkando ADRs vigentes
    └── c4/
        ├── horalis-c1.puml            # C4 Nível 1 — Contexto do Sistema atual
        ├── horalis-c2.puml            # C4 Nível 2 — Containers atuais com protocolos/tecnologias explícitos
        └── horalis-c3.puml            # C4 Nível 3 — Componentes internos do container da aplicação Laravel
```

**Ordem recomendada de leitura para novos engenheiros ou agentes de IA:**

1. **[`docs/HLD.md`](./docs/HLD.md):** Comece pelo retrato consolidado do sistema **hoje (`HEAD`)** — objetivos técnicos, containers, componentes internos, fluxos HTTP e assíncronos, modelo de dados unificado, interfaces públicas, escalabilidade, segurança, observabilidade e riscos identificados no código.
2. **[`docs/c4/`](./docs/c4/):** Consulte os diagramas PlantUML (`horalis-c1.puml`, `horalis-c2.puml` e `horalis-c3.puml`) em paralelo ao HLD para visualizar fronteiras externas, unidades de execução/armazenamento e componentes internos do monólito Laravel 10.
3. **[`docs/adrs/README.md`](./docs/adrs/README.md):** Explore a linha do tempo cronológica de 2019 a 2023/2025, o grafo Mermaid de evolução/substituição/emenda/dependência e a lista de candidatos descartados pela **regra dos 3 Es**.
4. **[`docs/adrs/ADR-001-*.md` a `ADR-015-*.md`](./docs/adrs/):** Leia individualmente cada decisão para compreender o contexto histórico, as alternativas avaliadas, as lacunas marcadas como `Needs Input` e as divergências entre fontes.

---

## 2. Ferramentas de IA Utilizadas e Papel de Cada Uma

| Ferramenta / Recurso | Papel no Trabalho |
|----------------------|-------------------|
| **Google Antigravity (Agente com modelo Gemini)** | Ambiente agêntico principal utilizado para exploração forense do repositório, cruzamento entre `git log`/diffs e rastros textuais, estruturação das ADRs, elaboração do `HLD.md`, geração dos diagramas C4 em PlantUML e execução de scripts de auditoria automatizada no terminal. |
| **Prompts base de [`devfullcycle/claude-mkt-place`](https://github.com/devfullcycle/claude-mkt-place) (`adrs-management` e `diagrams-generator`)** | Utilizados como referência metodológica do curso para triagem arquitetural (*Step 0*, *Red Flags* e *Regra dos 3 Es* de `adr-analyzer`), vinculação bidirecional (`adr-linker`) e padronização visual C4-PlantUML (`c4-diagram-generator`), adaptados para atender estritamente às restrições deste desafio. |
| **Git CLI + PowerShell + PlantUML (`plantuml.jar`)** | Ferramental determinístico de verificação ("fonte da verdade") usado para auditar todas as afirmações geradas com IA: `git cat-file -e`, `git log main --oneline -- <caminho>`, `git show` e `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`. |

---

## 3. Organização da Investigação e Fluxo de Trabalho

Para evitar que a IA projetasse o passado sobre o presente (ou preenchesse silêncios documentais com palpites verossímeis), o trabalho foi dividido em seis etapas sequenciais:

1. **Leitura integral dos rastros humanos antes do código:** Começamos por `contexto/LEIA-ME.md` (que alerta sobre decisões registradas só após tomadas, esquecimentos do tipo *"sempre foi assim"* e falas imprecisas de memória), seguido de `docs/ARQUITETURA.md` (2019), `docs/postmortems/2022-04-12-deploy-travado.md`, das duas atas (`2019-04-02` e `2022-05-20`), do parecer da DPO (`2022-05-03`) e da íntegra dos canais `#arquitetura` e `#geral`.
2. **Extração cronológica completa do Git (163 commits):** Exportamos `git log --reverse --name-status` de abril de 2019 a novembro de 2025 e inspecionamos com `git show` os diffs dos commits estruturais, de migração, de remoção de código legado e de `Revert`.
3. **Inspeção completa do código no `HEAD`:** Lemos todos os arquivos vigentes em `app/`, `config/`, `routes/`, `database/migrations/`, `docker/` e `docker-compose.yml` para separar rigorosamente o que continua em execução hoje daquilo que já foi removido.
4. **Triagem arquitetural e filtro pela regra dos 3 Es:** Cruzamos as linhas narrativas do Git e dos rastros, separando **15 decisões arquiteturais atômicas** (com janelas de datas comprovadas, status do curso, relações bidirecionais, `Needs Input` e divergências) de **9 candidatos não arquiteturais** (PoC temporária revertida com Meilisearch/Scout, formatação com Pint, tuning de timeouts, refatoração local de classe, eventos síncronos internos, upgrades rotineiros de versão, bugfix de timezone, features de domínio e ajustes de Compose local).
5. **Produção encadeada dos artefatos (`ADRs` → `Índice` → `HLD` → `C4`):** Primeiro consolidamos as ADRs e seu grafo de relações; em seguida redigimos o `docs/HLD.md` refletindo exclusivamente o `HEAD` e apontando para as ADRs vigentes; por fim, usamos o próprio `HLD.md` validado no código (no lugar de um FDD inexistente) como insumo para construir `horalis-c1.puml`, `horalis-c2.puml` e `horalis-c3.puml`.
6. **Auditoria automatizada contra o fluxo do avaliador:** Executamos verificações programáticas para validar todos os hashes citados, todos os caminhos de arquivos citados, a bijeção entre metadados de relação e arestas do Mermaid, a compilação sintática dos três `.puml` com `plantuml.jar -checkonly` e o `git diff` restrito aos caminhos permitidos.

---

## 4. Prompts Escritos e Adaptados

Os plugins originais do curso (`adr-generator` e `c4-diagram-generator`) precisaram ser adaptados porque, em português, o gerador de ADRs traduz status e `Needs Input`, muda a data para `DD-MM-AAAA` e omite hashes de commit, enquanto o gerador de C4 pressupõe um FDD e inclui o nível C4. Abaixo estão dois dos prompts estruturados utilizados na condução:

### Prompt 1 — Reconstrução de ADRs com bloqueio anti-inferência (`Needs Input` e Divergências)

```markdown
Você atuará como arqueólogo de arquitetura reconstruindo ADRs da Horalis em formato MADR diretamente em `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` (ordem cronológica estrita, numeração contínua a partir de 001).

Fontes permitidas (e únicas):
1. Saída completa do `git log --reverse --name-status` e `git show <hash>` do repositório;
2. Código atual no `HEAD`;
3. Rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/2022-04-12-deploy-travado.md`.

Regras inegociáveis de formato e veracidade:
- Cada ADR deve tratar de UMA ÚNICA decisão arquitetural que passe na regra dos 3 Es (Estrutural, Evidente, Estável). Descarte formatação (Pint), tuning numérico de timeout/backoff, bugfixes, upgrades rotineiros de versão e features de negócio, listando-os separadamente para `docs/adrs/README.md`.
- Escreva o texto em português, MAS mantenha obrigatoriamente em inglês:
  - `Status`: `Proposed`, `Accepted`, `Rejected`, `Deprecated` ou `Superseded`;
  - Formato de `Date`: `AAAA-MM-DD` (coincidindo com commit ou rastro citado dentro da janela da decisão);
  - Metadados de relação (com link Markdown clicável e reciprocidade nos pares): `Supersedes`, `Superseded by`, `Amends`, `Amended by`, `Depends on`, `Relates to`;
  - Marcação literal `Needs Input` para qualquer motivo ou alternativa que NÃO esteja explícita nas fontes.
- PROIBIDO deduzir motivos plausíveis: se um commit introduz uma tecnologia (ex.: PostgreSQL, Sentry) ou um rastro menciona a mudança apenas depois de pronta (ex.: migração para AWS) sem explicar o porquê ou as opções descartadas, registre `Needs Input` dizendo exatamente o que falta saber.
- Se duas fontes divergirem sobre o motivo de uma decisão, documente ambas na ADR, declare qual fonte foi adotada e justifique com base na contemporaneidade e autoridade do registro.
- Toda ADR deve citar pelo menos um hash real de commit (validável por `git cat-file -e`) e pelo menos um arquivo real do repositório (validável por `git log main --oneline -- <caminho>`).
```

### Prompt 2 — Geração de Diagramas C4 (C1, C2 e C3) a partir do HLD e do `HEAD` (substituindo o FDD)

```markdown
Gere os diagramas C4 em PlantUML exclusivamente para os níveis C1 (`docs/c4/horalis-c1.puml`), C2 (`docs/c4/horalis-c2.puml`) e C3 (`docs/c4/horalis-c3.puml`) usando a biblioteca padrão (`!include <C4/C4_Context>`, `!include <C4/C4_Container>`, `!include <C4/C4_Component>`) e `!pragma charset UTF-8`. Não gere nível C4 nem arquivos auxiliares em `docs/c4/`.

Como este repositório não possui FDD, utilize `docs/HLD.md` cruzado diretamente com `docker-compose.yml`, `composer.json`, `routes/` e `app/` no `HEAD` como fonte única de verdade.

Restrições obrigatórias:
1. Retrate SOMENTE o sistema de hoje (`HEAD`): é proibido incluir componentes extintos (schemas por clínica, header `X-Clinica`, `Mailhog`, envio de lembretes por e-mail/SMTP, disco local de anexos, sessões em arquivo, `Meilisearch`/`Scout` ou `MinIO`).
2. No C1, represente as pessoas (`Equipe da Clínica` e `Paciente`) e todos os sistemas externos atuais (`Aplicativo Mobile do Paciente`, `Meta WhatsApp Cloud API`, `Twilio` e `Sentry`).
3. No C2, represente todos os 7 containers que compõem a plataforma hoje (`nginx`, `app`, `scheduler`, `worker`, `postgres`, `redis` e `s3`) e informe explicitamente o protocolo ou tecnologia no 4º parâmetro `$techn` de TODAS as chamadas `Rel(...)`.
4. Respeite estritamente a ordem posicional de parâmetros das macros C4-PlantUML (`System_Ext` não possui parâmetro `$techn`, enquanto `Container`, `ContainerDb` e `Component` exigem `$techn` antes de `$descr`) para compilar com código 0 em `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.
```

---

## 5. Erros Concretos da IA Identificados e Corrigidos na Auditoria

Durante a investigação e revisão cruzada contra as fontes primárias, quatro falhas típicas de inferência ou anacronismo foram interceptadas e corrigidas antes da versão final:

### Erro 1 — Falsa causalidade entre a escolha do PostgreSQL e os schemas da LGPD (`ADR-001`)

- **O que a inferência inicial sugeria:** Ao ver que o sistema usa PostgreSQL e que o isolamento inicial de 2019 usou um schema por clínica (`clinica_<slug>`) por recomendação jurídica de LGPD, a tendência imediata de síntese por IA foi justificar que *"o PostgreSQL foi escolhido em vez do MySQL devido ao seu suporte nativo a múltiplos schemas e `search_path` para isolamento LGPD"*.
- **Evidência que denunciou o erro:** O cruzamento cronológico fino mostrou que no primeiro commit do repositório (`c5c258bd3a316b8e48b29a39dea2534a5dbe3a39`, em `2019-04-01`) o PostgreSQL **já estava configurado** em `.env.example` e `docker-compose.yml`. Na ata do dia seguinte (`contexto/atas/2019-04-02-kickoff-tecnico.md`), o item 2 registra apenas *"Banco: Postgres (o Rafael já deixou configurado)"*, antes mesmo de a CEO apresentar a recomendação do advogado no item 3 da pauta.
- **Correção feita:** Removemos qualquer racional inventado sobre a escolha do SGBD na [`ADR-001`](./docs/adrs/ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md) e marcamos `Needs Input` tanto para os critérios de escolha do PostgreSQL quanto para os bancos alternativos eventualmente cogitados, tratando a viabilização dos schemas apenas como consequência positiva posterior. (O mesmo rigor foi aplicado ao Sentry na [`ADR-005`](./docs/adrs/ADR-005-monitoramento-de-excecoes-com-sentry.md), introduzido no commit `2bc64ae064287f55df5d36950b667cfa4c472758` sem nenhuma conversa correspondente no Slack.)

### Erro 2 — Tomar a narrativa de economia de RDS no Slack como motivo da unificação multi-tenant (`ADR-014`)

- **O que uma leitura não crítica do Slack acusava:** Em `contexto/slack/geral.md` (`[2023-10-17 15:00]`), a CEO afirma (*"a unificação do banco foi pra economizar no RDS"*) e o engenheiro de infraestrutura concorda que a conta caiu depois da mudança. Um resumo automático de mensagens tratava "redução de custos de RDS" como driver decisório da migração para schema único.
- **Evidência que denunciou o erro:** A ata primária `contexto/atas/2022-05-20-reuniao-tenancy.md` (linha 62), redigida no dia da decisão para responder ao postmortem `docs/postmortems/2022-04-12-deploy-travado.md` (5h30 de indisponibilidade parcial em 380 schemas), afirma textualmente o contrário: *"provavelmente dá para usar uma instância de RDS menor depois da migração. **Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."*
- **Correção feita:** Registramos formalmente a seção **Divergência entre Fontes sobre o Motivo da Decisão** na [`ADR-014`](./docs/adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md), adotando o postmortem e a ata de maio de 2022 como fontes primárias contemporâneas e classificando a queda de custo no RDS exclusivamente como consequência positiva secundária.

### Erro 3 — Vazamento de componentes obsoletos dos rastros (`MinIO`, header `X-Clinica` e `Mailhog`) para o retrato atual

- **O que os rastros textuais induziam a documentar como vigente:** Os logs do canal `#arquitetura` mencionam explicitamente o uso de `minio` para S3 local (`2021-08-10`) e o envio obrigatório do cabeçalho `X-Clinica` na API (`2021-02-18`), além de `docs/ARQUITETURA.md` descrever `mailhog` e envio de lembretes por SMTP. Um rascunho guiado apenas pelos textos de contexto mantinha `MinIO` no C2 e `X-Clinica` no fluxo de autenticação da `/api/v1`.
- **Evidência que denunciou o erro:** A auditoria direta dos commits mais recentes e do `HEAD` provou que:
  1. o commit `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (`2022-07-12`) deletou `IdentificarTenantPorCabecalho.php`, passando `routes/api.php` a usar `['auth:sanctum', 'tenant']` (resolvendo a clínica diretamente pelo `Paciente` dono do token);
  2. os commits `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (`2023-12-05`) e `9ca4b390d4fa54ec7d4b3d8eeb252802657e6fd9` (`2024-06-11`) removeram `EmailCanal.php` e o serviço `mailhog`;
  3. o commit `23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c` (`2025-07-08`, posterior à última mensagem de março de 2025 no `#arquitetura`) substituiu `minio/minio` por `adobe/s3mock:4.7.0` no `docker-compose.yml`.
- **Correção feita:** Expurgamos todos esses elementos extintos do [`docs/HLD.md`](./docs/HLD.md) e dos três diagramas em [`docs/c4/`](./docs/c4/), documentando exclusivamente o estado real do `HEAD`.

### Erro 4 — Classificação indevida de mudanças ruidosas do Git como ADRs

- **O que a triagem bruta por volume de diffs sugeria:** Commits amplos, provas de conceito revertidas ou tópicos discutidos no Slack, como a PoC temporária de duas semanas com `Laravel Scout` e `Meilisearch` (`a08461fc0cb50af41cc54b34c174871369376799`, revertida em `c99efbbac1a1724a64b197d73d141070b8cf849b`), a adoção do `Laravel Pint` em 120 arquivos (`97ab0bf1e98e3c4afc095bd5b347f9744e8947cf`), a recalibração de `$timeout`, `$tries` e `$backoff` no job de lembretes (`83763e2beb4958222488dd3b5d155b52557f7e02`) e a extração de `App\Agenda\Disponibilidade` (`e3b22522a2d372e212768e44a73b79c11eb419ce`), apareciam inicialmente como candidatos a ADR.
- **Evidência que denunciou o erro:** Ao aplicar os filtros de *Red Flags* e a **regra dos 3 Es** do curso, ficou claro que a PoC de `Meilisearch` foi apenas uma tentativa temporária integralmente revertida sem efeito no código atual, `Pint` é diretriz de estilo de código, `timeout/tries/backoff` é ajuste fino de configuração operacional dentro da arquitetura de filas já existente (`ADR-006`), e `Disponibilidade` é uma refatoração local de deduplicação (*Extract Class*) sem mudança arquitetural sistêmica.
- **Correção feita:** Nenhum desses casos virou ADR; todos foram documentados e justificados individualmente pela regra dos 3 Es na seção de candidatos descartados em [`docs/adrs/README.md`](./docs/adrs/README.md).
