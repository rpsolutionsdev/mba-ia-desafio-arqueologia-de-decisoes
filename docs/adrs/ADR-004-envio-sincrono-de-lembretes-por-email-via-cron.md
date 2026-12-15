# ADR-004: Envio síncrono de lembretes por e-mail via tarefa agendada no cron

- **Status:** Superseded
- **Date:** 2019-06-04
- **Superseded by:** [ADR-006: Processamento assíncrono com filas em Redis e worker dedicado](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)

## Contexto e Problema

O escopo do MVP firmado com as três clínicas parceiras em abril de 2019 exigia o envio automático de lembretes de consulta por e-mail aos pacientes com até 24 horas de antecedência.

Com apenas três clínicas no lançamento e hospedagem concentrada em uma única VPS usando o servidor SMTP do próprio provedor, a equipe precisava implementar a rotina periódica de varredura e disparo de lembretes sem adicionar infraestrutura extra antes do prazo de julho de 2019.

## Fatores de Decisão

- Volume inicial reduzido (apenas três clínicas parceiras no MVP, com execução total estimada em cerca de 20 segundos).
- Simplicidade operacional na VPS única, evitando processos residentes adicionais como brokers de fila e workers no lançamento.
- Cumprimento do prazo de entrega do MVP para julho de 2019.

## Opções Consideradas

- **Comando Artisan agendado no cron com envio SMTP síncrono no mesmo processo:** O cron do sistema aciona `schedule:run` a cada minuto, executando `lembretes:enviar` a cada 10 minutos para percorrer os schemas das clínicas, enviar cada e-mail sincronamente e gravar `lembrete_enviado_em`.
- **Needs Input:** Embora o CTO tenha observado em `2019-06-03` (*"por enquanto síncrono mesmo, são 3 clínicas"*), indicando ciência da alternativa assíncrona, as fontes de 2019 não detalham se alguma arquitetura específica de filas chegou a ser formalmente avaliada naquele momento.

## Decisão

Implementar o envio de lembretes de forma **síncrona dentro do comando agendado `php artisan lembretes:enviar`**, executado a cada 10 minutos pelo agendador do Laravel acionado via `crontab` na VPS, abrindo conexão SMTP direta durante a varredura e marcando a coluna `lembrete_enviado_em` após cada envio.

## Consequências

### Positivas

- Entregou a funcionalidade de lembretes a tempo para o MVP sem exigir serviços adicionais de infraestrutura além do cron do sistema operacional e do SMTP da VPS.
- Operou adequadamente na escala inicial (tempo de execução em torno de 20 segundos para três clínicas).

### Negativas

- O tempo total de execução acoplou-se linearmente ao número de agendamentos e à latência do servidor SMTP (uma conexão síncrona por envio).
- Em fevereiro de 2020, com o crescimento da base e lentidão vespertina do SMTP da VPS, uma execução de `lembretes:enviar` levou 14 minutos — ultrapassando a janela de 10 minutos do agendador. A sobreposição de duas execuções concorrentes fez pacientes receberem lembretes duplicados e triplicados, motivando a substituição por filas assíncronas em Redis (ver [ADR-006](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)).

## Evidências e Referências

- **Commits:**
  - `2187466d07265a1f018c23af82235832e0d99297` (`2019-06-04` — criação do comando `EnviarLembretes`, mailable `LembreteConsulta` e agendamento a cada 10 minutos)
  - `48fa4b5607e100d644f0786655fdc05b77d9d986` (`2019-06-25` — inclusão de `scripts/crontab` para execução do `schedule:run` na VPS)
  - `d79772dcc23b7b2158cfb6e051cba7285b812311` (`2020-02-17` — substituição de `EnviarLembretes` por `EnfileirarLembretes`)
- **Arquivos no repositório:**
  - `app/Console/Commands/EnviarLembretes.php`
  - `app/Console/Kernel.php`
  - `app/Mail/LembreteConsulta.php`
  - `scripts/crontab`
- **Rastros consultados:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md`
  - `contexto/slack/arquitetura.md` (`2019-06-03`, `2020-02-11`)
  - `docs/ARQUITETURA.md`
