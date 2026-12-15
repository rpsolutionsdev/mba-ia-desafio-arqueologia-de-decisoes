# ADR-007: Abstração de canais de lembrete e adoção de SMS via Twilio

- **Status:** Accepted
- **Date:** 2020-03-10
- **Amended by:** [ADR-016: WhatsApp Cloud API como canal principal de lembretes com fallback para SMS](./ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)
- **Depends on:** [ADR-006: Processamento assíncrono com filas em Redis e worker dedicado](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)

## Contexto e Problema

Em março de 2020, entrevistas com seis clínicas clientes revelaram baixa efetividade dos lembretes enviados por e-mail: os pacientes raramente abriam as mensagens, e a taxa de faltas (no-show) na Odonto Vila Mariana havia subido para 22% em fevereiro de 2020. As clínicas solicitavam envio por SMS e, futuramente, por WhatsApp.

Ao mesmo tempo em que era urgente migrar os disparos do job assíncrono (ver [ADR-006](./ADR-006-processamento-assincrono-com-filas-em-redis-e-worker.md)) para um canal efetivamente lido no celular do paciente, a equipe sabia que a integração oficial com WhatsApp era burocrática naquele momento, mas inevitável no médio prazo.

## Fatores de Decisão

- Reduzir rapidamente a taxa de faltas nas consultas com um canal de alta entrega e leitura em celulares.
- Evitar acoplamento direto do job `EnviarLembreteAgendamento` a um provedor específico de mensageria, preparando o código para futura adoção do WhatsApp.
- Rapidez de integração com API simples e disponibilidade de numeração brasileira.

## Opções Consideradas

- **Interface `CanalLembrete` com implementação de SMS via Twilio (canal ativo global por configuração):** Desacoplar o envio por trás de um contrato de domínio e adotar o Twilio como provedor de SMS.
- **Permanecer apenas em e-mail com múltiplos lembretes (24h e 2h antes da consulta):** Ajustar texto e frequência sem mudar de canal.
- **Adotar API oficial do WhatsApp imediatamente em março de 2020:** Partir direto para o canal mais pedido pelas clínicas.
- **Needs Input:** Não há registro nas fontes se outros provedores de SMS além do Twilio (como Zenvia, AWS SNS ou Vonage) foram cotados ou avaliados tecnicamente antes da contratação.

## Decisão

Introduzir a interface `App\Lembretes\CanalLembrete` injetada via container de dependências do Laravel no job `EnviarLembreteAgendamento` e adotar o **SMS via API REST do Twilio (`SmsTwilio`)** como canal ativo de produção (configurado globalmente via `.env`, acompanhado posteriormente por um `LogCanal` para ambiente de desenvolvimento).

### Prós e Contras das Opções

#### Interface `CanalLembrete` + SMS via Twilio

- **Prós:** Implantação rápida (em produção nas parceiras seis dias após a decisão); cobertura imediata de qualquer celular sem depender de abertura de e-mail; isolamento de provedor que facilitaria adicionar novos canais.
- **Contras:** Custo variável por mensagem SMS enviada; necessidade de higienização e padronização E.164 de telefones (`App\Lembretes\Telefone`).

#### Permanecer apenas em e-mail com múltiplos disparos

- **Prós:** Custo marginal nulo e zero integração externa nova.
- **Contras:** Descartada porque o problema diagnosticado pelas clínicas era a não abertura de e-mails pelos pacientes, e não o horário do lembrete.

#### WhatsApp oficial imediato em 2020

- **Prós:** Maior engajamento dos pacientes.
- **Contras:** Descartada para entrega imediata devido à burocracia de aprovação da API oficial do WhatsApp em 2020.

## Consequências

### Positivas

- Viabilizou a substituição imediata do e-mail por SMS em março de 2020 com impacto mínimo no pipeline de filas.
- Em setembro de 2023, a abstração `CanalLembrete` comprovou seu valor arquitetural: a entrada do WhatsApp Cloud API com fallback automático para SMS (`CanalComFallback`) foi implementada sem alterar a estrutura do job `EnviarLembreteAgendamento` (emenda registrada na [ADR-016](./ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).

### Negativas

- Custo recorrente por SMS enviado e taxa residual de faltas ainda relevante (18% medida no piloto de 2023), o que levou posteriormente o SMS a passar de canal único para canal de fallback do WhatsApp ([ADR-016](./ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
- Dependência de chamadas HTTP síncronas à API externa do Twilio dentro do worker, exigindo calibração posterior de timeouts e retentativas.

## Evidências e Referências

- **Commits:**
  - `850b301b9730bc3157ab30506e9cbb5809d42bc2` (`2020-03-10` — criação da interface `CanalLembrete` e desacoplamento do `EnviarLembreteAgendamento`)
  - `8aad430050f5c92105c156df9f0f32b597241d66` (`2020-03-12` — implementação do canal `SmsTwilio` e `config/lembretes.php`)
  - `ecca671ee90ae556433cf8878f91fc705bf215a5` (`2020-03-16` — parametrização do canal ativo via variáveis de ambiente)
  - `8e6ba6a655f0624d0d4109ee85203d5f69375e22` (`2020-07-08` — adição de `LogCanal` para desenvolvimento local)
  - `13eb36774e1f25476f8b45adfcf1dde58c782a20` (`2020-09-09` — normalização E.164 em `App\Lembretes\Telefone`)
- **Arquivos no repositório:**
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/Canais/SmsTwilio.php`
  - `app/Lembretes/Canais/LogCanal.php`
  - `app/Lembretes/Telefone.php`
  - `config/lembretes.php`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2020-03-10` a `2020-03-16`)
  - `contexto/slack/geral.md` (`2023-09-12`)
