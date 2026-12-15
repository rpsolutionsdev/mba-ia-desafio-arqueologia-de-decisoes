# ADR-015: Rejeição de motor de busca dedicado com Meilisearch e Laravel Scout

- **Status:** Rejected
- **Date:** 2023-06-06
- **Relates to:** [ADR-001: Adoção do PostgreSQL como banco de dados relacional](./ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md)

## Contexto e Problema

Em maio de 2023, clínicas de maior porte relataram dificuldade na busca textual de pacientes por nome no painel da recepção: erros de digitação ou ausência de acentuação impediam a localização do cadastro na consulta `ILIKE` existente.

A equipe propôs introduzir um motor de busca textual dedicado utilizando **Laravel Scout** integrado ao **Meilisearch** (executando em contêiner próprio ao lado do worker). O CTO autorizou um experimento controlado (PoC) de duas semanas em produção, implantado entre `2023-05-16` e `2023-05-18`, condicionando a adoção definitiva à avaliação prática de ganho funcional versus custo operacional.

## Fatores de Decisão

- Relação custo-benefício operacional de manter, monitorar, fazer backup e sincronizar um novo serviço stateful de infraestrutura.
- Confiabilidade e consistência entre os cadastros recém-gravados no PostgreSQL e o índice de busca.
- Escala real dos dados por tenant (a maior clínica possuía cerca de 30 mil pacientes em junho de 2023).

## Opções Consideradas

- **Adotar motor de busca dedicado com Laravel Scout + Meilisearch:** Serviço externo indexando nomes de pacientes por `tenant_id` para busca fuzzy e tolerante a acentos.
- **Manter a busca diretamente no PostgreSQL (`ILIKE`), sem motor externo:** Preservar a consulta relacional direta em `PacienteController`, podendo aprimorar filtros SQL no próprio banco caso necessário.

## Decisão

**Rejeitar** a adoção do **Meilisearch com Laravel Scout** (revertendo integralmente os três commits da PoC na branch `main` e desligando o contêiner em `2023-06-06`/`2023-06-07`), mantendo a busca de pacientes por nome diretamente sobre o **PostgreSQL** via operador `ILIKE` (ver [ADR-001](./ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md)).

### Prós e Contras das Opções

#### Motor de busca dedicado (Laravel Scout + Meilisearch)

- **Prós:** Tolerância nativa a erros de digitação (*typo tolerance*) e variações de acentuação na pesquisa por nome.
- **Contras:** Introduz estado duplicado sujeito a dessincronização — durante a PoC, em `2023-05-24`, um reinício noturno do contêiner Meilisearch fez perder atualizações de índice da conta Instituto Ortopédico Serra Azul, ocultando pacientes recém-cadastrados até reindexação manual; exige alertas, backups e operação contínua desproporcionais ao ganho observado.

#### Manter busca direta no PostgreSQL (`ILIKE`)

- **Prós:** Fonte única de verdade transacional sem atraso nem perda de indexação; zero infraestrutura adicional; desempenho suficiente para o porte real das clínicas (~30 mil pacientes no maior tenant).
- **Contras:** Não oferece tolerância automática a erros ortográficos ou diferenças de acentuação sem extensões/ajustes adicionais na query SQL.

## Consequências

### Positivas

- Evitou a incorporação permanente de mais um componente stateful na arquitetura de produção e eliminou falhas silenciosas de pacientes ausentes na listagem por deriva de índice.
- Documenta o resultado empírico da PoC para evitar que a mesma arquitetura seja reintroduzida sem mudança substancial de escala.

### Negativas

- A busca por nome em `PacienteController::index` permaneceu baseada em `where('nome', 'ilike', '%'.$q.'%')`, sensível a acentuação e grafia exata da substring, além de realizar varredura sequencial dentro da fatia de registros do tenant.

## Evidências e Referências

- **Commits:**
  - `a08461fc0cb50af41cc54b34c174871369376799` (`2023-05-16` — início da PoC com `laravel/scout` e `config/scout.php`)
  - `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (`2023-05-16` — adição do contêiner `meilisearch` no `docker-compose.yml`)
  - `8629f57bfac93805951caaa655e00a959f5058b8` (`2023-05-18` — uso de `Paciente::search` em `PacienteController`)
  - `a9de541185860b5e164fdb14b2c329185673d6e7` (`2023-06-06` — revert da busca no controller)
  - `307e5646c83b09b9c5473f5ad69b03268945080b` (`2023-06-06` — revert do serviço `meilisearch` no Compose)
  - `c99efbbac1a1724a64b197d73d141070b8cf849b` (`2023-06-06` — revert do `laravel/scout` e remoção de `config/scout.php`)
- **Arquivos no repositório:**
  - `app/Http/Controllers/PacienteController.php`
  - `app/Models/Paciente.php`
  - `config/scout.php`
  - `docker-compose.yml`
- **Rastros consultados:**
  - `contexto/slack/geral.md` (`2023-05-09` a `2023-06-07`)
