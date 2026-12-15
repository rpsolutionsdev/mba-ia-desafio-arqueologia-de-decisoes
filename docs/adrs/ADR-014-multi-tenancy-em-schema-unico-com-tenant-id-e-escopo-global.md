# ADR-014: Multi-tenancy em schema único com tenant_id e escopo global na aplicação

- **Status:** Accepted
- **Date:** 2022-05-20
- **Supersedes:** [ADR-003: Isolamento multi-tenant com um schema PostgreSQL por clínica](./ADR-003-isolamento-multi-tenant-com-schema-por-clinica.md)
- **Depends on:** [ADR-013: Criptografia em nível de campo e índice cego HMAC para CPF](./ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)

## Contexto e Problema

Em `2022-04-12`, o deploy da release 2.14 (adição da coluna indexada `convenio` em `agendamentos`) provocou um incidente grave de **5h30** de degradação parcial em produção: sob o modelo de um schema por clínica (ver [ADR-003](./ADR-003-isolamento-multi-tenant-com-schema-por-clinica.md)), o comando `php artisan tenants:migrate` levou ~50 segundos por schema através de **380 schemas** em sequência. Como o código novo entrou nas duas instâncias web antes do fim das migrations, clínicas ainda não migradas sofreram erros HTTP 500 no painel e na API, além de atrasos/perdas em ~2.200 lembretes e 112 chamados de suporte.

Com projeção comercial de ultrapassar 600 clínicas até o final de 2023 (e atingindo 900 clínicas ativas em fevereiro de 2025), a equipe reuniu-se em `2022-05-20` para escolher um novo modelo de multi-tenancy que resolvesse estruturalmente tanto o crescimento O(N) do tempo de migration quanto a existência de estado misto durante deploys, após cumprir a pré-condição de criptografia de campos exigida pela DPO (ver [ADR-013](./ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)).

### Divergência entre Fontes sobre o Motivo da Decisão

As fontes históricas divergem quanto à motivação desta mudança:

1. **Ata técnica de `2022-05-20` (`contexto/atas/2022-05-20-reuniao-tenancy.md`) e postmortem de `2022-04-14` (`docs/postmortems/2022-04-12-deploy-travado.md`):** Demonstram que a decisão decorreu diretamente da ação corretiva do incidente de deploy de 5h30. A ata registra expressamente que a possibilidade de reduzir a instância do RDS por queda no volume de metadados/conexões foi citada como *"efeito colateral bem-vindo"* e destaca: ***"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."***
2. **Mensagem no Slack `#geral` em `2023-10-17` (`contexto/slack/geral.md`):** Dezessete meses depois, ao montar slides para o conselho, a CEO comenta (*"a unificação do banco foi pra economizar no RDS"*) e o engenheiro de infraestrutura confirma apenas que a conta caiu depois da mudança, sem retificar a motivação original.

**Fonte adotada e justificativa:** Adotam-se o **postmortem de `2022-04-14` e a ata de `2022-05-20`**, pois são registros primários, formais e contemporâneos ao ato decisório — que inclusive anteciparam e refutaram explicitamente a narrativa de redução de custos —, ao passo que a conversa de `2023-10-17` no `#geral` reflete uma lembrança retrospectiva imprecisa que confundiu um benefício secundário com a causa da decisão.

## Fatores de Decisão

- Tempo de execução de migrations constante O(1), independente da quantidade de clínicas ativas.
- Atomicidade de schema nos deploys, eliminando janelas de estado misto entre clínicas migradas e não migradas.
- Segurança operacional compatível com o conhecimento técnico da equipe e com reaproveitamento de conexões no banco e nos workers.
- Conformidade com as salvaguardas de criptografia e testes automatizados recomendadas pela DPO.

## Opções Consideradas

