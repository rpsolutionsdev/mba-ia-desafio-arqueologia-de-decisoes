# ADR-015: WhatsApp Cloud API como canal principal de lembretes com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Amends:** [ADR-007: Abstração de canais de lembrete e adoção de SMS via Twilio](./ADR-007-abstracao-de-canais-de-lembrete-e-adocao-de-sms-via-twilio.md)

## Contexto e Problema

Embora a mudança de e-mail para SMS via Twilio em 2020 (ver [ADR-007](./ADR-007-abstracao-de-canais-de-lembrete-e-adocao-de-sms-via-twilio.md)) tenha reduzido inicialmente o problema de comunicação, em 2023 o SMS apresentava custo unitário elevado e leitura inferior ao WhatsApp, mantendo uma taxa média de faltas de 18% nas clínicas avaliadas.

Entre julho e agosto de 2023, um piloto com 40 clínicas utilizando lembretes via WhatsApp derrubou a taxa de faltas de **18% para 11%**. Para expandir o modelo a toda a base em setembro de 2023, era necessário definir: (a) como integrar com a plataforma oficial do WhatsApp sem intermediários desnecessários; e (b) como garantir a entrega para pacientes que não deram opt-in (`aceita_whatsapp`) ou quando o envio pelo WhatsApp falhar.

## Fatores de Decisão

- Redução comprovada de faltas (queda de 18% para 11% no piloto) e menor custo relativo frente ao uso exclusivo de SMS.
- Evitar sobretaxa por mensagem cobrada por intermediários (BSPs) e evitar compartilhamento de dados pessoais de pacientes com mais um terceiro.
- Respeito ao consentimento explícito do paciente (`aceita_whatsapp`) e alta resiliência de entrega caso o canal primário esteja indisponível ou não autorizado.
- Preservação do contrato `CanalLembrete` consumido pelo job `EnviarLembreteAgendamento`.

## Opções Consideradas

- **Integração HTTP direta com a WhatsApp Cloud API da Meta como canal primário combinada com cadeia de fallback automático para SMS via Twilio (`CanalComFallback`):** Envio por template aprovado diretamente na Graph API da Meta para pacientes com `aceita_whatsapp = true`, caindo transparentemente para `SmsTwilio` na ausência de opt-in ou em caso de exceção HTTP.
- **Integração com WhatsApp via provedores intermediários (BSPs — Business Solution Providers):** Dois BSPs foram avaliados pela equipe.
- **Permanecer exclusivamente com SMS via Twilio:** Manter o desenho original de canal único de 2020.

## Decisão

Emendar a arquitetura de canais de lembrete da [ADR-007](./ADR-007-abstracao-de-canais-de-lembrete-e-adocao-de-sms-via-twilio.md) estendendo a interface `CanalLembrete` com verificação de elegibilidade (`aceita(Paciente)`), implementando a integração direta com a **WhatsApp Cloud API da Meta (`WhatsAppCloud`)** como canal principal e compondo os canais através de `FabricaDeCanais` e `CanalComFallback` (`['whatsapp', 'sms']`), mantendo o **SMS via Twilio (`SmsTwilio`)** ativo como fallback automático e removendo definitivamente o legado de lembretes por e-mail.

### Prós e Contras das Opções

#### WhatsApp Cloud API direta + fallback automático para SMS (Twilio)

- **Prós:** Maior leitura pelos pacientes e queda expressiva nas faltas; ausência de margem adicional de BSP por mensagem; menos um operador externo processando dados de pacientes; continuidade garantida pelo SMS para pacientes sem opt-in ou durante falhas na API da Meta, sem modificar a lógica central do job.
- **Contras:** Exige gestão direta de templates aprovados no gerenciador da Meta e manutenção simultânea de credenciais e contratos com dois provedores externos (Meta e Twilio).

#### WhatsApp via intermediários (BSPs)

- **Prós:** Camada comercial intermediária de suporte à conta WhatsApp.
- **Contras:** Descartada após avaliação de dois BSPs por cobrarem taxa adicional por mensagem sobre a tarifa da Meta e introduzirem mais um intermediário armazenando dados de pacientes, enquanto a chamada HTTP direta à Cloud API mostrou-se simples.

#### Permanecer exclusivamente no SMS

- **Prós:** Apenas uma integração externa para manter.
- **Contras:** Custo elevado por mensagem e menor engajamento dos pacientes (18% de faltas contra 11% com WhatsApp).

## Consequências

### Positivas

- Reutilizou o contrato `CanalLembrete` criado em 2020 praticamente sem alterar `EnviarLembreteAgendamento`, confirmando na prática o benefício do desacoplamento previsto três anos antes.
- Permitiu remover código e infraestrutura obsoletos de e-mail (`EmailCanal.php` em dezembro de 2023 e o serviço `mailhog` do `docker-compose.yml` em junho de 2024).

### Negativas

- Em cenários em que o paciente aceita WhatsApp, a chamada à Meta falha por timeout (até 10s) e o fallback aciona o Twilio em seguida (até +10s), a latência total de execução de um único job aumenta, exigindo que o timeout do job (30s) comporte ambas as tentativas encadeadas.

## Evidências e Referências

- **Commits:**
  - `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (`2023-09-05` — implementação de `WhatsAppCloud` consumindo `graph.facebook.com`)
  - `e1dc55ffc4ed867224f84cf2c1d29d423871706f` (`2023-09-06` — coluna e opt-in `aceita_whatsapp` no cadastro de pacientes)
  - `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (`2023-09-12` — `CanalComFallback`, `FabricaDeCanais` e cadeia `['whatsapp', 'sms']`)
  - `0e38e8f2ddfe90b42f1230dd6fed3175a4699a93` (`2023-09-19` — testes unitários e de feature do fallback entre canais)
  - `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (`2023-12-05` — remoção definitiva de `EmailCanal.php`)
  - `9ca4b390d4fa54ec7d4b3d8eeb252802657e6fd9` (`2024-06-11` — remoção do `mailhog` do `docker-compose.yml`)
- **Arquivos no repositório:**
  - `app/Lembretes/Canais/WhatsAppCloud.php`
  - `app/Lembretes/CanalComFallback.php`
  - `app/Lembretes/FabricaDeCanais.php`
  - `app/Lembretes/CanalLembrete.php`
  - `config/lembretes.php`
- **Rastros consultados:**
  - `contexto/slack/geral.md` (`2023-09-12`)
