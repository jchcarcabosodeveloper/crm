# Internal CRM

Replacement for the OutSystems CRM. Internal application, 30-40 users.

## Stack
- Backend: .NET 11, ASP.NET Core Web API with controllers, EF Core + Npgsql, FluentValidation, Serilog
- Frontend: React + TypeScript + Vite, Mantine, TanStack Query/Table, React Hook Form + Zod
- Database: PostgreSQL
- Tests: xUnit

## Rules
- Everything must be open source and free of charge. DO NOT use: MediatR, AutoMapper, MassTransit, FluentAssertions, Syncfusion, Telerik, DevExtreme, AG Grid Enterprise, Duende IdentityServer, C# Dev Kit.
- Modular monolith. No microservices or message queues.
- Structure: Crm.Domain (entities), Crm.Infrastructure (EF Core), Crm.Api (controllers).
- Every new module includes tests.
- Audit trail on all business entities.
- Never commit secrets.
- Language: code, identifiers, database names, comments, commit messages and documentation in English. All user-facing text goes through the i18n layer (no hardcoded strings in components).

## Commands
- Backend: `dotnet build` and `dotnet test` in /backend
- Frontend: `npm run dev` in /frontend
