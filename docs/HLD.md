# High Level Design (HLD) — Horalis (Estado Atual)

Este documento descreve a arquitetura vigente da plataforma **Horalis** conforme verificada diretamente no código-fonte e na configuração do `HEAD` do repositório. Ele substitui como referência arquitetural o documento histórico `docs/ARQUITETURA.md` (escrito em julho de 2019 e defasado em relação ao sistema atual).

---

## 1. Objetivo Técnico

O **Horalis** é uma plataforma SaaS multi-tenant de gestão de agendamentos clínicos que atende centenas de clínicas de saúde. Do ponto de vista técnico, a arquitetura atual tem como objetivos:

- Disponibilizar um **painel web operacional** (renderizado no servidor) para recepcionistas, profissionais e administradores gerenciarem agendas diárias, cadastros de pacientes, marcações, status de atendimento, anexos clínicos e lista de espera.
- Expor uma **API REST pública e versionada (`/api/v1`)** para o aplicativo mobile dos pacientes consultarem horários livres, marcarem, reagendarem e cancelarem consultas com compatibilidade retroativa de contrato.
- Executar o **envio automatizado e assíncrono de lembretes de consulta** com 24 horas de antecedência, priorizando WhatsApp com fallback transparente para SMS.
- Garantir **isolamento lógico multi-tenant** entre clínicas em banco relacional unificado, aliado à **proteção criptográfica em nível de campo** para dados pessoais e clínicos sensíveis sob a LGPD.
- Permitir **escalonamento horizontal stateless** da camada web atrás de balanceador de carga.

---

## 2. Arquitetura Geral

O sistema segue o estilo de **monólito modularizado em PHP 8.2 sobre Laravel 10** ([ADR-002](./adrs/ADR-002-arquitetura-monolitica-em-laravel-com-blade.md)), no qual uma única base de código e imagem de contêiner (`docker/Dockerfile`) desempenha três papéis de execução independentes (`app`, `worker` e `scheduler`), apoiados por serviços gerenciados de persistência, estado em memória e armazenamento de objetos na AWS ([ADR-010](./adrs/ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)).

```mermaid
flowchart LR
    Equipe["Equipe da Clínica<br/>(Navegador Web)"]
    AppMobile["App Mobile do Paciente<br/>(iOS / Android)"]

    subgraph Horalis["Plataforma Horalis (AWS / Ambiente Conteinerizado)"]
        LB["Load Balancer / Nginx<br/>(HTTP/HTTPS • FastCGI)"]
        App["Aplicação Laravel (app)<br/>(PHP 8.2-FPM • Blade + API /api/v1)"]
        Scheduler["Scheduler (scheduler)<br/>(php artisan schedule:work)"]
        Worker["Queue Worker (worker)<br/>(queue:work redis)"]
        Postgres[("PostgreSQL 16 (RDS)<br/>Schema único + tenant_id")]
        Redis[("Redis 7 (ElastiCache)<br/>Filas, Sessões e Cache")]
        S3[("Amazon S3<br/>Bucket privado de anexos")]
    end

    Meta["Meta WhatsApp Cloud API<br/>(Graph API v18.0)"]
    Twilio["Twilio REST API<br/>(SMS)"]
    Sentry["Sentry<br/>(Monitoramento de Erros)"]

    Equipe -->|HTTPS / HTML + Cookies| LB
    AppMobile -->|HTTPS / JSON + Bearer Token| LB
    LB -->|FastCGI :9000| App

    App -->|SQL / PDO| Postgres
    App -->|RESP / Predis| Redis
    App -->|HTTPS / AWS SDK S3| S3
    Equipe -.->|HTTPS GET temporário| S3

    Scheduler -->|SQL leitura| Postgres
    Scheduler -->|Enfileira jobs + lock| Redis

    Worker -->|Consome fila notificacoes| Redis
    Worker -->|SQL leitura/atualização| Postgres
    Worker -->|HTTPS POST primário| Meta
    Worker -->|HTTPS POST fallback| Twilio

    App -.->|HTTPS / Exceções| Sentry
    Worker -.->|HTTPS / Exceções| Sentry
```

