# ADR-002: Arquitetura monolítica em Laravel com interface server-side em Blade

- **Status:** Accepted
- **Date:** 2019-04-02
- **Relates to:** [ADR-008: API REST versionada na URL para aplicativo do paciente](./ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md)

## Contexto e Problema

No início de abril de 2019, a Horalis precisava construir e colocar em produção seu MVP para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), cobrindo agenda por profissional, bloqueios, cadastro de pacientes, marcação/cancelamento pela recepção e lembretes por e-mail.

O prazo era fixo e inegociável de três meses (entrada em produção no início de julho de 2019, quando começava a cobrança das primeiras mensalidades), e a equipe de engenharia contava com apenas duas pessoas (Rafael Lima e Juliana Prado). Era necessário definir o estilo arquitetural da aplicação, a stack de back-end e a estratégia de construção da interface do painel web.

## Fatores de Decisão

- Prazo rígido de três meses até a entrada em produção com clientes pagantes.
- Equipe enxuta (dois desenvolvedores) com domínio prévio comprovado em PHP e Laravel.
- Natureza das telas do painel voltada a formulários cadastrais e listagens operacionais, sem exigência de alta interatividade client-side no MVP.
- Custo operacional e cognitivo de manter repositórios, pipelines e contratos separados entre front-end e back-end.

## Opções Consideradas

- **Monólito em PHP com Laravel e renderização server-side em Blade (sem front-end separado):** Aplicação única servindo rotas web, regras de negócio, acesso a dados e views HTML estilizadas com CSS simples.
- **Back-end em Node.js com SPA em React:** Arquitetura separando uma API em Node.js e uma Single-Page Application em React no front-end.

## Decisão

Construir o sistema como um **monólito em PHP com Laravel**, utilizando **views renderizadas no servidor com Blade** e folha de estilos CSS direta (`public/css/painel.css`), removendo inclusive o scaffolding de build JavaScript/Vue do skeleton inicial (`package.json` e `webpack.mix.js`).

### Prós e Contras das Opções

#### Monólito em PHP com Laravel e Blade

- **Prós:** Domínio completo da stack pelos dois desenvolvedores; ausência de pipeline de build front-end e de sincronização entre dois projetos; entrega rápida de telas baseadas em formulários e listagens.
- **Contras:** Menor dinamismo de interface no navegador; acoplamento inicial das regras de negócio ao ciclo request/response do monólito.

#### Back-end em Node.js com SPA em React

- **Prós:** Interface mais rica no cliente e separação explícita entre API e camada de apresentação desde o início.
- **Contras:** Nenhum membro da equipe possuía experiência real em produção com essa combinação; a curva de aprendizado e a manutenção de dois projetos inviabilizariam o prazo de três meses.

## Consequências

### Positivas

- O MVP entrou em produção dentro do prazo acordado, em `2019-07-01`, atendendo às três clínicas parceiras.
- A simplicidade da base permitiu evoluir o mesmo monólito ao longo de seis anos (do Laravel 5.8/PHP 7.1 até o Laravel 10/PHP 8.2) e acomodar posteriormente a API REST `/api/v1` do aplicativo mobile no mesmo código-fonte (ver [ADR-008](./ADR-008-api-rest-versionada-na-url-para-aplicativo-do-paciente.md)), descartando na prática a hipótese anotada em 2019 de extrair um microsserviço de agenda em 2020.

### Negativas

- O crescimento funcional do painel e a posterior adição da API dentro do mesmo monólito geraram duplicação pontual de regras de negócio entre controllers web e controllers da API até sua consolidação posterior em serviços internos.
- Limitações de interatividade nas telas do painel administrativo, restritas a submissões HTML tradicionais e recarregamento de página.

## Evidências e Referências

- **Commits:**
  - `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (`2019-04-01` — criação do projeto inicial em Laravel 5.8)
  - `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (`2019-04-01` — remoção de `package.json`, `webpack.mix.js` e assets Vue para uso de Blade puro)
  - `5a498bb8a93614db298546dc8c2f09429c493f38` (`2019-04-04` — estruturação do layout base do painel em Blade e CSS próprio)
- **Arquivos no repositório:**
  - `composer.json`
  - `routes/web.php`
  - `resources/views/layouts/painel.blade.php`
  - `public/css/painel.css`
- **Rastros consultados:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md`
  - `contexto/slack/arquitetura.md` (`2019-07-01`, `2021-02-17`)
  - `docs/ARQUITETURA.md`
