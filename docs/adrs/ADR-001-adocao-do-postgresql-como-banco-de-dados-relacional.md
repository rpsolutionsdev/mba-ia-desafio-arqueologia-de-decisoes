# ADR-001: Adoção do PostgreSQL como banco de dados relacional

- **Status:** Accepted
- **Date:** 2019-04-01
- **Relates to:** [ADR-015: Rejeição de motor de busca dedicado com Meilisearch e Laravel Scout](./ADR-015-rejeicao-de-motor-de-busca-dedicado-com-meilisearch.md)

## Contexto e Problema

Na criação do projeto Horalis em abril de 2019, o sistema precisava de um banco de dados relacional para persistir dados cadastrais e operacionais das clínicas parceiras do MVP (usuários, profissionais, serviços, disponibilidades, pacientes e agendamentos).

Embora o skeleton padrão do Laravel 5.8 viesse pré-configurado por padrão para MySQL, o repositório já nasceu no primeiro commit (`c5c258bd3a316b8e48b29a39dea2534a5dbe3a39`, em `2019-04-01`) apontando `DB_CONNECTION=pgsql` e declarando um serviço PostgreSQL no `docker-compose.yml`. Na reunião de kickoff técnico realizada no dia seguinte (`2019-04-02`), a ata registra apenas o fato consumado: *"Banco: Postgres (o Rafael já deixou configurado)"*.

- **Needs Input:** Os motivos técnicos ou operacionais que levaram o CTO fundador (Rafael Lima) a escolher o PostgreSQL antes mesmo do kickoff técnico — por exemplo, familiaridade prévia da equipe, recursos específicos do SGBD ou disponibilidade na VPS contratada — não constam em nenhuma fonte.

## Fatores de Decisão

- Necessidade de armazenamento relacional transacional para o domínio de agendamento clínico desde o MVP.
- Prazo inegociável de três meses para entrada em produção nas três clínicas parceiras.
- **Needs Input:** Critérios técnicos específicos utilizados para selecionar o SGBD relacional.

## Opções Consideradas

- **PostgreSQL:** SGBD relacional configurado desde o commit inicial do projeto.
- **Needs Input:** Não há registro nas fontes sobre quais outros bancos de dados (como MySQL, MariaDB ou SQLite) chegaram a ser avaliados ou descartados pelo CTO.

## Decisão

Adotar o **PostgreSQL** como banco de dados relacional único da aplicação (`DB_CONNECTION=pgsql`), inicialmente hospedado na própria VPS de produção (e em contêiner Docker no ambiente de desenvolvimento) e posteriormente migrado para instância gerenciada no Amazon RDS.

- **Needs Input:** A justificativa comparativa para a escolha do PostgreSQL em detrimento de alternativas como o MySQL (padrão do Laravel à época) não está documentada nos rastros disponíveis, enquadrando-se nos casos em que o histórico registra a decisão já tomada sem a discussão prévia.

## Consequências

### Positivas

- Viabilizou imediatamente, no dia seguinte (`2019-04-02`), a estratégia inicial de isolamento multi-tenant baseada em múltiplos schemas nativos dentro de um mesmo banco e manipulação de `search_path` (ver [ADR-003](./ADR-003-isolamento-multi-tenant-com-schema-por-clinica.md)).
- Permitiu manter a busca textual de pacientes por nome via operador `ILIKE` diretamente no banco relacional mesmo com clínicas de até 30 mil pacientes, evitando a manutenção de um motor de busca externo (ver [ADR-015](./ADR-015-rejeicao-de-motor-de-busca-dedicado-com-meilisearch.md)).
- Manteve estabilidade ao longo de todo o ciclo de vida do sistema (evoluindo da versão 11 até a versão 16 no ambiente Docker sem mudança de tecnologia base).

### Negativas

- Exigiu instalação explícita das extensões `pdo_pgsql` e `pgsql` na imagem PHP da aplicação (`docker/Dockerfile`) e operação dedicada de backups na fase inicial em VPS.
- A ausência de registro dos critérios originais deixou o time subsequente sem contexto sobre eventuais premissas que motivaram a adoção inicial.

## Evidências e Referências

- **Commits:**
  - `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (`2019-04-01` — configuração inicial do projeto já com `pgsql` e serviço `postgres` no Compose)
  - `c83bd4a26be20914901eaecb83e8a2abd747c4ee` (`2024-05-14` — atualização do serviço PostgreSQL para a versão 16)
- **Arquivos no repositório:**
  - `config/database.php`
  - `docker-compose.yml`
  - `.env.example`
  - `docker/Dockerfile`
- **Rastros consultados:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md`
  - `docs/ARQUITETURA.md`
  - `contexto/LEIA-ME.md`