### Unidades de Implantação (Containers Atuais)

| Unidade / Serviço | Tecnologia (`HEAD`) | Responsabilidade Principal | ADRs Vigentes |
|-------------------|---------------------|----------------------------|---------------|
| **Servidor Web / Proxy (`nginx` + ALB)** | Nginx `1.27.5-alpine` atrás de Load Balancer AWS | Terminação HTTP, compressão `gzip`, entrega de estáticos (`public/`) e encaminhamento FastCGI à porta `9000` do PHP-FPM | [ADR-002](./adrs/ADR-002-arquitetura-monolitica-em-laravel-com-blade.md), [ADR-010](./adrs/ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md) |
| **Aplicação (`app`)** | PHP `8.2.34-fpm-bookworm` + Laravel `10` | Processa requisições síncronas do painel Blade (`routes/web.php`), da API REST (`routes/api.php`) e do health check (`GET /health`) | [ADR-002](./adrs/ADR-002-arquitetura-monolitica-em-laravel-com-blade.md), [ADR-008](./adrs/ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md), [ADR-010](./adrs/ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md) |
| **Worker de Filas (`worker`)** | PHP `8.2` CLI (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`) | Consome jobs assíncronos em background, especialmente `EnviarLembreteAgendamento` | [ADR-006](./adrs/ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md) |
| **Agendador (`scheduler`)** | PHP `8.2` CLI (`php artisan schedule:work`) | Executa tarefas periódicas definidas em `App\Console\Kernel` (`lembretes:enfileirar` a cada 10 minutos) | [ADR-006](./adrs/ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md), [ADR-010](./adrs/ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md) |
| **Banco Relacional (`postgres`)** | PostgreSQL `16` (Amazon RDS em produção; `postgres:16.15-alpine` em dev) | Persistência transacional única em schema compartilhado `public` com isolamento por `tenant_id` | [ADR-001](./adrs/ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md), [ADR-014](./adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md) |
| **Armazenamento em Memória (`redis`)** | Redis `7.2` (Amazon ElastiCache em produção; `redis:7.2.16-alpine` em dev) | Broker de filas (DB `0`), sessões web compartilhadas e cache/locks atômicos (DB `1` / `0`) | [ADR-006](./adrs/ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md), [ADR-012](./adrs/ADR-012-sessoes-web-e-cache-centralizados-em-redis.md) |
| **Armazenamento de Objetos (`s3`)** | Amazon S3 (bucket `horalis-anexos`; emulado por `adobe/s3mock:4.7.0` em dev) | Guarda privada de exames e documentos clínicos anexados aos agendamentos | [ADR-011](./adrs/ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md) |

---

## 3. Componentes Internos da Aplicação

Dentro do container `app` (e compartilhados por `worker` e `scheduler`), o código organiza-se nos seguintes componentes lógicos:

1. **Camada HTTP do Painel Web (`app/Http/Controllers/`, `resources/views/`)**:
   - Controladores (`LoginController`, `AgendaController`, `AgendamentoController`, `PacienteController`, `ProfissionalController`, `AnexoController`, `ListaEsperaController`) que processam sessões autenticadas (`guard: web`) e renderizam templates Blade estilizados com `public/css/painel.css` ([ADR-002](./adrs/ADR-002-arquitetura-monolitica-em-laravel-com-blade.md)).
2. **Camada HTTP da API Mobile v1 (`app/Http/Controllers/Api/V1/`, `app/Http/Resources/`)**:
   - Controladores REST (`AuthController`, `HorarioController`, `AgendamentoController`) e serializador `AgendamentoResource`, autenticados via tokens opacos do Laravel Sanctum ([ADR-008](./adrs/ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md), [ADR-009](./adrs/ADR-009-autenticacao-da-api-do-paciente-com-laravel-sanctum.md)).
3. **Núcleo de Multi-Tenancy (`app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php`)**:
   - `TenantContext` (singleton no container de IoC) mantém a clínica ativa da requisição; `IdentificarTenant` resolve o `Tenant` a partir de `$request->user()->tenant_id` (funcionando tanto para `User` no painel quanto para `Paciente` na API); a trait `BelongsToTenant` registra o `TenantScope` para filtrar leituras e preencher `tenant_id` na criação ([ADR-014](./adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).
4. **Serviço de Disponibilidade de Agenda (`app/Agenda/Disponibilidade.php`)**:
   - Centraliza o cálculo de horários livres (`horariosLivres`), detecção de sobreposição de horários (`conflita`) e verificação de dias bloqueados ou feriados nacionais (`diaBloqueado` + `config/feriados.php`), sendo consumido tanto pelo painel quanto pela API `v1`.
5. **Eventos de Mudança de Status (`app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/`)**:
   - Disparado sincronamente por `Agendamento::alterarStatus()`, aciona `RegistrarMudancaDeStatus` (auditoria em log) e `AvisarListaEspera` (marcação de `avisado_em` nas entradas compatíveis da fila de espera).
6. **Subsistema de Lembretes (`app/Lembretes/`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`)**:
   - `EnfileirarLembretes` seleciona agendamentos ativos nas próximas 24 horas no fuso horário de cada clínica (`Tenant::agora()`) e despacha jobs; `FabricaDeCanais` monta o composite `CanalComFallback` encadeando `WhatsAppCloud` e `SmsTwilio` (ou o decorator `LogCanal` quando o driver do canal é `log`), normalizando telefones para E.164 em `Telefone` ([ADR-006](./adrs/ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md), [ADR-007](./adrs/ADR-007-abstracao-de-canais-de-lembrete-e-adocao-de-sms-via-twilio.md), [ADR-016](./adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
7. **Armazenamento de Anexos (`app/Anexos/ArmazenamentoAnexos.php`)**:
   - Persiste arquivos validados no disco `s3` sob o prefixo `tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}` e emite URLs temporárias pré-assinadas com expiração de 10 minutos ([ADR-011](./adrs/ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md)).
8. **Criptografia e Índice Cego de CPF (`app/Criptografia/HashCpf.php`, casts Eloquent e `app/Rules/Cpf.php`)**:
   - Cifra `Paciente::$cpf` e `Agendamento::$notas_clinicas` com `encrypted` cast e gera `cpf_hash` determinístico via HMAC-SHA256 com `CPF_HASH_KEY` para unicidade e busca exata ([ADR-013](./adrs/ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)).
9. **Comandos Operacionais CLI (`app/Console/Commands/`)**:
   - `RelatorioFaltas` (`relatorios:faltas {clinica} {--mes=}`) para apuração mensal de taxa de faltas por profissional, e `CriptografarDadosPacientes` (`pacientes:criptografar`) para conversão idempotente de dados em texto claro.

---

## 4. Fluxos de Requisição e Processamento

### 4.1. Painel Web (Sessão + Blade + Anexos em S3)

1. O navegador envia requisição HTTP para o Load Balancer / Nginx, que repassa via FastCGI ao `app`.
2. O grupo de middlewares `web` restaura a sessão do usuário a partir do **Redis** ([ADR-012](./adrs/ADR-012-sessoes-web-e-cache-centralizados-em-redis.md)) e valida o token CSRF.
3. Os middlewares `auth` e `tenant` (`IdentificarTenant`) confirmam o `User` logado e registram sua clínica no `TenantContext` ([ADR-014](./adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).
4. O controller executa a operação sobre models Eloquent (automaticamente filtrados por `tenant_id` via `TenantScope`). Em buscas de paciente por nome utiliza `ILIKE` direto no PostgreSQL ([ADR-001](./adrs/ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md), após a rejeição de motor externo na [ADR-015](./adrs/ADR-015-rejeicao-de-motor-de-busca-dedicado-com-meilisearch.md)); em buscas por CPF calcula `HashCpf::gerar($cpf)` e consulta `cpf_hash` ([ADR-013](./adrs/ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)).
5. No download de um anexo (`GET /anexos/{id}`), o Laravel valida que o registro pertence ao tenant ativo, gera uma `temporaryUrl` de 10 minutos no S3 e retorna redirecionamento HTTP `302` para o navegador baixar o objeto diretamente do S3 ([ADR-011](./adrs/ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md)).

### 4.2. API Mobile (`/api/v1` + Sanctum + Controle Transacional)

1. **Autenticação (`POST /api/v1/auth/token`):** O app informa `{email, senha, clinica, dispositivo?}`. `AuthController` localiza o `Tenant` pelo `slug`, ativa o `TenantContext`, autentica o `Paciente` e emite um token opaco Sanctum gravado em `personal_access_tokens` ([ADR-008](./adrs/ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md), [ADR-009](./adrs/ADR-009-autenticacao-da-api-do-paciente-com-laravel-sanctum.md)).
2. **Operações autenticadas:** O app envia `Authorization: Bearer <token>`. O middleware `auth:sanctum` resolve o `Paciente` dono do token; em seguida, `IdentificarTenant` define o `Tenant` a partir de `$paciente->tenant_id` sem depender de cabeçalhos extras ([ADR-014](./adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).
3. **Marcação / Reagendamento (`POST /api/v1/agendamentos`):** `Api\V1\AgendamentoController::store` abre transação no PostgreSQL (`DB::transaction`), obtém lock pessimista no profissional (`lockForUpdate()`), valida conflitos e disponibilidade via `App\Agenda\Disponibilidade` (retornando `409 Conflict` se o horário acabou de ser ocupado ou `422` se fora da agenda), cria o novo agendamento e, se `reagendar_de` foi enviado, cancela o anterior disparando `AgendamentoStatusAlterado`.

### 4.3. Pipeline Assíncrono de Lembretes

```mermaid
sequenceDiagram
    participant Sch as Scheduler (schedule:work)
    participant PG as PostgreSQL
    participant Rd as Redis (Cache + Fila)
    participant Wk as Worker (queue:work)
    participant WA as Meta WhatsApp Cloud API
    participant Tw as Twilio SMS API

    Sch->>PG: Busca tenants e agendamentos ativos nas próximas 24h (no timezone do tenant)
    loop Para cada agendamento elegível
        Sch->>Rd: Cache::add("lembretes:enfileirado:{id}", TTL 1h)
        alt Lock obtido
            Sch->>Rd: Despacha EnviarLembreteAgendamento na fila "notificacoes"
        end
    end

    Wk->>Rd: Consome job da fila "notificacoes"
    Wk->>PG: Carrega Agendamento + Paciente + Profissional + Tenant
    alt Paciente com aceita_whatsapp = true e telefone válido
        Wk->>WA: POST /v18.0/{phone_number_id}/messages (template)
        alt Falha ou timeout na API da Meta
            Wk->>Tw: Fallback POST /Messages.json (SMS)
        end
    else Paciente sem opt-in de WhatsApp
        Wk->>Tw: POST /Messages.json (SMS)
    end
    Wk->>PG: Grava lembrete_enviado_em = now()
```

---

## 5. Modelo de Dados

Todas as tabelas residem no **schema único `public` do PostgreSQL** ([ADR-001](./adrs/ADR-001-adocao-do-postgresql-como-banco-de-dados-relacional.md), [ADR-014](./adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).

```mermaid
erDiagram
    TENANTS ||--o{ USERS : possui
    TENANTS ||--o{ PROFISSIONAIS : possui
    TENANTS ||--o{ SERVICOS : possui
    TENANTS ||--o{ PACIENTES : possui
    TENANTS ||--o{ AGENDAMENTOS : possui
    TENANTS ||--o{ LISTA_ESPERA : possui

    PROFISSIONAIS ||--o{ DISPONIBILIDADES : define
    PROFISSIONAIS ||--o{ BLOQUEIOS : sofre
    PROFISSIONAIS ||--o{ AGENDAMENTOS : atende

    PACIENTES ||--o{ AGENDAMENTOS : agenda
    PACIENTES ||--o{ LISTA_ESPERA : aguarda
    PACIENTES ||--o{ PERSONAL_ACCESS_TOKENS : autentica

    SERVICOS ||--o{ AGENDAMENTOS : tipifica
    AGENDAMENTOS ||--o{ ANEXOS : contem

    TENANTS {
        bigint id PK
        varchar nome
        varchar slug UK
        varchar timezone
    }
    USERS {
        bigint id PK
        bigint tenant_id FK
        varchar name
        varchar email UK
        varchar password
        varchar papel
    }
    PACIENTES {
        bigint id PK
        bigint tenant_id FK
        varchar nome
        text cpf "encrypted"
        varchar cpf_hash "HMAC-SHA256 index"
        varchar telefone
        varchar email "UK(tenant_id, email)"
        varchar senha "hashed nullable"
        boolean aceita_whatsapp
    }
    PROFISSIONAIS {
        bigint id PK
        bigint tenant_id FK
        varchar nome
        varchar especialidade
        varchar registro
        boolean ativo
    }
    SERVICOS {
        bigint id PK
        bigint tenant_id FK
        varchar nome
        smallint duracao_minutos
    }
    DISPONIBILIDADES {
        bigint id PK
        bigint tenant_id FK
        bigint profissional_id FK
        tinyint dia_semana
        time hora_inicio
        time hora_fim
    }
    BLOQUEIOS {
        bigint id PK
        bigint tenant_id FK
        bigint profissional_id FK "nullable"
        date data
        date data_fim "nullable"
        varchar motivo
    }
    AGENDAMENTOS {
        bigint id PK
        bigint tenant_id FK
        bigint paciente_id FK
        bigint profissional_id FK
        bigint servico_id FK
        timestamp inicio
        timestamp fim
        varchar status
        text notas_clinicas "encrypted nullable"
        timestamp lembrete_enviado_em "nullable"
        varchar link_teleconsulta "nullable"
        varchar convenio "nullable index"
    }
    ANEXOS {
        bigint id PK
        bigint tenant_id FK
        bigint agendamento_id FK
        varchar caminho "chave S3"
        varchar nome_original
        varchar tipo
        int tamanho
    }
    LISTA_ESPERA {
        bigint id PK
        bigint tenant_id FK
        bigint paciente_id FK
        bigint profissional_id FK "nullable"
        bigint servico_id FK "nullable"
        date data_desejada
        varchar observacao
        timestamp avisado_em "nullable"
    }
    PERSONAL_ACCESS_TOKENS {
        bigint id PK
        varchar tokenable_type
        bigint tokenable_id
        varchar name
        varchar token UK
        timestamp last_used_at
        timestamp expires_at
    }
```

*(Além das tabelas de negócio acima, o schema `public` contém `failed_jobs`, `password_resets` e `migrations`.)*

---

## 6. Interfaces Públicas

### 6.1. Rotas Web e Operacionais (`routes/web.php`)

| Método | Rota | Middleware | Descrição |
|--------|------|------------|-----------|
| `GET` | `/health` | `web` | Health check do balanceador; retorna `200 {"status": "ok"}` ([ADR-010](./adrs/ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)) |
| `GET` | `/login` | `web`, `guest` | Formulário Blade de login da equipe |
| `POST` | `/login` | `web`, `guest` | Autentica `User` e regenera sessão no Redis |
| `POST` | `/logout` | `web`, `auth` | Encerra sessão e invalida token CSRF |
| `GET` | `/` | `web`, `auth`, `tenant` | Redireciona para `/agenda` |
| `GET` | `/agenda` | `web`, `auth`, `tenant` | Agenda diária da clínica com resumo por status e filtro por data/profissional |
| `GET` | `/agendamentos/novo` | `web`, `auth`, `tenant` | Formulário de criação de agendamento |
| `POST` | `/agendamentos` | `web`, `auth`, `tenant` | Valida disponibilidade/conflito e cria agendamento |
| `PATCH` | `/agendamentos/{id}/status` | `web`, `auth`, `tenant` | Atualiza status (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`) e dispara `AgendamentoStatusAlterado` |
| `POST` | `/agendamentos/{id}/anexos` | `web`, `auth`, `tenant` | Upload de anexo (`pdf,jpg,jpeg,png,txt`, até 10 MB) para o S3 ([ADR-011](./adrs/ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md)) |
| `GET` | `/anexos/{id}` | `web`, `auth`, `tenant` | Gera URL temporária S3 (10 min) e redireciona (`302`) |
| `GET` | `/pacientes` | `web`, `auth`, `tenant` | Listagem paginada (20/página) e filtro por nome (`ILIKE`) |
| `GET` | `/pacientes/busca` | `web`, `auth`, `tenant` | Busca exata de paciente por CPF via `cpf_hash` |
| `GET` | `/pacientes/{id}` | `web`, `auth`, `tenant` | Ficha do paciente (com CPF formatado decifrado e histórico de consultas) |
| `POST` | `/pacientes` | `web`, `auth`, `tenant` | Cadastro de paciente com validação de dígitos de CPF, hash HMAC e opt-in de WhatsApp |
| `GET` | `/profissionais` | `web`, `auth`, `tenant` | Listagem de profissionais e faixas de disponibilidade semanal |
| `GET` | `/lista-espera` | `web`, `auth`, `tenant` | Listagem ordenada por ordem de entrada (`created_at`) |

### 6.2. API REST do Aplicativo do Paciente (`routes/api.php` — Prefixo `/api/v1`)

Todas as rotas abaixo possuem middleware `api` (`throttle:api`, limite de 60 requisições/minuto por usuário autenticado ou IP configurado em `RouteServiceProvider`) ([ADR-008](./adrs/ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md), [ADR-009](./adrs/ADR-009-autenticacao-da-api-do-paciente-com-laravel-sanctum.md)):

| Método | Endpoint | Auth | Entrada / Query | Resposta Principal |
|--------|----------|------|-----------------|--------------------|
| `POST` | `/api/v1/auth/token` | Pública | `{email, senha, clinica, dispositivo?}` | `201 {token, tipo: "Bearer", paciente: {id, nome}}` ou `422` |
| `GET` | `/api/v1/horarios` | `auth:sanctum`, `tenant` | `?profissional_id=&servico_id=&data=AAAA-MM-DD` (data >= hoje da clínica) | `200 {data, profissional_id, servico_id, horarios: ["HH:MM", ...]}` |
| `GET` | `/api/v1/agendamentos` | `auth:sanctum`, `tenant` | `?page=` | `200` coleção paginada (20 itens) de `AgendamentoResource` |
| `POST` | `/api/v1/agendamentos` | `auth:sanctum`, `tenant` | `{profissional_id, servico_id, inicio: "AAAA-MM-DD HH:MM", convenio?, reagendar_de?}` | `201 AgendamentoResource`, `409` (conflito) ou `422` (fora da agenda) |
| `DELETE` | `/api/v1/agendamentos/{id}` | `auth:sanctum`, `tenant` | Path `{id}` pertencente ao paciente autenticado | `204 No Content` (marca como `cancelado`) ou `404` |

### 6.3. Interface de Linha de Comando (Artisan CLI)

- `php artisan lembretes:enfileirar` — Varredura periódica agendada a cada 10 minutos para despacho de lembretes ([ADR-006](./adrs/ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)).
- `php artisan relatorios:faltas {clinica} {--mes=AAAA-MM}` — Relatório tabular de atendimentos, faltas e percentual por profissional.
- `php artisan pacientes:criptografar` — Utilitário idempotente para criptografar `cpf`/`notas_clinicas` legados e popular `cpf_hash` ([ADR-013](./adrs/ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)).

---

## 7. Escalabilidade

- **Camada Web Stateless:** As instâncias `app` não guardam arquivos nem sessões em disco local. Sessões/cache residem no Redis ([ADR-012](./adrs/ADR-012-sessoes-web-e-cache-centralizados-em-redis.md)) e anexos no S3 com download direto por URL pré-assinada ([ADR-011](./adrs/ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md)), permitindo adicionar ou remover réplicas atrás do Load Balancer ([ADR-010](./adrs/ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)).
- **Desacoplamento de I/O Externo em Filas:** O envio de mensagens para APIs de terceiros (Meta e Twilio) ocorre fora do ciclo HTTP e fora do agendador, em workers que podem ser escalados horizontalmente consumindo a fila `notificacoes` no Redis ([ADR-006](./adrs/ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)). A trava `Cache::add("lembretes:enfileirado:{$id}")` combinada com a verificação de `lembrete_enviado_em` evita duplicidade.
- **Evolução de Schema O(1):** Com o schema único `public` e `tenant_id` indexado ([ADR-014](./adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)), o tempo de execução de migrations em deploys independe do número de clínicas cadastradas.

---

## 8. Segurança

- **Isolamento Multi-Tenant e Testes Dedicados:** Aplicado via `IdentificarTenant`, `TenantContext` e `TenantScope` em todos os models de domínio, validado pela suíte automatizada `tests/Feature/Tenancy/` (`IsolamentoEntreClinicasTest` e `IdentificarTenantTest`) e reforçado por `Rule::exists(...)->where('tenant_id', $tenantId)` nas validações de escrita ([ADR-014](./adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Proteção de Dados Sensíveis (LGPD):** `pacientes.cpf` e `agendamentos.notas_clinicas` são gravados cifrados pela aplicação (`encrypted` cast com AES-256-CBC via `APP_KEY`), enquanto `cpf_hash` usa HMAC-SHA256 com chave distinta (`CPF_HASH_KEY`) e ambos os campos ficam ocultos em `$hidden` ([ADR-013](./adrs/ADR-013-criptografia-em-nivel-de-campo-e-hash-hmac-para-cpf.md)). `AgendamentoResource` jamais expõe `notas_clinicas` nem `cpf` na API.
- **Autenticação Segregada por Canal:** Sessões com cookies `http_only`, `same_site = lax`, regeneração de sessão no login e proteção CSRF para a equipe no painel; tokens Bearer opacos por dispositivo (`laravel/sanctum`) com senhas em bcrypt (`hashed`) para pacientes na API, garantindo que `destroy` e `reagendar_de` só alcancem agendamentos do próprio paciente autenticado (`$request->user()->agendamentos()`) ([ADR-009](./adrs/ADR-009-autenticacao-da-api-do-paciente-com-laravel-sanctum.md)).
- **Privacidade de Anexos:** Bucket S3 privado sem acesso público; upload restrito a extensões permitidas (`pdf,jpg,jpeg,png,txt`) até 10 MB e leitura mediada por URL assinada válida por apenas 10 minutos ([ADR-011](./adrs/ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md)).

---

## 9. Observabilidade

- **Rastreamento de Exceções (Sentry):** `App\Exceptions\Handler` envia todas as exceções não tratadas ao **Sentry** (`sentry/sentry-laravel` v4) com captura de breadcrumbs de logs, cache, queries SQL (com `sql_bindings` e `send_default_pii` desativados por padrão em `config/sentry.php`), jobs de fila e requisições HTTP de saída ([ADR-005](./adrs/ADR-005-monitoramento-de-excecoes-com-sentry.md)).
- **Logs Estruturados em Fluxo Padrão:** `LOG_CHANNEL=stderr` emite logs em formato compatível com coletores de contêineres, registrando eventos relevantes de negócio e integração (auditoria de alteração de status em `RegistrarMudancaDeStatus`, liberação para lista de espera em `AvisarListaEspera` e avisos `Log::warning` de falha/fallback entre WhatsApp e SMS em `CanalComFallback`).
- **Verificação de Saúde e Falhas de Fila:** Endpoint `GET /health` para sondagem do balanceador ([ADR-010](./adrs/ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)), healthchecks de prontidão nos contêineres (`/tmp/horalis-pronto`, `pg_isready`, `redis-cli ping`) e persistência de falhas definitivas de processamento assíncrono na tabela `failed_jobs` (`database-uuids`).

---

## 10. Riscos e Limitações Atuais

A inspeção do código no `HEAD` evidencia os seguintes riscos arquiteturais e técnicos vigentes:

1. **Desativação silenciosa do filtro multi-tenant fora do ciclo HTTP (`TenantScope`):** Em `app/Tenancy/TenantScope.php`, a cláusula `where('tenant_id', ...)` só é adicionada quando `TenantContext::ativo()` retorna `true`. Em comandos CLI, jobs de fila e listeners, o `TenantContext` não é ativado automaticamente; a segurança depende de cada desenvolvedor incluir `->where('tenant_id', ...)` manualmente (como ocorre hoje em `EnfileirarLembretes` e `AvisarListaEspera`). Qualquer novo job, comando ou uso de `DB::table()` que esqueça esse filtro vazará ou alterará registros de todas as clínicas.
2. **Condição de corrida (*race condition*) na marcação pelo painel web:** Diferentemente da API (`Api\V1\AgendamentoController::store`), que executa `DB::transaction` com `lockForUpdate()` no profissional, o controller do painel (`App\Http\Controllers\AgendamentoController::store`) verifica `$disponibilidade->conflita(...)` e chama `Agendamento::create(...)` sem transação nem bloqueio pessimista e sem restrição de sobreposição no PostgreSQL, permitindo agendamentos conflitantes em acessos concorrentes.
3. **Papéis de usuário sem aplicação de autorização (RBAC incompleto):** `App\Models\User` define os papéis `admin`, `recepcao` e `profissional` e o método `ehAdmin()`, mas não há Policies, Gates nem middlewares verificando permissões nas rotas. Na prática, qualquer usuário logado na clínica pode ler `notas_clinicas` cifradas de todos os agendamentos e executar todas as ações do painel.
4. **Ciclo de vida incompleto dos tokens Sanctum:** Embora a revogação imediata tenha motivado a adoção do Sanctum ([ADR-009](./adrs/ADR-009-autenticacao-da-api-do-paciente-com-laravel-sanctum.md)), `config/sanctum.php` mantém `'expiration' => null` (tokens sem validade temporal), `routes/api.php` não expõe endpoint de logout/revogação para o aplicativo e o painel não oferece ação para a clínica invalidar tokens de um paciente, além de `POST /api/v1/auth/token` compartilhar apenas o rate limit genérico de 60 req/min (`throttle:api`).
5. **Aviso da lista de espera restrito a log interno:** Quando um agendamento é cancelado, `App\Listeners\AvisarListaEspera` apenas grava `avisado_em = now()` no banco e emite `Log::info(...)`, sem acionar `CanalLembrete` (WhatsApp/SMS) para efetivamente avisar os pacientes que aguardam vaga.
6. **Dependência concentrada no Redis e ausência de rotação de chaves criptográficas:** O Redis concentra simultaneamente sessões web, cache/locks e filas (indisponibilidade afeta painel e lembretes ao mesmo tempo), e não há suporte a versionamento/rotação das chaves `APP_KEY` e `CPF_HASH_KEY` sem janela de recriptografia total da tabela `pacientes` e `agendamentos`.
7. **Restrições de integridade no schema unificado e busca por substring sem índice textual:** A migration `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` adicionou `tenant_id` como `nullable()` nas tabelas legadas sem migration posterior impondo `NOT NULL`; `users.email` possui constraint `UNIQUE` global (impedindo que um mesmo e-mail profissional tenha conta em duas clínicas); e a busca `where('nome', 'ilike', '%termo%')` em `PacienteController` não conta com índice GIN/trigram (`pg_trgm`) caso tenants individuais cresçam muito além dos 30 mil pacientes avaliados em 2023.
