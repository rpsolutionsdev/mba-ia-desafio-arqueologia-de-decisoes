# Índice de Decisões Arquiteturais (ADRs) — Horalis

Este diretório reúne as **Architecture Decision Records (ADRs)** reconstruídas a partir do código-fonte, do histórico completo do Git (2019–2025) e dos rastros documentais disponíveis (`docs/ARQUITETURA.md`, `docs/postmortems/`, atas, e-mail da DPO e históricos exportados do Slack).

Onde as fontes comprovam o que foi feito mas não registram o motivo ou as alternativas avaliadas, as ADRs preservam explicitamente a marcação `Needs Input` em vez de preencher lacunas com suposições.

---

## Linha do Tempo das ADRs

| ADR | Data | Título | Status | Ciclo de Vida / Observações |
|-----|------|--------|--------|-----------------------------|
| [ADR-001](./ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md) | 2019-04-01 | Adoção do PostgreSQL como banco de dados relacional | `Accepted` | Vigente (`Needs Input` sobre motivação inicial e alternativas) |
| [ADR-002](./ADR-002-arquitetura-monolitica-em-laravel-com-blade.md) | 2019-04-02 | Arquitetura monolítica em Laravel com interface server-side em Blade | `Accepted` | Vigente |
| [ADR-003](./ADR-003-isolamento-multi-tenant-com-schema-por-clinica.md) | 2019-04-02 | Isolamento multi-tenant com um schema PostgreSQL por clínica | `Superseded` | Substituída pela [ADR-014](./ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md) em 2022 |
| [ADR-004](./ADR-004-envio-sincrono-de-lembretes-por-email-via-cron.md) | 2019-06-04 | Envio síncrono de lembretes por e-mail via tarefa agendada no cron | `Superseded` | Substituída pela [ADR-006](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md) em 2020 |
| [ADR-005](./ADR-005-monitoramento-de-excecoes-com-sentry.md) | 2019-09-10 | Monitoramento de exceções com Sentry | `Accepted` | Vigente (`Needs Input` sobre gatilho e alternativas em 2019) |
| [ADR-006](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md) | 2020-02-12 | Processamento assíncrono com filas em Redis e worker dedicado | `Accepted` | Vigente; substitui a [ADR-004](./ADR-004-envio-sincrono-de-lembretes-por-email-via-cron.md) |
| [ADR-007](./ADR-007-abstracao-de-canais-de-lembrete-e-adocao-de-sms-via-twilio.md) | 2020-03-10 | Abstração de canais de lembrete e adoção de SMS via Twilio | `Accepted` | Vigente; emendada pela [ADR-015](./ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) (`Needs Input` sobre outros provedores SMS) |
| [ADR-008](./ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md) | 2021-02-17 | API REST versionada na URL para aplicativo do paciente | `Accepted` | Vigente (`Needs Input` sobre descarte da ideia inicial de GraphQL) |
| [ADR-009](./ADR-009-autenticacao-da-api-do-paciente-com-laravel-sanctum.md) | 2021-02-17 | Autenticação da API do paciente com tokens opacos via Laravel Sanctum | `Accepted` | Vigente |
| [ADR-010](./ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md) | 2021-06-07 | Migração da infraestrutura de VPS única para serviços gerenciados na AWS | `Accepted` | Vigente (`Needs Input` sobre fatores, alternativas e impactos em custo/equipe) |
| [ADR-011](./ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md) | 2021-08-10 | Armazenamento de anexos em Amazon S3 com URLs pré-assinadas | `Accepted` | Vigente (`Needs Input` sobre outras opções de storage compartilhado) |
| [ADR-012](./ADR-012-sessoes-web-e-cache-centralizados-em-redis.md) | 2021-08-17 | Sessões web e cache centralizados em Redis | `Accepted` | Vigente (`Needs Input` sobre outros drivers de sessão distribuída) |
| [ADR-013](./ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md) | 2022-05-10 | Criptografia em nível de campo e índice cego HMAC para CPF | `Accepted` | Vigente; pré-condição LGPD para a [ADR-014](./ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md) |
| [ADR-014](./ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md) | 2022-05-20 | Multi-tenancy em schema único com tenant_id e escopo global na aplicação | `Accepted` | Vigente; substitui a [ADR-003](./ADR-003-isolamento-multi-tenant-com-schema-por-clinica.md) e registra divergência entre fontes |
| [ADR-015](./ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | 2023-09-12 | WhatsApp Cloud API como canal principal de lembretes com fallback para SMS | `Accepted` | Vigente; emenda a [ADR-007](./ADR-007-abstracao-de-canais-de-lembrete-e-adocao-de-sms-via-twilio.md) |

---

## Grafo de Relações entre ADRs

O diagrama abaixo representa exatamente todas as relações declaradas nos metadados das ADRs (`Supersedes` / `Superseded by`, `Amends` / `Amended by`, `Depends on` e `Relates to`). `ADR-005` (Sentry) não possui relação direta declarada nos metadados e aparece como nó independente.

```mermaid
flowchart TD
    classDef accepted fill:#dcfce7,stroke:#166534,color:#14532d
    classDef superseded fill:#f3f4f6,stroke:#6b7280,color:#374151,stroke-dasharray: 5 5

    ADR001["ADR-001: PostgreSQL<br/>(2019-04-01 • Accepted)"]:::accepted
    ADR002["ADR-002: Monólito Laravel + Blade<br/>(2019-04-02 • Accepted)"]:::accepted
    ADR003["ADR-003: Schema por clínica<br/>(2019-04-02 • Superseded)"]:::superseded
    ADR004["ADR-004: Lembretes síncronos via cron<br/>(2019-06-04 • Superseded)"]:::superseded
    ADR005["ADR-005: Monitoramento com Sentry<br/>(2019-09-10 • Accepted)"]:::accepted
    ADR006["ADR-006: Filas em Redis + worker<br/>(2020-02-12 • Accepted)"]:::accepted
    ADR007["ADR-007: CanalLembrete + SMS Twilio<br/>(2020-03-10 • Accepted)"]:::accepted
    ADR008["ADR-008: API REST /api/v1<br/>(2021-02-17 • Accepted)"]:::accepted
    ADR009["ADR-009: Auth API com Sanctum<br/>(2021-02-17 • Accepted)"]:::accepted
    ADR010["ADR-010: Migração VPS para AWS<br/>(2021-06-07 • Accepted)"]:::accepted
    ADR011["ADR-011: Anexos em S3 + URL temporária<br/>(2021-08-10 • Accepted)"]:::accepted
    ADR012["ADR-012: Sessões e cache em Redis<br/>(2021-08-17 • Accepted)"]:::accepted
    ADR013["ADR-013: Criptografia de campo + HMAC CPF<br/>(2022-05-10 • Accepted)"]:::accepted
    ADR014["ADR-014: Schema único + tenant_id<br/>(2022-05-20 • Accepted)"]:::accepted
    ADR015["ADR-015: WhatsApp Cloud API + fallback SMS<br/>(2023-09-12 • Accepted)"]:::accepted

    %% Substituições (Supersedes / Superseded by)
    ADR006 -->|supersedes| ADR004
    ADR014 -->|supersedes| ADR003

    %% Emendas (Amends / Amended by)
    ADR015 -->|amends| ADR007

    %% Dependências (Depends on)
    ADR003 -->|depends on| ADR001
    ADR007 -->|depends on| ADR006
    ADR009 -->|depends on| ADR008
    ADR011 -->|depends on| ADR010
    ADR012 -->|depends on| ADR006
    ADR012 -->|depends on| ADR010
    ADR014 -->|depends on| ADR013

    %% Relações complementares (Relates to)
    ADR002 <-->|relates to| ADR008
    ADR011 <-->|relates to| ADR012
    ADR013 <-->|relates to| ADR003
```

---

## Candidatos Avaliados que Não Viraram ADR

Durante a arqueologia do repositório e dos canais do Slack, vários eventos de alto volume de arquivos alterados, discussões técnicas ou incidentes operacionais foram avaliados como potenciais ADRs e **descartados** por não atenderem simultaneamente à **regra dos 3 Es** do curso: uma decisão só pede ADR quando é **Estrutural** (molda componentes, fronteiras, integrações ou topologia do sistema), **Evidente** (outros engenheiros precisam entender o *porquê* e os trade-offs não óbvios no código) e **Estável** (compromisso duradouro com custo relevante de reversão, e não ajuste efêmero).

### 1. Troca do formatador de código `php-cs-fixer` pelo `Laravel Pint`

- **Evidências:** Commits `d747518f64ea8561ed60ff491b6b532fa7481a47` (`2019-04-25`), `d1794073071cb7cb398a449f7e4a3a5e6151d563` (`2023-01-10`) e `97ab0bf1e98e3c4afc095bd5b347f9744e8947cf` (`2023-01-10`, reformatando 120 arquivos); rastro `contexto/slack/geral.md` (`2023-01-10`).
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Trata-se de convenção de estilo e ferramenta de desenvolvimento (`require-dev`, `pint.json`), matéria de *engineering guidelines* e não de arquitetura; não altera execução, contratos, persistência nem integrações.
  - **Evidente — Não:** Apesar do alto número de arquivos tocados no Git, `pint.json` é autodescritivo e não envolve trade-off arquitetural que condicione decisões futuras.
  - **Estável — Irrelevante arquiteturalmente:** Pode ser substituída em minutos sem impacto algum no sistema em produção.

### 2. Ajuste de `timeout`, `tries` e `backoff` no job de lembretes e no worker

- **Evidências:** Commit `83763e2beb4958222488dd3b5d155b52557f7e02` (`2024-03-12`); rastro `contexto/slack/arquitetura.md` (`2024-03-12`); arquivos `app/Jobs/EnviarLembreteAgendamento.php` e `docker-compose.yml`.
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Apesar de discutida no canal `#arquitetura`, a mudança não alterou o desenho de filas em Redis nem o isolamento do worker (já decididos na [ADR-006](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)); apenas corrigiu valores numéricos incompatíveis (`$timeout = 120` no job era maior que `--timeout=60` no worker, fazendo o worker matar o job prematuramente durante lentidão do Twilio).
  - **Evidente — Não:** Os parâmetros `$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]` e `retry_after = 90` documentam diretamente a política operacional no código.
  - **Estável — Não:** São parâmetros finos de calibração operacional sujeitos a ajustes conforme o comportamento de rede dos provedores externos.

### 3. Extração do cálculo de horários livres para o serviço `App\Agenda\Disponibilidade`

- **Evidências:** Commits `e3b22522a2d372e212768e44a73b79c11eb419ce` (`2025-01-21`), `a09664adfd87a37aa3a48698bb234e40134a7632` (`2025-01-23`) e `8cd4f7d229c8e4a459e66ae8e84114a991e2b167` (`2025-02-18`); arquivo `app/Agenda/Disponibilidade.php`.
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Refatoração interna localizada (*Extract Class* / DRY) para eliminar duplicação do cálculo de disponibilidade, bloqueios e feriados entre controllers Blade e controllers `/api/v1`. Não instituiu uma camada de serviços transversal na arquitetura (demais fluxos, como pacientes, profissionais e lista de espera, permanecem consultando Eloquent diretamente nos controllers).
  - **Evidente — Não:** O objetivo de centralizar a regra após correções repetidas de divergência na API (`a00525ba`, `0ff72466`, `70931e15`) é evidente pela leitura do código.
  - **Estável — Insuficiente isoladamente:** Por não ser uma mudança estrutural de arquitetura e ter baixo custo de refatoração interna, falha nos dois primeiros Es.

### 4. Uso de eventos síncronos internos para mudança de status (`AgendamentoStatusAlterado`)

- **Evidências:** Commits `8aad4ed19f20dd9810bcc786988511cd9442b0ff` (`2022-10-04`), `9c5c3ab1cb193d5c8adb19698500904d81600284` (`2022-10-06`) e `3f249420ac7606110f1b7816dbcbea99f174ee0b` (`2023-11-14`); arquivos `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/RegistrarMudancaDeStatus.php` e `app/Listeners/AvisarListaEspera.php`.
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Não introduz arquitetura orientada a eventos distribuída nem mensageria assíncrona (nenhum listener implementa `ShouldQueue`); trata-se de despacho síncrono em memória do próprio Laravel restrito a um único método (`Agendamento::alterarStatus`) para gravar log e preencher `avisado_em`.
  - **Evidente — Não:** Mapeamento direto e idiomático em `EventServiceProvider`, sem trade-offs sistêmicos ocultos.
  - **Estável — Baixo custo de mudança:** Pode ser substituído por chamadas diretas ou novos listeners em poucas linhas sem afetar contratos nem infraestrutura.

### 5. Atualizações evolutivas de versão do Laravel, PHP e imagens de banco/cache

- **Evidências:** Commits `5f57d55eba6cef474fddde79203bc89281db14dc` (`2019-12-10`, Laravel 6 / PHP 7.4), `2069974c6e9fbb0afcfdd17583dc4f9e6cd222eb` (`2021-01-12`, Laravel 8 / PHP 8.0), `9cae2ef4e8387d16f0e50feafec4517f8c7656e8` (`2022-09-13`, Laravel 9 / PHP 8.1), `40d1dc920a67d06ba275319ba5a08b52ea31e078` (`2023-07-11`, Laravel 10 / PHP 8.2) e `c83bd4a26be20914901eaecb83e8a2abd747c4ee` (`2024-05-14`, Postgres 16); rastro `contexto/slack/arquitetura.md` (`2023-07-05`).
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Como resumiu o próprio CTO no Slack em `2023-07-05` (*"nada, só dependência"*), tratam-se de atualizações de manutenção da stack já escolhida nas [ADR-001](./ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md) e [ADR-002](./ADR-002-arquitetura-monolitica-em-laravel-com-blade.md), sem alteração de estilo arquitetural nem quebra de contratos externos.
  - **Evidente — Não:** Manutenção natural de ciclo de vida de suporte de versões.
  - **Estável — Não:** Versões de runtime e framework são transitórias por natureza e evoluem continuamente.

### 6. Hotfix de fuso horário (`UTC` vs timezone da clínica) no comando `lembretes:enfileirar`

- **Evidências:** Commit `81c99499d36a0cbb4dc1c738d5670afddbe0ec27` (`2022-11-08`); rastro `contexto/slack/geral.md` (`2022-11-08`); arquivo `app/Console/Commands/EnfileirarLembretes.php`.
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Correção de bug introduzido na reescrita de junho de 2022, quando a query passou a usar `now()` do PostgreSQL (em UTC) em vez do fuso horário já modelado em `tenants.timezone` desde 2019 (`2019_05_06_140000_create_tenants_table.php`).
  - **Evidente — Não:** Não houve escolha entre opções arquiteturais; disparar lembretes três horas adiantados na madrugada era um defeito funcional.
  - **Estável — Não:** Correção pontual de implementação em uma consulta.

### 7. Evoluções funcionais e entidades de domínio (teleconsulta, convênio, status, lista de espera e relatório de faltas)

- **Evidências:** Commits `e28ebbc665b65eb0f4cfe5e8f29e5e7072f618d7` (`2020-03-24`), `fc66a7336505f9c727a56d10943a60581cfa1c9b` (`2020-10-07`), `bc6e413514fbe570e658e48d6b2295613e058b49` (`2022-04-11`), `7af58abf012b8f26dfcfed9a7c6414b28f8928ed` (`2023-08-08`) e `da7e7f6b427953a6e06ebde96380d3af810e8373` (`2024-02-06`); rastro `contexto/slack/arquitetura.md` (`2020-10-05`).
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Adição de colunas, tabelas e telas de negócio que seguem estritamente os padrões existentes do monólito (models com `BelongsToTenant`, views Blade e recursos da API `v1`).
  - **Evidente — Não:** Traduzem requisitos de produto das clínicas, e não escolhas técnicas de arquitetura.
  - **Estável — Irrelevante para ADR:** Modelagem funcional comum pertence ao código/migrations e ao modelo de dados do HLD, não a ADRs.

### 8. Ergonomia do `docker-compose.yml` de desenvolvimento, compressão `gzip` e políticas de janela de deploy

- **Evidências:** Commits `239b90b9f1bea4fb990e05f75b0ab28148029b98` (`2024-11-12`, `gzip` no Nginx), `eff7ee971f61ade7cfebc6ad26f8ee13b0c648b4` (`2025-03-11`, `entrypoint.sh` aguardando banco e rodando migrations/seed), `23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c` (`2025-07-08`, troca do MinIO por `adobe/s3mock` no ambiente local) e `5bedfc938f04c2f4007f2e60f907b12e2bd885db` (`2025-10-14`, banco `horalis_test`); rastros `contexto/slack/arquitetura.md` (`2020-02-14`, `2020-11-27`, `2025-03-11`) e `docs/postmortems/2022-04-12-deploy-travado.md`.
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estrutural — Não:** Automação de setup local, diretiva padrão de servidor HTTP e regras operacionais de calendário de equipe (evitar deploy às sextas ou em horário comercial) não alteram a arquitetura de software em produção.
  - **Evidente — Não:** Configurações autoexplicativas em `docker-compose.yml`, `docker/entrypoint.sh` e `docker/nginx/default.conf`.
  - **Estável — Não:** Ferramentas auxiliares de mock local e janelas operacionais mudam sem custo arquitetural.

### 9. Prova de conceito temporária de busca de pacientes com Laravel Scout e Meilisearch

- **Evidências:** Commits da PoC `a08461fc0cb50af41cc54b34c174871369376799` (`2023-05-16`), `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (`2023-05-16`) e `8629f57bfac93805951caaa655e00a959f5058b8` (`2023-05-18`), revertidos integralmente em `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b` e `c99efbbac1a1724a64b197d73d141070b8cf849b` (`2023-06-06`); rastro `contexto/slack/geral.md` (`2023-05-09` a `2023-06-07`).
- **Por que ficou de fora (Regra dos 3 Es):**
  - **Estável — Não:** Tratou-se explicitamente de um teste exploratório de duas semanas (*"ok, mas é teste. duas semanas e a gente decide"*), revertido por completo na `main` sem jamais se tornar uma escolha consolidada.
  - **Estrutural — Não:** Após os três `git revert` e o desligamento do contêiner em junho de 2023, nenhum serviço, pacote ou acoplamento restou na arquitetura, que continuou usando `ILIKE` no PostgreSQL ([ADR-001](./ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md)).
  - **Evidente — Não:** Como a tentativa temporária não existe no código atual (`HEAD`), não há componente vigente cuja presença exija ADR para orientar quem trabalha na base hoje.
