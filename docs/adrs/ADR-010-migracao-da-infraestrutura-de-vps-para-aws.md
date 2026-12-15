# ADR-010: Migração da infraestrutura de VPS única para serviços gerenciados na AWS

- **Status:** Accepted
- **Date:** 2021-06-07

## Contexto e Problema

Desde o lançamento do MVP em 2019 até maio de 2021, toda a produção do Horalis operava em uma única VPS acumulando Nginx, PHP-FPM, PostgreSQL, Redis, worker supervisionado via Supervisor e agendador no `crontab` do sistema operacional, com deploy via script shell (`scripts/deploy.sh`) e limpeza manual periódica de dumps em disco (que chegou a 85% de ocupação em maio de 2020).

Entre maio e início de junho de 2021, a infraestrutura foi migrada para a AWS, passando a utilizar PostgreSQL gerenciado (Amazon RDS), Redis gerenciado (Amazon ElastiCache), balanceador de carga (Load Balancer) à frente das instâncias da aplicação, contêiner dedicado de worker, agendador isolado em contêiner próprio (`php artisan schedule:work`) e endpoint HTTP de verificação de saúde (`GET /health`). No canal `#arquitetura`, a decisão aparece apenas após concluída em `2021-06-07` (*"a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30"*).

- **Needs Input:** O gatilho exato que deflagrou a migração no segundo trimestre de 2021 (ex.: limite de capacidade vertical da VPS, indisponibilidade, requisito contratual de SLA ou preparo para crescimento comercial), bem como a análise de custos e o serviço específico de computação/orquestração de contêineres adotado na AWS (ex.: ECS, EKS ou EC2), não constam nas fontes.

## Fatores de Decisão

- Superar as limitações operacionais da VPS única (contenção de recursos no banco à tarde, gestão manual de disco/backups e ponto único de falha).
- Habilitar escalonamento horizontal da camada de aplicação atrás de um balanceador de carga e delegar a persistência crítica (PostgreSQL e Redis) a serviços gerenciados.
- **Needs Input:** Requisitos formais de disponibilidade, orçamento de infraestrutura e critérios de seleção de provedor de nuvem discutidos antes da migração.

## Opções Consideradas

- **Infraestrutura em nuvem na AWS com serviços gerenciados (RDS e ElastiCache), balanceador de carga e processos conteinerizados separados (`app`, `worker`, `scheduler`):** Desacoplamento entre camada computacional e estado gerenciado.
- **Permanência em VPS única:** Modelo inicial documentado em `docs/ARQUITETURA.md` (2019), descartado e desligado em `2021-06-30`.
- **Needs Input:** Não há registro nas fontes sobre se outros provedores de nuvem (como GCP, Azure ou DigitalOcean Managed Databases) ou arquiteturas intermediárias foram avaliados.

## Decisão

Migrar o ambiente de produção da VPS única para a **AWS**, adotando **Amazon RDS** para o PostgreSQL, **Amazon ElastiCache** para o Redis, **Load Balancer** diante das instâncias web (configurando `TrustProxies`, logs em `stderr` e `GET /health`), além de separar o agendador em contêiner dedicado (`schedule:work`) e remover os scripts legados de deploy, `crontab` e Supervisor da VPS.

## Consequências

### Positivas

- Eliminou a administração manual de banco de dados, backups em disco local e processos via Supervisor/cron de máquina única, além de permitir escalar a aplicação para múltiplas instâncias atrás do balanceador em agosto de 2021.
- Forneceu a fundação gerenciada (IAM, ElastiCache e S3) utilizada logo em seguida para externalizar anexos e sessões web (ver [ADR-011](./ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md) e [ADR-012](./ADR-012-sessoes-web-e-cache-centralizados-em-redis.md)).

### Negativas

- Elevou o custo fixo mensal de infraestrutura (especialmente no RDS sob o modelo antigo de centenas de schemas, observado posteriormente em 2022–2023) e exigiu contratação de profissional dedicado a infraestrutura (Thiago Fonseca).
- Expôs imediatamente pressupostos stateful remanescentes do código de 2019 (anexos e sessões em disco local) assim que a segunda instância da aplicação foi colocada no balanceador em `2021-08-10`.

## Evidências e Referências

- **Commits:**
  - `48fa4b5607e100d644f0786655fdc05b77d9d986` (`2019-06-25` — scripts originais de deploy e cron da VPS)
  - `69b2887b6af87ae28086a233c1d35914f7a477fa` (`2021-05-11` — ajuste de `TrustProxies` e `LOG_CHANNEL=stderr` para rodar atrás de load balancer)
  - `cad4e262aea79e3908d6ed40c086e6c8707fd116` (`2021-06-08` — remoção de `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`)
  - `d93c79ba68e899bda630e253308c6f2448b2a726` (`2021-06-15` — isolamento do `scheduler` com `schedule:work` em contêiner próprio)
  - `3f8c39d61acd6ac387c10c0d28264dcbf4065c29` (`2021-06-22` — criação da rota `/health` para health check do balanceador)
- **Arquivos no repositório:**
  - `app/Http/Middleware/TrustProxies.php`
  - `docker-compose.yml`
  - `routes/web.php`
  - `scripts/deploy.sh`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2020-05-06`, `2021-06-07`, `2021-08-10`)
  - `docs/ARQUITETURA.md`
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/LEIA-ME.md`
