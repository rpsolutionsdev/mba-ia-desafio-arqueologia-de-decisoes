# ADR-012: Sessões web e cache centralizados em Redis

- **Status:** Accepted
- **Date:** 2021-08-17
- **Depends on:**
  - [ADR-006: Processamento assíncrono com filas em Redis e worker dedicado](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)
  - [ADR-010: Migração da infraestrutura de VPS única para serviços gerenciados na AWS](./ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)
- **Relates to:** [ADR-011: Armazenamento de anexos em Amazon S3 com URLs pré-assinadas](./ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md)

## Contexto e Problema

No mesmo incidente de `2021-08-10` em que a segunda instância da aplicação foi colocada atrás do balanceador de carga na AWS (ver [ADR-010](./ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md) e [ADR-011](./ADR-011-armazenamento-de-anexos-em-s3-com-urls-pre-assinadas.md)), recepcionistas e profissionais começaram a ser desconectados aleatoriamente do painel web durante a navegação.

A causa raiz era que o painel ainda utilizava o driver padrão de sessão e cache em arquivo local (`SESSION_DRIVER=file` e `CACHE_DRIVER=file`), herdado da fase de VPS única de 2019: sempre que o balanceador encaminhava uma requisição subsequente para a instância vizinha, o arquivo de sessão não existia localmente e o usuário perdia a autenticação.

## Fatores de Decisão

- Compartilhar o estado de sessão HTTP e chaves de cache/locks entre múltiplas instâncias da aplicação sem depender de afinidade de sessão no balanceador.
- Reaproveitar infraestrutura gerenciada já disponível e paga em produção (Amazon ElastiCache para Redis, proveniente das [ADR-006](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md) e [ADR-010](./ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)).
- Baixa latência de leitura/escrita em todas as requisições autenticadas do painel Blade.

## Opções Consideradas

- **Armazenamento centralizado em Redis (`SESSION_DRIVER=redis` e `CACHE_DRIVER=redis`):** Uso da instância Redis já existente no ElastiCache para manter sessões de usuários e cache compartilhado (em database lógico dedicado para cache).
- **Driver em arquivo local (`file`):** Modelo inicial de 2019, descartado por impedir balanceamento de carga entre múltiplas instâncias.
- **Needs Input:** Não consta nas fontes se alternativas como persistência de sessões no PostgreSQL (`database`), cookies criptografados stateless (`cookie`) ou *sticky sessions* no Load Balancer chegaram a ser cogitadas.

## Decisão

Alterar os drivers padrão de **sessão (`config/session.php`)** e de **cache (`config/cache.php`)** da aplicação de `file` para **`redis`**, reutilizando o cluster Redis existente no Amazon ElastiCache (e o contêiner `redis` no ambiente local).

## Consequências

### Positivas

- Viabilizou o funcionamento estável de múltiplas instâncias concorrentes da aplicação atrás do balanceador a partir de `2021-08-18`, eliminando logouts inesperados no painel.
- Garantiu que travas distribuídas baseadas em `Cache::add` (como a prevenção de duplo enfileiramento em `EnfileirarLembretes`) funcionassem de maneira global e consistente entre contêineres distintos (`app`, `scheduler` e `worker`), sem provisionar nenhum serviço novo.

### Negativas

- Aumentou a criticidade operacional do Redis: uma indisponibilidade do ElastiCache passa a derrubar simultaneamente a autenticação das sessões ativas do painel web, o cache e o processamento de filas, exigindo dimensionamento adequado de memória e política de expiração.

## Evidências e Referências

- **Commits:**
  - `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (`2021-08-17` — migração dos drivers padrão de `session` e `cache` para `redis`)
- **Arquivos no repositório:**
  - `config/session.php`
  - `config/cache.php`
  - `config/database.php`
  - `.env.example`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2021-08-10` a `2021-08-18`)
  - `docs/ARQUITETURA.md`
  - `docs/postmortems/2022-04-12-deploy-travado.md`
