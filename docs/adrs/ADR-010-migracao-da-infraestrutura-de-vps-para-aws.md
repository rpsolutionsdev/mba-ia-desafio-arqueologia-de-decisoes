# ADR-010: Migração da infraestrutura de VPS única para serviços gerenciados na AWS

- **Status:** Accepted
- **Date:** 2021-06-07

## Contexto e Problema

Desde o lançamento do MVP em 2019 até maio de 2021, toda a produção do Horalis operava em uma única VPS acumulando Nginx, PHP-FPM, PostgreSQL, Redis, worker supervisionado via Supervisor (`scripts/supervisor/horalis-worker.conf`) e agendador no `crontab` do sistema operacional (`scripts/crontab`), com deploy via script SSH (`scripts/deploy.sh`).

Entre maio e junho de 2021, a produção foi migrada para a AWS, passando a utilizar PostgreSQL gerenciado (Amazon RDS), Redis gerenciado (Amazon ElastiCache), balanceador de carga (Load Balancer) à frente da aplicação (`TrustProxies`, `LOG_CHANNEL=stderr` e `GET /health`), worker em contêiner e agendador isolado em contêiner próprio (`php artisan schedule:work`). O único rastro contemporâneo da decisão é o aviso publicado em `2021-06-07` no `#arquitetura`, que registra apenas o término da migração (*"e pra registrar aqui: a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30"*), sem qualquer discussão prévia sobre motivação, alternativas ou trade-offs.

- **Needs Input:** Falta saber qual problema concreto, incidente ou objetivo de negócio deflagrou a saída da VPS no segundo trimestre de 2021, quando e por quem a decisão foi discutida antes da execução, e qual serviço específico de computação/orquestração na AWS (ex.: ECS, EKS ou EC2) passou a executar os contêineres `app`, `worker` e `scheduler`.

## Fatores de Decisão

- **Needs Input:** Os fatores que motivaram a migração para a AWS não constam nas fontes, já que o aviso de `2021-06-07` no `#arquitetura` só informa que ela foi concluída. Falta saber o que pesou para abandonar a VPS única (por exemplo, se houve saturação/contenção de recursos, preocupação com disponibilidade e ponto único de falha, plano de escalonamento horizontal ou requisito comercial/contratual).
- **Needs Input:** Falta saber quais critérios técnicos, operacionais, de SLA e de orçamento orientaram a escolha da AWS e de serviços gerenciados (RDS e ElastiCache).

## Opções Consideradas

- **Infraestrutura na AWS com serviços gerenciados (RDS e ElastiCache), balanceador de carga e processos separados (`app`, `worker`, `scheduler`):** Opção efetivamente implantada até junho de 2021, com desligamento da VPS antiga agendado para `2021-06-30`.
- **Needs Input:** Como não há registro da discussão que antecedeu a migração, falta saber quais alternativas foram avaliadas e por que foram descartadas (por exemplo, permanecer na VPS ou fazer upgrade vertical, adicionar máquinas no mesmo provedor, avaliar outros provedores como GCP, Azure ou DigitalOcean, ou migrar apenas parte dos serviços).

## Decisão

Migrar o ambiente de produção da VPS única para a **AWS**, adotando **Amazon RDS** para o PostgreSQL, **Amazon ElastiCache** para o Redis e **Load Balancer** diante das instâncias web (configurando `TrustProxies`, `LOG_CHANNEL=stderr` e `GET /health`), além de separar o agendador em contêiner dedicado (`php artisan schedule:work`) e remover os scripts legados de deploy, `crontab` e Supervisor da VPS.

- **Needs Input:** Falta saber a justificativa comparativa para a escolha da AWS e dos serviços selecionados, bem como a arquitetura exata de execução dos contêineres e da pipeline de deploy que substituiu `scripts/deploy.sh`.

## Consequências

### Positivas

- Substituiu a operação por SSH, `crontab` e Supervisor em máquina única (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`) por banco e Redis gerenciados (RDS e ElastiCache) atrás de balanceador de carga, estrutura na qual uma segunda instância da aplicação pôde ser adicionada em agosto de 2021.
- Disponibilizou na AWS a base gerenciada (ElastiCache, IAM e S3) reutilizada em seguida para externalizar anexos e sessões web (ver [ADR-011](./ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md) e [ADR-012](./ADR-012-sessoes-web-e-cache-centralizados-em-redis.md)).

### Negativas

- Expôs imediatamente pressupostos stateful remanescentes do código de 2019 (anexos e sessões em disco local) assim que a segunda instância da aplicação foi colocada atrás do balanceador em `2021-08-10`, exigindo recuo temporário para uma instância até a entrega das [ADR-011](./ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md) e [ADR-012](./ADR-012-sessoes-web-e-cache-centralizados-em-redis.md).
- **Needs Input:** Falta saber qual foi o impacto financeiro da migração (variação de custo entre a VPS e a AWS) e se houve impacto em contratações ou carga operacional da equipe — em especial, se a migração para a AWS teve relação com a contratação de um profissional dedicado a infraestrutura (Thiago Fonseca, anunciado no mesmo `2021-06-07`, após o término da migração na sexta-feira anterior) ou se essa contratação ocorreu por motivo independente.

## Evidências e Referências

- **Commits:**
  - `48fa4b5607e100d644f0786655fdc05b77d9d986` (`2019-06-25` — scripts originais de deploy e cron da VPS)
  - `69b2887b6af87ae28086a233c1d35914f7a477fa` (`2021-05-11` — ajuste de `TrustProxies` e `LOG_CHANNEL=stderr` para rodar atrás de load balancer)
  - `cad4e262aea79e3908d6ed40c086e6c8707fd116` (`2021-06-08` — remoção de `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`)
  - `d93c79ba68e899bda630e253308c6f2448b2a726` (`2021-06-15` — isolamento do `scheduler` com `schedule:work` em contêiner próprio)
  - `3f8c39d61acd6ac387c10c0d28264dcbf4065c29` (`2021-06-22` — criação da rota `/health` para health check do balanceador)
- **Arquivos no repositório:**
  - `app/Http/Middleware/TrustProxies.php`
  - `.env.example`
  - `docker-compose.yml`
  - `routes/web.php`
  - `scripts/deploy.sh`
  - `scripts/crontab`
  - `scripts/supervisor/horalis-worker.conf`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2021-06-07`, `2021-08-10`)
  - `docs/ARQUITETURA.md`
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/LEIA-ME.md`
