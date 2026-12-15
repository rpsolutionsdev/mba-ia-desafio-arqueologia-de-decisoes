# ADR-008: API REST versionada na URL para aplicativo do paciente

- **Status:** Accepted
- **Date:** 2021-02-17
- **Relates to:** [ADR-002: Arquitetura monolítica em Laravel com interface server-side em Blade](./ADR-002-arquitetura-monolitica-em-laravel-com-blade.md)

## Contexto e Problema

Em fevereiro de 2021, a Horalis definiu o escopo da primeira versão do aplicativo mobile do paciente (consulta de horários livres, marcação, listagem de agendamentos e cancelamento). Até então, o monólito Laravel atendia exclusivamente a equipe das clínicas via páginas HTML renderizadas em Blade (ver [ADR-002](./ADR-002-arquitetura-monolitica-em-laravel-com-blade.md)).

Como aplicativos distribuídos em lojas (App Store e Google Play) não permitem forçar atualização imediata nos aparelhos dos usuários — havendo pacientes que permanecem meses em versões antigas —, era fundamental expor uma interface HTTP cujo contrato público pudesse evoluir sem quebrar clientes instalados, além de decidir onde hospedar essa API. Embora o documento de arquitetura de julho de 2019 mencionasse em "Próximos passos" a ideia futura de uma API GraphQL, na discussão de fevereiro de 2021 a equipe partiu diretamente para uma API REST dentro do monólito.

## Fatores de Decisão

- Convivência segura com versões antigas do aplicativo mobile instaladas nos dispositivos dos pacientes.
- Simplicidade de roteamento no Laravel, facilidade de configuração da `baseURL` no app e visibilidade imediata da versão nos logs HTTP.
- Reaproveitamento do domínio e da infraestrutura do monólito existente sem criar um serviço separado.

## Opções Consideradas

- **API REST JSON no mesmo monólito com versão explícita no caminho da URL (`/api/v1/...`):** Endpoints agrupados sob prefixo de versão em `routes/api.php` e serialização controlada via `JsonResource`.
- **API REST JSON com versionamento via cabeçalho HTTP:** Negociação de versão por header nas requisições mantendo URLs sem prefixo de versão.
- **API GraphQL (mencionada no roadmap inicial de 2019 em `docs/ARQUITETURA.md`):** Prevista como próximo passo em 2019, mas não levada adiante em 2021.
  - **Needs Input:** Os motivos pelos quais a ideia de adotar GraphQL registrada em `docs/ARQUITETURA.md` (julho de 2019) foi abandonada em favor de REST em fevereiro de 2021 não constam nas fontes.

## Decisão

Expor uma **API REST JSON hospedada dentro do próprio monólito Laravel** (`routes/api.php`), utilizando **versionamento explícito no caminho da URL (`/api/v1/...`)** e formatação de payloads com Eloquent API Resources (`AgendamentoResource`), preservando compatibilidade retroativa no contrato `v1` e reservando um eventual `/api/v2` apenas para mudanças incompatíveis.

### Prós e Contras das Opções

#### REST no monólito com versão na URL (`/api/v1/...`)

- **Prós:** Inspeção imediata da versão consumida nos logs de acesso e monitoramento; roteamento trivial por grupo de rotas no Laravel; troca simples de URL base no cliente mobile quando houver nova versão maior.
- **Contras:** Caso uma `v2` seja criada, exige manutenção temporária de dois grupos de rotas/controllers coexistindo no monólito até a desativação de clientes antigos.

#### REST com versão em cabeçalho HTTP

- **Prós:** URLs de recursos semanticamente "puras" sem identificador de versão no path.
- **Contras:** Dificulta leitura imediata da versão nos logs padrão, complica o roteamento e testes manuais sem ganho prático para o caso de uso do app.

## Consequências

### Positivas

- Entrou em produção em `2021-03-24` reaproveitando models e infraestrutura do monólito, e sustentou evoluções retrocompatíveis (paginação, dados aninhados de profissional/serviço, convênio e reagendamento via `reagendar_de`) até a versão 3.0 do aplicativo sem jamais precisar abrir uma `/api/v2`.
- Manteve operação unificada de deploy, banco e autenticação com o restante do sistema (ver [ADR-009](./ADR-009-autenticacao-da-api-do-paciente-com-laravel-sanctum.md)).

### Negativas

- Compartilhar a mesma base monolítica entre rotas Blade e rotas `/api/v1` levou inicialmente à duplicação de regras de cálculo de horários livres e bloqueios nos controllers da API, gerando bugs pontuais de divergência corrigidos entre 2022 e 2025.

## Evidências e Referências

- **Commits:**
  - `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (`2021-03-04` — estruturação do grupo `v1` em `routes/api.php` e endpoint de token)
  - `c1f87bc663c37552fe840188153a5a9cd3dc9d40` (`2021-03-09` — endpoint `GET /api/v1/horarios`)
  - `5d1b376bcff091eec242a19917bb923bbaf79abc` (`2021-03-11` — endpoints de agendamentos da `v1` e `AgendamentoResource`)
  - `b2673615d8f79e10ff325c6a73d3fc7eaaf36fd3` (`2021-03-17` — endpoint `DELETE /api/v1/agendamentos/{id}`)
  - `09c6423ee6b32f314f6cbb2fd7a0602098658122` (`2024-01-16` — evolução retrocompatível de reagendamento na `v1`)
- **Arquivos no repositório:**
  - `routes/api.php`
  - `app/Http/Controllers/Api/V1/HorarioController.php`
  - `app/Http/Controllers/Api/V1/AgendamentoController.php`
  - `app/Http/Resources/AgendamentoResource.php`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2021-02-17` a `2021-03-24`, `2023-08-01`)
  - `docs/ARQUITETURA.md`
