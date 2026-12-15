# ADR-006: Processamento assíncrono com filas em Redis e worker dedicado

- **Status:** Accepted
- **Date:** 2020-02-12
- **Supersedes:** [ADR-004: Envio síncrono de lembretes por e-mail via tarefa agendada no cron](./ADR-004-envio-sincrono-de-lembretes-por-email-via-cron.md)

## Contexto e Problema

Em `2020-02-11`, clínicas clientes (como a Clínica Movimento) reportaram que pacientes estavam recebendo o mesmo lembrete de consulta duas ou três vezes. A investigação nos logs mostrou que o comando síncrono `lembretes:enviar` (ver [ADR-004](./ADR-004-envio-sincrono-de-lembretes-por-email-via-cron.md)) havia levado 14 minutos para concluir às 18h devido ao crescimento do número de clínicas e à lentidão vespertina do SMTP da VPS. Como o agendador disparava o comando a cada 10 minutos, uma nova execução iniciava antes do término da anterior e selecionava os mesmos agendamentos ainda sem `lembrete_enviado_em` preenchido.

Adicionar apenas `withoutOverlapping()` no agendador impediria a concorrência, mas faria execuções subsequentes serem puladas, atrasando os lembretes. Era preciso desacoplar a seleção dos agendamentos do envio efetivo por meio de processamento assíncrono em fila.

## Fatores de Decisão

- Eliminar o envio duplicado de lembretes e reduzir o tempo de execução do comando agendado para poucos segundos.
- Evitar sobrecarga adicional de polling e locks no PostgreSQL, que já operava com recursos limitados na VPS nos horários de pico.
- Compatibilidade imediata com a infraestrutura vigente em fevereiro de 2020 (VPS fora da AWS).
- Compatibilidade com o modelo multi-tenant vigente à época (um schema por clínica).

## Opções Consideradas

- **Fila em Redis com worker dedicado em processo/contêiner separado:** Comando agendado apenas identifica agendamentos elegíveis e despacha jobs na fila `notificacoes` no Redis, consumidos por um worker supervisionado.
- **Fila com driver `database` no PostgreSQL:** Persistência de jobs em tabela `jobs` no próprio banco relacional existente.
- **Amazon SQS:** Serviço gerenciado de filas da AWS.

## Decisão

Adotar o **Redis** como broker de filas do Laravel (`QUEUE_CONNECTION=redis`), processado por um **worker dedicado** em contêiner separado (`queue:work redis --queue=notificacoes,default`). O comando agendado foi substituído por `lembretes:enfileirar` (com `withoutOverlapping()` e trava atômica no cache por agendamento para evitar duplo despacho), que despacha um job `EnviarLembreteAgendamento` na fila dedicada `notificacoes` para cada lembrete pendente.

### Prós e Contras das Opções

#### Fila em Redis com worker dedicado

- **Prós:** Leve em memória, sem polling nem contenção de locks no PostgreSQL; independência dos schemas multi-tenant do banco; suporte nativo no Laravel; separação entre filas (`notificacoes` e `default`).
- **Contras:** Passou a exigir operação e monitoramento de mais dois processos na infraestrutura (serviço Redis e worker supervisionado).

#### Fila com driver `database` no PostgreSQL

- **Prós:** Não exigiria subir novo serviço na infraestrutura, exigindo apenas migration da tabela `jobs`.
- **Contras:** Polling contínuo e locks na tabela `jobs` agravariam a carga no PostgreSQL à tarde; ambiguidade arquitetural sobre em qual schema (`public` vs schemas de clínica) a tabela deveria residir.

#### Amazon SQS

- **Prós:** Fila totalmente gerenciada sem manutenção de broker próprio.
- **Contras:** O sistema ainda não operava na AWS em fevereiro de 2020, sendo descartada a abertura e gestão de conta AWS exclusivamente para filas.

## Consequências

### Positivas

- O tempo de execução do comando agendado caiu de 14 minutos para cerca de **3 segundos**, eliminando as reclamações de lembretes duplicados.
- Durante o incidente de deploy de `2022-04-12`, os jobs que falharam ficaram preservados no Redis e na tabela `failed_jobs`, permitindo reprocessamento via `queue:retry`.
- A presença do Redis na arquitetura viabilizou posteriormente a centralização de sessões web e cache sem introduzir nova tecnologia (ver [ADR-012](./ADR-012-sessoes-web-e-cache-centralizados-em-redis.md)).

### Negativas

- Introduziu a necessidade de coordenar timeouts entre o job, o worker (`--timeout`) e o `retry_after` da conexão Redis — cujo desalinhamento inicial causou reprocessamentos indevidos durante instabilidade do provedor de SMS em março de 2024.
- Exigiu cuidados operacionais em deploys com alterações de banco (como pausar ou reiniciar workers).

## Evidências e Referências

- **Commits:**
  - `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (`2020-02-12` — inclusão de `redis`, `worker` no `docker-compose.yml` e configuração do Supervisor)
  - `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (`2020-02-13` — criação do job `EnviarLembreteAgendamento` na fila `notificacoes` e `predis/predis`)
  - `d79772dcc23b7b2158cfb6e051cba7285b812311` (`2020-02-17` — substituição de `lembretes:enviar` por `lembretes:enfileirar` com `withoutOverlapping()`)
  - `62520257bc81ca9a0e1ce1ebe6a8859f8ea328b5` (`2020-02-19` — migration da tabela `failed_jobs`)
  - `8142e75d0b2ee1555c2af49408d22b04ab9c85ae` (`2020-02-27` — lock atômico por agendamento antes de despachar para a fila)
- **Arquivos no repositório:**
  - `config/queue.php`
  - `docker-compose.yml`
  - `app/Jobs/EnviarLembreteAgendamento.php`
  - `app/Console/Commands/EnfileirarLembretes.php`
  - `app/Console/Kernel.php`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2020-02-11` a `2020-02-18`, `2024-03-12`)
  - `docs/postmortems/2022-04-12-deploy-travado.md`
