# ADR-009: Autenticação da API do paciente com tokens opacos via Laravel Sanctum

- **Status:** Accepted
- **Date:** 2021-02-17
- **Depends on:** [ADR-008: API REST versionada na URL para aplicativo do paciente](./ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md)

## Contexto e Problema

Ao desenhar a API REST `/api/v1` para o aplicativo mobile do paciente em fevereiro de 2021 (ver [ADR-008](./ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md)), o sistema precisava de um mecanismo de autenticação adequado para clientes móveis, distinto da autenticação por sessão e cookie utilizada pela equipe da clínica no painel web.

Um requisito central de segurança levantado pela engenharia foi a capacidade de revogação imediata de acesso: caso o paciente perdesse o aparelho celular ou a clínica bloqueasse o cadastro do paciente, o token precisava ser invalidado instantaneamente no servidor.

## Fatores de Decisão

- Revogação imediata e simples de credenciais emitidas para dispositivos móveis.
- Minimização de dependências de pacotes de terceiros fora do ecossistema oficial do Laravel.
- Simplicidade de implementação sem reinventar controle de sessão distribuído sobre tokens stateless.

## Opções Consideradas

- **Tokens de acesso pessoal opacos persistidos em banco via Laravel Sanctum (`laravel/sanctum`):** Emissão de um token Bearer por dispositivo armazenado (em hash SHA-256) na tabela `personal_access_tokens`, associado polimorficamente ao model `Paciente`.
- **JWT stateless puro com `tymon/jwt-auth`:** Tokens JSON autoassinados validados sem consulta ao banco de dados.
- **JWT com blacklist em cache ou tokens de curta duração combinados com refresh token:** Contorno stateful para viabilizar revogação sobre JWT.

## Decisão

Adotar o **Laravel Sanctum (`laravel/sanctum`)** com emissão de um token opaco por dispositivo (`POST /api/v1/auth/token`) persistido na tabela `personal_access_tokens` e validado pelo guard `auth:sanctum`.

### Prós e Contras das Opções

#### Tokens opacos em banco com Laravel Sanctum

- **Prós:** Revogação imediata pela simples exclusão do registro no banco; biblioteca oficial mantida pelo próprio Laravel; fluxo direto de um token por dispositivo sem complexidade de rotação de refresh tokens.
- **Contras:** Exige uma consulta ao banco de dados para autenticar o token Bearer a cada requisição da API.

#### JWT stateless puro (`tymon/jwt-auth`)

- **Prós:** Validação criptográfica local sem consulta ao banco e experiência prévia da desenvolvedora mobile em projeto anterior.
- **Contras:** Inviabiliza revogação imediata até a expiração natural do token em cenários de perda de aparelho ou bloqueio pela clínica; dependência de biblioteca externa de terceiro.

#### JWT com blacklist em cache ou refresh token curto

- **Prós:** Mitiga a limitação de revogação do JWT puro.
- **Contras:** Descartada por reintroduzir armazenamento de estado no servidor, equivalendo a reinventar sessão sobre JWT com maior complexidade acidental.

## Consequências

### Positivas

- Atendeu ao requisito de revogação imediata com mínima complexidade e acompanhou sem atrito as atualizações do framework até o Laravel 10 (incluindo suporte à coluna `expires_at` em `2023-07-11`).
- Após a unificação multi-tenant em schema único (ver [ADR-014](./ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)), permitiu simplificar a identificação da clínica na API (`9356b121db7b7a40b395f9a8108f1ccced9e6bb0`): o middleware `IdentificarTenant` passou a resolver o tenant diretamente a partir do `Paciente` dono do token autenticado pelo Sanctum, eliminando a dependência do cabeçalho `X-Clinica`.

### Negativas

- Na fase anterior à unificação dos schemas (entre março de 2021 e junho de 2022), como `personal_access_tokens` ficava dentro do schema de cada clínica, o aplicativo precisava enviar o slug da clínica no header `X-Clinica` antes da execução do Sanctum.
- A configuração padrão permanece com `'expiration' => null` em `config/sanctum.php`, deixando tokens válidos por tempo indeterminado até revogação explícita.

## Evidências e Referências

- **Commits:**
  - `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (`2021-03-02` — instalação do `laravel/sanctum`, `config/sanctum.php` e migration de `personal_access_tokens`)
  - `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (`2021-03-04` — autenticação de `Paciente` via `HasApiTokens` e `Api\V1\AuthController`)
  - `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (`2022-07-12` — resolução do tenant pelo dono do token autenticado via `auth:sanctum`)
  - `40d1dc920a67d06ba275319ba5a08b52ea31e078` (`2023-07-11` — migration adicionando `expires_at` em `personal_access_tokens`)
- **Arquivos no repositório:**
  - `config/sanctum.php`
  - `app/Models/Paciente.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
  - `routes/api.php`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2021-02-17` e `2021-02-18`)
