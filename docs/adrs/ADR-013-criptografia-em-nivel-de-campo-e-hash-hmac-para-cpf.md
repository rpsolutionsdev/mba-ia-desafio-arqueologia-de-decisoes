# ADR-013: Criptografia em nível de campo e índice cego HMAC para CPF

- **Status:** Accepted
- **Date:** 2022-05-10
- **Relates to:** [ADR-003: Isolamento multi-tenant com um schema PostgreSQL por clínica](./ADR-003-isolamento-multi-tenant-com-schema-por-clinica.md)

## Contexto e Problema

Após o incidente de deploy de abril de 2022, a engenharia consultou a Encarregada de Dados (DPO externa, Paula Mendes) sobre a viabilidade jurídica, perante a LGPD, de abandonar a separação por schemas de clínica (ver [ADR-003](./ADR-003-isolamento-multi-tenant-com-schema-por-clinica.md)) e consolidar todas as clínicas em tabelas compartilhadas.

No parecer enviado por e-mail em `2022-05-03`, a DPO esclareceu que a unificação não era vedada pela LGPD, mas reduzia a camada de proteção estrutural antes obtida pela separação física de schemas, não bastando a criptografia de disco em repouso do RDS na AWS. Ela estabeleceu como pré-condição obrigatória proteger, em nível de aplicação, as notas clínicas (dado sensível de saúde) e o CPF dos pacientes, preservando ao mesmo tempo a busca exata por CPF utilizada continuamente pela recepção.

## Fatores de Decisão

- Conformidade com a LGPD e atendimento integral ao parecer vinculante da DPO antes de qualquer unificação de base de dados.
- Proteção contra exposição em texto claro de dados sensíveis (`notas_clinicas`) e identificadores pessoais (`cpf`) em acessos diretos ao banco, backups lógicos ou eventuais falhas de filtro em queries.
- Manutenção da funcionalidade de busca exata e verificação de unicidade de paciente por CPF, inviável sobre texto criptografado não determinístico.
- Segregação das chaves criptográficas fora do banco de dados.

## Opções Consideradas

- **Criptografia de aplicação por campo (`encrypted` cast do Laravel) combinada com índice cego determinístico HMAC-SHA256 (`cpf_hash`) com chave secreta própria (`CPF_HASH_KEY`):** Gravar `pacientes.cpf` e `agendamentos.notas_clinicas` criptografados pela aplicação (com `APP_KEY`) e manter coluna indexada `cpf_hash` calculada sobre os dígitos do CPF para igualdade exata, convertendo todos os registros legados antes da unificação.
- **Confiar apenas na criptografia de disco em repouso do Amazon RDS mantendo colunas em texto claro:** Rejeitada pela DPO por proteger apenas mídia física/snapshots roubados, sem impedir leitura por conexões autenticadas ou consultas mal filtradas da aplicação.
- **Unificar primeiro os schemas e aplicar criptografia simultaneamente ou posteriormente:** Desaconselhada formalmente pela DPO pelo risco elevado durante e após a janela de transição.

## Decisão

Aplicar **criptografia simétrica em nível de campo pela aplicação** (cast nativo `encrypted` do Eloquent, alterando `pacientes.cpf` para `text`) nos atributos `Paciente::$cpf` e `Agendamento::$notas_clinicas`, e introduzir a coluna indexada `pacientes.cpf_hash` populada automaticamente via **HMAC-SHA256** (`App\Criptografia\HashCpf`) utilizando uma chave secreta dedicada (`CPF_HASH_KEY`, separada do banco e de `APP_KEY`), executando previamente o comando `pacientes:criptografar` para converter todos os dados históricos existentes.

## Consequências

### Positivas

- Cumpriu a condição regulatória exigida pela DPO, destravando com segurança a migração para schema único em junho de 2022 (ver [ADR-014](./ADR-014-multi-tenancy-em-schema-unico-com-tenant-id-e-escopo-global.md)).
- Assegurou que consultas diretas ao PostgreSQL retornem apenas payloads cifrados para `cpf` e `notas_clinicas`, mantendo busca exata O(1)/indexada por CPF no painel (`GET /pacientes/busca`) e validação de duplicidade por clínica.

### Negativas

- Impossibilitou buscas parciais (`LIKE`) ou ordenação por `cpf` e `notas_clinicas` diretamente em SQL, restringindo pesquisas de CPF à comparação exata via `cpf_hash`.
- Introduziu responsabilidade operacional crítica de gestão e backup das chaves `APP_KEY` e `CPF_HASH_KEY`: a perda de `APP_KEY` torna os dados cifrados irrecuperáveis, e a alteração de `CPF_HASH_KEY` invalida todas as buscas por CPF até recálculo completo dos hashes.

## Evidências e Referências

- **Commits:**
  - `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (`2022-05-10` — cast `encrypted` em `cpf` e `notas_clinicas` e migration alterando `cpf` para `text`)
  - `98ff77d5258c648f8b977eb64405bfd9fa09739f` (`2022-05-12` — classe `HashCpf` com HMAC-SHA256, `CPF_HASH_KEY` e busca por `cpf_hash`)
  - `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (`2022-05-17` — comando `pacientes:criptografar` para conversão de registros legados)
  - `0b019dedcf2340e775915175c5a0a1acc6f916c3` (`2022-05-24` — testes automatizados de criptografia e busca por hash)
- **Arquivos no repositório:**
  - `app/Criptografia/HashCpf.php`
  - `app/Models/Paciente.php`
  - `app/Models/Agendamento.php`
  - `app/Console/Commands/CriptografarDadosPacientes.php`
  - `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
  - `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- **Rastros consultados:**
  - `contexto/emails/2022-05-03-dpo-criptografia.md`
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`
