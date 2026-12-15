# ADR-005: Monitoramento de exceções com Sentry

- **Status:** Accepted
- **Date:** 2019-09-10

## Contexto e Problema

Após a entrada em produção do MVP em julho de 2019, os logs da aplicação eram gravados apenas localmente no servidor (migrados para rotação diária em `2019-08-20`, commit `abd9fdd7917de0ea5ec16cd823e33fa7578395af`). Em `2019-09-10`, o CTO integrou o SDK oficial do Sentry ao tratamento global de exceções do Laravel (`2bc64ae064287f55df5d36950b667cfa4c472758`).

Não há mensagens nos canais exportados do Slack nem atas referentes a setembro de 2019 explicando o evento disparador dessa adoção.

- **Needs Input:** O problema imediato ou incidente que motivou a introdução de rastreamento externo de erros em setembro de 2019, bem como os requisitos de observabilidade, privacidade (tratamento de PII/LGPD nos payloads) e custo considerados na época, não estão registrados nas fontes.

## Fatores de Decisão

- Necessidade de visibilidade centralizada e alertas automáticos sobre exceções não tratadas em produção, sem depender de inspeção manual de arquivos de log na VPS.
- **Needs Input:** Critérios financeiros, operacionais ou de integração utilizados na seleção da plataforma de monitoramento de erros.

## Opções Consideradas

- **Sentry (`sentry/sentry-laravel`):** Captura automática de exceções não tratadas via `App\Exceptions\Handler` com enriquecimento de contexto (breadcrumbs de logs, queries SQL e jobs de fila).
- **Needs Input:** Não há registro nas fontes sobre quais ferramentas alternativas (como Bugsnag, Rollbar, New Relic, Flare ou manutenção exclusiva de logs locais) foram consideradas antes da escolha do Sentry.

## Decisão

Integrar o **Sentry** à aplicação Laravel por meio do pacote `sentry/sentry-laravel`, reportando exceções não tratadas no `App\Exceptions\Handler` com envio configurável por ambiente via `SENTRY_LARAVEL_DSN` e coleta de breadcrumbs operacionais (logs, queries SQL — posteriormente com `sql_bindings` desativado por padrão na atualização para a v4 — e jobs de fila).

- **Needs Input:** A razão pela qual o Sentry prevaleceu sobre outros serviços de monitoramento de erros permanece sem documentação nos rastros.

## Consequências

### Positivas

- Provou valor crítico em incidentes reais: no deploy travado de `2022-04-12`, o Sentry detectou e agrupou em dois minutos as exceções `Undefined column: convenio`, permitindo diagnóstico imediato da causa raiz e confirmação do encerramento dos erros HTTP 500 após o término das migrations.
- Manteve-se como ferramenta oficial de rastreamento de erros até o estado atual do sistema, sendo atualizada para a versão 4 do SDK em `2024-09-24` com `send_default_pii` e `sql_bindings` desabilitados por padrão.

### Negativas

- Introduziu dependência de um serviço SaaS externo para visibilidade de falhas de aplicação.
- Na configuração inicial de 2019 (`2bc64ae064287f55df5d36950b667cfa4c472758`), `sql_bindings` foi habilitado como `true`, o que criava risco potencial de envio de parâmetros sensíveis em breadcrumbs até a revisão posterior das configurações padrão do SDK.

## Evidências e Referências

- **Commits:**
  - `2bc64ae064287f55df5d36950b667cfa4c472758` (`2019-09-10` — instalação do `sentry/sentry-laravel`, `config/sentry.php` e integração no `Handler`)
  - `4e03756aaef1151205a80cb854ceeb0b8fbffeeb` (`2024-09-24` — atualização para `sentry/sentry-laravel` v4 e revisão de `config/sentry.php`)
- **Arquivos no repositório:**
  - `config/sentry.php`
  - `app/Exceptions/Handler.php`
  - `composer.json`
  - `.env.example`
- **Rastros consultados:**
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/slack/arquitetura.md` (`2022-04-12`, `2022-06-27`)
  - `contexto/LEIA-ME.md`
