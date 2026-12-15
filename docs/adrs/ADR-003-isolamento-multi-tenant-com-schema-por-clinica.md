# ADR-003: Isolamento multi-tenant com um schema PostgreSQL por clínica

- **Status:** Superseded
- **Date:** 2019-04-02
- **Superseded by:** [ADR-014: Multi-tenancy em schema único com tenant_id e escopo global na aplicação](./ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)
- **Depends on:** [ADR-001: Adoção do PostgreSQL como banco de dados relacional](./ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md)
- **Relates to:** [ADR-013: Criptografia em nível de campo e índice cego HMAC para CPF](./ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)

## Contexto e Problema

O Horalis é uma plataforma SaaS multi-tenant voltada para clínicas de saúde. No kickoff técnico de `2019-04-02`, a CEO (Helena Duarte) trouxe a orientação jurídica do advogado da empresa (Dr. Otávio): como o sistema armazenaria dados de saúde de pacientes — classificados como dados pessoais sensíveis pela LGPD —, o isolamento entre clínicas deveria ser o mais forte viável, evitando que uma falha de programação em uma consulta SQL expusesse pacientes de uma clínica para outra.

Era necessário definir o modelo de particionamento e isolamento multi-tenant dos dados no PostgreSQL (ver [ADR-001](./ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md)) para o lançamento do MVP.

## Fatores de Decisão

- Mitigação de risco jurídico e de privacidade (LGPD) no armazenamento de dados sensíveis de saúde.
- Prevenção estrutural contra vazamento de dados entre clínicas decorrente de filtros `WHERE` esquecidos em consultas da aplicação.
- Viabilidade operacional dentro de uma única instância PostgreSQL compartilhada para o MVP.

## Opções Consideradas

- **Um schema PostgreSQL por clínica (`clinica_<slug>`) no mesmo banco:** Schema `public` restrito às tabelas globais (`tenants` e `users`), enquanto cada clínica recebe um schema dedicado com suas próprias tabelas operacionais e seleção dinâmica via `search_path`.
- **Schema único compartilhado com coluna discriminadora (`clinica_id`):** Todas as clínicas compartilhando as mesmas tabelas e filtrando registros por coluna na aplicação.

## Decisão

Adotar o modelo de **um schema PostgreSQL por clínica (`clinica_<slug>`)**, mantendo no `public` apenas `tenants` e `users`. A cada requisição autenticada, o middleware `DefinirSchemaTenant` ajustava o `search_path` da conexão para `clinica_<slug>, public`; as migrations operacionais ficavam segregadas em `database/migrations/tenant` e eram aplicadas sequencialmente em cada schema pelo comando `php artisan tenants:migrate`.

### Prós e Contras das Opções

#### Um schema PostgreSQL por clínica

- **Prós:** Isolamento estrutural no nível de namespace do banco; consultas sem filtro explícito de clínica não enxergam registros de outros schemas; uso de uma única instância PostgreSQL.
- **Contras:** Necessidade de ferramental próprio para provisionamento de schemas (`tenants:criar`) e execução sequencial de migrations em todos os schemas (`tenants:migrate`); complexidade adicional para jobs de fila e autenticação por token.

#### Schema único com coluna `clinica_id`

- **Prós:** Execução única de migrations padrão do framework e simplicidade operacional de schema.
- **Contras:** Descartada em 2019 porque qualquer consulta escrita sem o filtro da clínica exporia dados sensíveis de pacientes de outros tenants.

## Consequências

### Positivas

- Garantiu isolamento forte entre clínicas durante os três primeiros anos de operação, sem ocorrência de vazamento de dados entre tenants.
- Atendeu integralmente à recomendação jurídica inicial para entrada em produção com três clínicas parceiras.

### Negativas

- O tempo de execução sequencial do `tenants:migrate` cresceu linearmente com a base de clientes: o que levava segundos com 3 clínicas (2019) e ~10 minutos com 60 clínicas (2020) atingiu **5h30** com **380 schemas** no incidente de `2022-04-12`, causando estado misto e erros HTTP 500 prolongados em produção.
- Exigiu contornos específicos na API mobile em 2021 (envio de cabeçalho `X-Clinica` para definir o `search_path` antes da validação do token Sanctum) e gerenciamento manual de troca de schema em workers.
- Esses gargalos operacionais levaram à sua substituição em 2022 pelo modelo de schema único com `tenant_id` e escopo global (ver [ADR-014](./ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)), condicionado à criptografia prévia de campos sensíveis (ver [ADR-013](./ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)).

## Evidências e Referências

- **Commits:**
  - `3b304c1a01f4dba5675b32b48d00447244bb0ad6` (`2019-05-06` — modelo `Tenant`, `GerenciadorSchemas` e tabela `tenants`)
  - `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (`2019-05-08` — middleware `DefinirSchemaTenant` com `search_path` e separação de `database/migrations/tenant`)
  - `797ec444b306458bb6173a1cbd97143ba98c6a5b` (`2019-05-10` — comando `tenants:migrate`)
  - `47031f49b5fb8c2cf8b915da8a0f3ad6a994fb21` (`2019-05-17` — comando `tenants:criar`)
  - `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (`2022-06-28` — remoção definitiva do isolamento por schema)
- **Arquivos no repositório:**
  - `app/Tenancy/GerenciadorSchemas.php`
  - `app/Http/Middleware/DefinirSchemaTenant.php`
  - `app/Console/Commands/TenantsMigrate.php`
  - `app/Console/Commands/CriarTenant.php`
  - `database/migrations/2019_05_06_140000_create_tenants_table.php`
- **Rastros consultados:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md`
  - `contexto/slack/arquitetura.md` (`2019-05-14`, `2021-02-18`, `2022-04-12`)
  - `docs/ARQUITETURA.md`
  - `docs/postmortems/2022-04-12-deploy-travado.md`
