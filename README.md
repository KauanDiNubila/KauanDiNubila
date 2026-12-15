<h1>Kauan Di Nubila <img src="assets/wave.svg" width="40" height="40" align="absmiddle" alt="👋"></h1>

<p><strong>Desenvolvedor Back-End · Java &amp; Spring Boot</strong></p>

<p>
  <a href="https://kauan-dev-puce.vercel.app"><img src="https://img.shields.io/badge/PORTFÓLIO-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfólio"></a>
  <a href="https://www.linkedin.com/in/kauan-di-nubila-933562263/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:kauandinubila@gmail.com"><img src="https://img.shields.io/badge/E--MAIL-000000?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
</p>

## Sobre mim

Desenvolvedor back-end com foco em Java e Spring Boot, cursando Análise e Desenvolvimento de Sistemas. Tenho construído aplicações completas, desde a modelagem e desenvolvimento das APIs até testes, segurança, infraestrutura e deploy em produção.

Meu foco está no desenvolvimento de sistemas bem estruturados, com atenção a arquitetura, segurança, integração entre serviços e qualidade de código. Nos meus projetos, tenho explorado tanto arquiteturas modulares quanto microserviços, além de tecnologias como mensageria, comunicação em tempo real e cloud.

- **Três produtos full-stack próprios em produção**: em monólito modular, em microsserviços e em arquitetura hexagonal, com mensageria, circuit breaker, rate limiting e observabilidade.
- Experiência prática com desenvolvimento e operação de aplicações, incluindo Docker, CI/CD, testes automatizados, TLS e implementação de camadas de segurança com JWT, rotação de refresh tokens, RBAC e CSP.
- Português nativo, inglês avançado.

## Projetos em produção

### Astra

App para organizar estudo e trabalho, com sessões de foco, metas, ranking social e chat em tempo real.

[Demo ao vivo](https://astra-app.dev) · [Código](https://github.com/KauanDiNubila/astra)

<details>
<summary><b>Ver detalhes técnicos</b></summary>

**O que é**

- Sessões de foco (Pomodoro ou registro manual), com categorias e cursos
- Dashboard com metas, streak e heatmap de atividade
- Cursos com módulos, roadmaps de aprendizado e ranking social
- Chat em tempo real entre amigos
- Integração com o GitHub, que cruza commits, PRs e issues com o tempo estudado

**Como foi feito**

- Monólito modular por feature (usuário, sessões, cursos, roadmaps e estatísticas), com os módulos se comunicando só por serviços públicos
- Tudo o que é derivado (ranking, heatmap, streak e progresso) é calculado por agregação sobre a sessão, sem tabelas duplicadas
- Autenticação com JWT de acesso curto, refresh token em cookie `httpOnly` com rotação e detecção de reuso, login OAuth2 (Google e GitHub) e recusa de senhas vazadas
- Autorização por papéis, CSP restritiva e auditoria de segurança com OWASP ZAP
- Testes de integração com Testcontainers e CI no GitHub Actions
- Front-end na Vercel, API em uma VM na nuvem, Postgres serverless no Neon e Cloudflare na frente

`Java 21` `Spring Boot 4` `React` `PostgreSQL` `Flyway` `Docker` `Neon` `Vercel` `Cloudflare`

</details>

### Lexo

SaaS para escritórios de advocacia em 9 microsserviços, com IA e portal público do cliente.

[Demo ao vivo](https://lexo-kauan1.duckdns.org) · [Código](https://github.com/KauanDiNubila/lexo-backend)

<details>
<summary><b>Ver detalhes técnicos</b></summary>

**O que é**

- Gestão para escritórios de advocacia, multi-tenant: cada escritório acessa só os próprios dados
- Processos com andamentos, clientes, agenda de prazos e honorários
- IA com Google Gemini: resumo de processos, assistente jurídico e rascunho de petições
- Portal público do cliente por magic link, com processos, prazos e honorários

**Como foi feito**

- 9 serviços (gateway, discovery e sete de domínio), com API Gateway, Eureka e banco de dados isolado por serviço
- Comunicação síncrona com OpenFeign e assíncrona com Kafka para eventos de domínio e RabbitMQ para e-mails, com retry e dead-letter queue
- Resiliência com circuit breaker e fallback (Resilience4j), rate limiting com Redis e tracing distribuído com Zipkin
- O gateway valida o JWT e assina a identidade repassada aos serviços, que recusam requisições sem assinatura; rotas internas exigem chave de serviço
- Deploy na Oracle Cloud com HTTPS automático (Caddy e Let's Encrypt) e CI no GitHub Actions

`Java 21` `Spring Boot 3` `Spring Cloud` `Kafka` `RabbitMQ` `Redis` `PostgreSQL` `Gemini` `Docker` `React`

</details>

### Lyra

Diário alimentar para quem segue o plano de um nutricionista: o dia já abre preenchido e você registra só o que mudou.

[Demo ao vivo](https://lyra.astra-app.dev) · [Código](https://github.com/KauanDiNubila/lyra)

<details>
<summary><b>Ver detalhes técnicos</b></summary>

**O que é**

- Plano alimentar com refeições, metas e substituições, que preenche o diário do dia
- Alimentos da tabela TACO, busca por código de barras, marcas conhecidas e alimentos próprios
- Medidas caseiras, resumo da semana e do mês e registro de peso
- PWA instalável, com leitura sem internet e marcação que sincroniza depois

**Como foi feito**

- Monólito modular (alimentos, plano, diário, peso e identidade) com arquitetura hexagonal em cada módulo, e as regras cobradas por teste de arquitetura
- Domínio em Java puro, com cobertura mínima de 90% no domínio e na aplicação
- Testes de persistência com Testcontainers, APIs externas simuladas com WireMock e contrato OpenAPI conferido no CI
- Login com Google e dados isolados por conta, com exportação e exclusão
- Deploy na Oracle Cloud com Docker e Caddy, Postgres serverless no Neon e CI no GitHub Actions
- Decisões de arquitetura registradas em ADRs

`Java 25` `Spring Boot 4` `React` `TypeScript` `PostgreSQL` `Flyway` `Docker` `Neon`

</details>

## Mais projetos

<details>
<summary><b>Ver mais projetos</b></summary>

- **[Ledger](https://github.com/KauanDiNubila/ledger)**: importação em lote de transações financeiras, com isolamento de linhas inválidas e proteção contra arquivo duplicado.
- **[Codechella](https://github.com/KauanDiNubila/Codechella)**: API reativa de eventos e ingressos, comparada com a versão bloqueante sob carga.
- **[Gestão Financeira API](https://github.com/KauanDiNubila/gestao-financeira-api)**: receitas e despesas com JWT e relatório mensal. [Demo](https://gestao-financeira-api-ss04.onrender.com)
- **[Nexus Roadmap](https://github.com/KauanDiNubila/nexusRoadmap)**: trilha de estudos gamificada com árvore de tecnologias, XP e Pomodoro.

</details>

## Tecnologias

<img src="assets/tecnologias.svg" alt="Tecnologias: Java, Spring Boot, Spring Cloud, Spring Security, PostgreSQL, MySQL, Redis, Kafka, RabbitMQ, Docker, GitHub Actions, JUnit, React, TypeScript" width="672">

## Contato

Aberto a oportunidades como desenvolvedor. [LinkedIn](https://www.linkedin.com/in/kauan-di-nubila-933562263/) · [kauandinubila@gmail.com](mailto:kauandinubila@gmail.com)
