# Krzysztof Łopuch

**Senior .NET Developer & Software Architect** · backend, architecture, legacy modernization

<p>
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET%2010-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img alt="C#" src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
</p>

18+ years building business systems that companies run on every day: VoIP and unified communications, HR,
recruitment and payroll, ERP modernization. I've been a sole developer in a startup, a full-stack engineer, a team
lead and an architect, so I'm comfortable both in the code and in the room where the business decisions are made.

📍 Poland · remote / hybrid

## What I'm good at

- **Backend on .NET** (main stack): ASP.NET Core, EF Core, Blazor, vertical slices, modular monoliths
- **JVM when it fits**: Kotlin, Java, Spring Boot, Quarkus
- **Databases**: PostgreSQL and SQL Server, including logic in procedures and query performance
- **Architecture**: DDD, CQRS, event sourcing, event-driven systems (RabbitMQ, Kafka, Wolverine, MassTransit)
- **Legacy modernization**: moving a large system to new technology step by step, without stopping the business
  (strangler pattern, incremental migration)
- **Delivery**: Docker, Kubernetes, Helm, GitOps (Argo CD, Flux)
- **Leading teams**: building and leading teams that ship, working directly with the business
- **AI-assisted development**: Claude Code with custom MCP servers in day-to-day work

## Side projects

Each one is a complete, runnable application with documentation, built to try an architecture end to end.

| Project | What it shows |
|---|---|
| [**delivery.platform.app**](https://github.com/kldev/delivery.platform.app) | Event-driven microservices for deliveries, payments, driver settlements and reconciliation. Kotlin (Spring Boot, Quarkus) and C# services talking over REST and Kafka, a database per service, YARP gateway, Blazor operations portal. |
| [**own.sso.app**](https://github.com/kldev/own.sso.app) | A narrow OpenID Connect provider: one sign-in through GitHub, Google or Microsoft, code + PKCE, rotating refresh tokens. Blazor admin panel, REST API, MCP server. .NET 10, PostgreSQL 18, Liquibase, RabbitMQ, Wolverine. |
| [**fitness.app.ef**](https://github.com/kldev/fitness.app.ef) | Multi-tenant back office for gyms: members, versioned price lists, QR check-ins, classes with waitlists, member portal. .NET 10 modular monolith, Blazor Server, EF Core, PostgreSQL 18. |
| [**marten.task.event.store**](https://github.com/kldev/marten.task.event.store) | Internal service desk on an event store: every change is an event in the ticket's stream, deadlines by priority, attachments in S3. .NET 10, Blazor Server, Marten. |
| [**sdd.wiki.app**](https://github.com/kldev/sdd.wiki.app) | Self-hosted wiki for specs and docs as Markdown: spaces, page versions, spec-driven development (requirements, design, tasks), nightly S3 backups, and an MCP server so AI agents read and edit pages and specs. .NET 11 Minimal API with vertical slices, plain EF Core 11 on PostgreSQL 18, React 19. Work in progress. |
| [**fixer.ef.app**](https://github.com/kldev/fixer.ef.app) | Maintenance requests for residential buildings. .NET 10 Minimal API with vertical slices and a DDD status machine, EF Core 10, JWT, Angular + Clarity. |
| [**car.bonus.app**](https://github.com/kldev/car.bonus.app) | A legacy T-SQL procedure rewritten into application logic, twice behind one API: Quarkus + Kotlin and .NET + EF Core. React 19 front end, SQL Server 2025. |
