# ADR-011: Armazenamento de anexos em Amazon S3 com URLs pré-assinadas

- **Status:** Accepted
- **Date:** 2021-08-10
- **Depends on:** [ADR-010: Migração da infraestrutura de VPS única para serviços gerenciados na AWS](./ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)
- **Relates to:** [ADR-012: Sessões web e cache centralizados em Redis](./ADR-012-sessoes-web-e-cache-centralizados-em-redis.md)

## Contexto e Problema

Desde junho de 2019 (commit `33e9bfbf232e493b626f3cb807611058848d71d4` e `docs/ARQUITETURA.md`), exames e documentos anexados pela recepção aos agendamentos eram gravados no disco local do servidor (`disco anexos`) e entregues por streaming direto pelo Laravel na rota `GET /anexos/{id}` após verificação de login.

Em `2021-08-10`, logo após a ativação da segunda instância da aplicação atrás do balanceador de carga na AWS (ver [ADR-010](./ADR-010-migracao-da-infraestrutura-de-vps-para-aws.md)), clínicas reportaram que arquivos recém-enviados passavam a retornar erro HTTP 404 de forma intermitente (~50% das tentativas): o upload caía no disco local de uma instância e a requisição de leitura era roteada pelo balanceador para a outra instância. A segunda instância precisou ser removida emergencialmente até que o armazenamento de anexos se tornasse independente de disco local, mantendo a restrição de privacidade de nunca expor documentos clínicos em URLs públicas permanentes.

## Fatores de Decisão

- Permitir múltiplas instâncias stateless da aplicação atrás do balanceador de carga compartilhando o mesmo repositório de arquivos.
- Garantir privacidade de documentos clínicos (bucket privado, criptografado e sem acesso público direto).
- Desonerar os processos PHP-FPM do tráfego de download de arquivos binários de até 10 MB sem abrir mão da verificação prévia de autenticação e tenant no Laravel.

## Opções Consideradas

- **Armazenamento de objetos em bucket privado no Amazon S3 com download via URL pré-assinada de curta duração (`temporaryUrl`):** Upload autenticado via SDK S3 (Flysystem) e endpoint `GET /anexos/{id}` redirecionando para URL temporária assinada com expiração em 10 minutos.
- **Armazenamento em disco local das instâncias:** Abordagem original de 2019, comprovadamente incompatível com múltiplas instâncias atrás de balanceador.
- **Needs Input:** Não há registro nas fontes se alternativas como sistema de arquivos distribuído em rede (ex.: Amazon EFS/NFS montado nas instâncias) ou download por proxy/streaming via Laravel a partir do S3 sem redirecionamento foram avaliadas.

## Decisão

Armazenar todos os anexos em um **bucket privado e criptografado no Amazon S3** (emulado localmente via serviço compatível com S3 no `docker-compose.yml`), acessado pela aplicação com IAM role restrita a `PutObject`/`GetObject`. Na rota `GET /anexos/{id}`, após validar autenticação e isolamento de tenant, o Laravel gera uma **URL pré-assinada (`temporaryUrl`) com validade de 10 minutos** e redireciona o navegador para download direto do S3. Os ~41 mil arquivos legados foram migrados com comando dedicado antes da reativação da segunda instância.

## Consequências

### Positivas

- Tornou o armazenamento de anexos totalmente stateless na camada web, permitindo reativar a segunda instância no balanceador em `2021-08-18` (em conjunto com a [ADR-012](./ADR-012-sessoes-web-e-cache-centralizados-em-redis.md)) sem perda de arquivos.
- Manteve os documentos clínicos privados por padrão, transferindo a entrega do binário para o S3 após autorização pela aplicação.

### Negativas

- Adicionou dependência de serviço compatível com API S3 no ambiente de desenvolvimento local (inicialmente MinIO com container auxiliar de criação de bucket e, a partir de julho de 2025, `adobe/s3mock`), além de tratamento específico de `AWS_PUBLIC_ENDPOINT` em `ArmazenamentoAnexos` para assinatura de URLs acessíveis pelo navegador do desenvolvedor.
- URLs pré-assinadas, embora curtas (10 minutos), permitem acesso a quem possuir o link completo durante essa janela temporal.

## Evidências e Referências

- **Commits:**
  - `33e9bfbf232e493b626f3cb807611058848d71d4` (`2019-06-07` — implementação original de upload de anexos em disco local)
  - `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (`2021-08-10` — adição de `league/flysystem-aws-s3-v3` e emulador S3 no Compose)
  - `1eec607b7224b31120340e53d9a06d750b6213fa` (`2021-08-11` — criação de `ArmazenamentoAnexos` no disco `s3` com `temporaryUrl` de 10 minutos)
  - `220dd2ef651ee0203c975ffa143af1b53adb5748` (`2021-08-12` — comando `MigrarAnexosParaS3` para cópia dos arquivos legados)
  - `d7a7363703c26481dc6652e7f883da19e99aa850` (`2022-08-09` — remoção do disco local `anexos` e do comando de migração já executado)
- **Arquivos no repositório:**
  - `app/Anexos/ArmazenamentoAnexos.php`
  - `app/Http/Controllers/AnexoController.php`
  - `config/filesystems.php`
  - `app/Console/Commands/MigrarAnexosParaS3.php`
- **Rastros consultados:**
  - `contexto/slack/arquitetura.md` (`2021-08-10` a `2021-08-19`)
  - `docs/ARQUITETURA.md`
