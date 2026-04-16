<h1 align="center">NexBank</h1>
<p align="center">Banco digital PF com módulo de investimentos — projeto de estudo progressivo em .NET 8</p>

<p>Sistema financeiro construído do zero com foco em aprender e consolidar a stack <strong>.NET enterprise moderna</strong>: microsserviços, mensageria, cache distribuído, IA aplicada e CI/CD. Cada serviço segue <strong>Clean Architecture</strong>, <strong>DDD</strong> e <strong>CQRS</strong> com MediatR.</p>

<h2 align="center">Arquitetura</h2>

| Serviço | Responsabilidade |
|---|---|
| `nexbank-gateway` | Ocelot — roteamento e validação JWT |
| `nexbank-auth` | Registro, login, JWT, refresh token, KYC básico |
| `nexbank-account` | Conta corrente, saldo, extrato |
| `nexbank-transaction` | Pix, TED, transferências internas |
| `nexbank-investment` | Carteira, aportes, rendimentos |
| `nexbank-ai` | RAG sobre extrato, detecção de fraude, agente de crédito |
| `nexbank-frontend` | Angular — portal do cliente |

<h2 align="center">Stack</h2>

- [ ] **.NET 8 / C#**: Clean Architecture, DDD, CQRS, MediatR, FluentValidation
- [ ] **EF Core + Dapper**: EF Core para escrita, Dapper para leitura (CQRS na infra)
- [ ] **PostgreSQL**: banco isolado por serviço
- [ ] **RabbitMQ + MassTransit**: eventos de domínio entre serviços
- [ ] **Redis**: cache de sessão e idempotência de Pix
- [ ] **pgvector + Semantic Kernel**: RAG sobre extratos e agente de crédito
- [ ] **Angular 20**: portal do cliente
- [ ] **Docker Compose**: orquestração local completa
- [ ] **GitHub Actions**: CI/CD com build, testes e deploy automatizado
- [ ] **Serilog + Seq**: logging centralizado

<h2 align="center">Roadmap</h2>

- [ ] **Fase 1** — Fundação: estrutura de pastas, Docker Compose, Auth e Account Service
- [ ] **Fase 2** — API e Segurança: controllers, middlewares, JWT, API Gateway
- [ ] **Fase 3** — CQRS: MediatR em todos os serviços, pipeline behaviors
- [ ] **Fase 4** — Infra Distribuída: RabbitMQ, Redis, Serilog/Seq
- [ ] **Fase 5** — IA: RAG com pgvector, Semantic Kernel, agente de crédito
- [ ] **Fase 6** — Frontend: Angular, autenticação, dashboard, Pix, carteira
- [ ] **Fase 7** — CI/CD: GitHub Actions, deploy em VPS, rollback automático

<hr>
<div align="center">
<a href="https://cguiama.github.io">
  <img style="border-radius: 50%;" src="https://avatars.githubusercontent.com/u/45200933?v=4" width="100px;" alt="Avatar"/>
</a>
<br><br>

[![LinkedIn](https://img.shields.io/badge/-Guilherme-blue?style=flat-square&logo=Linkedin&logoColor=white&link=https://www.linkedin.com/in/cguiama/)](https://www.linkedin.com/in/cguiama/)
[![GitHub](https://img.shields.io/badge/-cguiama-181717?style=flat-square&logo=github&link=https://github.com/cguiama)](https://github.com/cguiama)
[![Portfolio](https://img.shields.io/badge/-cguiama.github.io-0a0a0a?style=flat-square&logo=github-pages&link=https://cguiama.github.io)](https://cguiama.github.io)
</div>