- **Schema único (`public`) com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant` / `TenantScope`):** Tabelas compartilhadas com chave estrangeira indexada `tenant_id`, filtragem e preenchimento automáticos via trait Eloquent, contexto por requisição (`IdentificarTenant`) e suíte dedicada de testes de isolamento.
- **Manter um schema por clínica paralelizando o `tenants:migrate`:** Protótipo com 8 workers paralelos reduzindo 5h30 para ~50 minutos.
- **Um banco de dados isolado por clínica:** Instância lógica de banco separada para cada tenant.
- **Schema único com Row Level Security (RLS) nativo do PostgreSQL:** Políticas de filtragem por linha no banco baseadas em variável de sessão da conexão.

## Decisão

Migrar para **schema único (`public`) com coluna `tenant_id`** em todas as tabelas operacionais da clínica, aplicando isolamento lógico na camada de aplicação por meio do contexto singleton `TenantContext`, do middleware `IdentificarTenant` (que resolve o tenant pelo usuário autenticado na sessão web ou pelo paciente dono do token Sanctum na API) e da trait `BelongsToTenant` (`TenantScope`), voltando a utilizar `php artisan migrate` padrão e instituindo testes automatizados obrigatórios de isolamento entre clínicas.

### Prós e Contras das Opções

#### Schema único com `tenant_id` e escopo global na aplicação

- **Prós:** Migrations executadas uma única vez independentemente do número de clínicas; eliminação do estado misto de schemas em deploy; queda colateral no consumo de metadados/conexões do RDS.
- **Contras:** Fim da separação física entre clínicas; consultas que contornem o Eloquent Global Scope (`DB::table`, SQL cru, `withoutGlobalScopes` ou rotinas sem `TenantContext` ativo, como comandos CLI e jobs) exigem filtro manual explícito por `tenant_id`.

#### Schema por clínica com migrations em paralelo

- **Prós:** Menor alteração no código da aplicação e redução parcial do tempo (de 5h30 para ~50 min com 8 processos).
- **Contras:** Não resolve a raiz do problema (tempo continua crescendo com novas clínicas, persiste estado misto durante deploys e criação paralela de índices pesados degrada o banco em produção).

#### Um banco por clínica

- **Prós:** Isolamento físico máximo por cliente.
- **Contras:** Agrava o tempo de migração e inviabiliza gestão e limites de conexões simultâneas da aplicação/workers com o RDS.

#### Schema único com Row Level Security (RLS) do PostgreSQL

- **Prós:** Reforço de filtragem imposto pelo próprio motor do banco de dados.
- **Contras:** Risco de vazamento entre clínicas caso variáveis de sessão no PostgreSQL não sejam limpas perfeitamente em conexões reaproveitadas por pools ou workers; ausência de domínio técnico de RLS na equipe para operar e depurar políticas com segurança.

## Consequências

### Positivas

- A migração dos dados em produção foi concluída com sucesso na janela de sábado em `2022-06-25`/`2022-06-27`, permitindo escalar a plataforma até 900 clínicas ativas em 2025 com migrations padrão instantâneas.
- Simplificou o fluxo da API `/api/v1` (`9356b121db7b7a40b395f9a8108f1ccced9e6bb0`), removendo o cabeçalho `X-Clinica` nas rotas autenticadas, e reduziu como efeito secundário o custo mensal do RDS.

### Negativas

- Como `TenantScope` só aplica filtro quando `TenantContext::ativo()` é verdadeiro, comandos Artisan (`EnfileirarLembretes`, `RelatorioFaltas`, `CriptografarDadosPacientes`), jobs (`EnviarLembreteAgendamento`) e listeners (`AvisarListaEspera`) dependem de disciplina explícita para filtrar `tenant_id` manualmente e de cobertura contínua em `IsolamentoEntreClinicasTest`.
- A reescrita de `EnfileirarLembretes` na unificação de junho de 2022 introduziu temporariamente um bug de comparação de fuso horário em UTC, corrigido em novembro de 2022.

## Evidências e Referências

- **Commits:**
  - `396964c118618412a1348f5e32f91c7936a3d59d` (`2022-06-07` — `BelongsToTenant`, `TenantScope` e `TenantContext`)
  - `e75b0d0be105ca7bb80710b31dff58e9f4a14d43` (`2022-06-08` — middleware `IdentificarTenant`)
  - `08fab1a32bdad056719035be7f9ff32346cc3092` (`2022-06-09` — retorno das migrations ao diretório padrão e adição de `tenant_id`)
  - `f60eb60863b5805ba133ad1a2eb58d95ac4f8961` (`2022-06-14` — comando `UnificarSchemas` para cópia e conferência de dados)
  - `f61f6057e15d1fc064616766bfdc744c7a7e3e86` (`2022-06-21` — suíte `IsolamentoEntreClinicasTest`)
  - `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (`2022-06-28` — remoção definitiva de `GerenciadorSchemas`, `DefinirSchemaTenant`, `TenantsMigrate` e coluna `tenants.schema`)
  - `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (`2022-07-12` — unificação do middleware `IdentificarTenant` na API pelo dono do token)
- **Arquivos no repositório:**
  - `app/Tenancy/BelongsToTenant.php`
  - `app/Tenancy/TenantScope.php`
  - `app/Tenancy/TenantContext.php`
  - `app/Http/Middleware/IdentificarTenant.php`
  - `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
  - `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
- **Rastros consultados:**
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`
  - `contexto/emails/2022-05-03-dpo-criptografia.md`
  - `contexto/slack/arquitetura.md` (`2022-04-12`, `2022-05-20`, `2022-06-27`)
  - `contexto/slack/geral.md` (`2022-11-08`, `2023-10-17`)
