---
sidebar_position: 1
title: Architecture overview
description: High-level view of the Gelpy system, its components, and how it is built and deployed.
---

# Architecture overview

Gelpy is being built to connect general-services professionals with people who need help, with safety and trust. Phase 1 builds the application base: accounts, sign-in, app navigation, and notifications. Phase 2, the controlled marketplace pilot, started on 2026-11-08; its marketplace is in production and on since 2026-12-08, for invited accounts only.

:::note Status

Gelpy is in pre-launch and has no customers. "In production" means deployed in the production environment, where the team tests it before the launch. These parts are in production:

- the app shell on the web, since 2026-11-03;
- accounts and sign-in, since 2026-11-07;
- the first production Android build, push notifications, the admin console, and the legal pages of the website, since 2026-11-08;
- the complaints book, sign-up by invitation, and the new modules of the admin console, since 2026-11-15;
- the marketplace and its console modules, since release 0.6.0 (2026-11-28), on since 2026-12-08;
- account deletion end to end, and the Android app on Google Play's internal testing track, since release 0.7.0 (2026-12-07 and 2026-12-08);
- the marketplace switch in the console, since release 0.8.0 (2026-12-08);
- the assistant connector, closed to every account, since release 0.9.0 (2026-12-09).

A capability is documented as available only after it reaches production; the rest is marked as planned. See [What is in production](../product/overview.md).

:::

## System context

Two kinds of people will use Gelpy through three surfaces. Every surface talks to one API, and only the API reads and writes the database.

```mermaid
flowchart LR
  user([Gelpie or Gelper])
  admin([Gelpy operator])
  assistant([The person's assistant])

  subgraph clients[Client surfaces]
    app[Gelpy app<br/>Android and web]
    web[Website<br/>static pages]
    console[Admin console]
  end

  subgraph platform[Cloudflare]
    edge[Worker<br/>entry point]
    api[API<br/>container]
    assets[Static assets]
    mcp[Assistant connector<br/>Workers]
    photos[(Private photo storage)]
  end

  db[(Managed PostgreSQL)]
  idp[Google sign-in]
  msg[Email and SMS providers]
  push[Push notification service]

  user --> app
  user --> web
  admin --> console
  app --> edge
  console --> edge
  web --> assets
  app -.-> assets
  console -.-> assets
  edge --> api
  assistant --> mcp
  mcp --> edge
  api --> photos
  api --> db
  app --> idp
  console --> idp
  edge --> msg
  edge --> push
```

## Components

| Component | Role | Technology |
|-----------|------|------------|
| App | The product for Gelpies and Gelpers, on Android and in the browser | Expo, React Native, TypeScript, Expo Router, TanStack Query |
| Website | Public pages in Spanish and English | Nuxt (prerendered), Vue, TypeScript, Tailwind CSS |
| Admin console | Administration for the Gelpy team | Next.js (static export), React, TypeScript, Tailwind CSS |
| API | Business logic, authentication, and data access | Node.js, Express, TypeScript, Zod, Prisma client |
| Database | System of record | Managed PostgreSQL 17, with SQL migrations and a small Node migrator |
| Design system | Brand tokens and assets | A versioned package of design tokens and SVG assets |
| Assistant connector | Read-only delegated access for a person's assistant: an authorization Worker and a connector Worker. See [Assistant connector](../security/assistant-connector.md) | Cloudflare Workers, TypeScript, OAuth 2.1, Model Context Protocol |
| Engineering docs | This site | Docusaurus on Cloudflare Workers |

## Runtime platform

- **The Worker** receives every request. It starts the API container when needed, forwards the request, and relays the API's email, SMS, and push messages to their providers.
- **The API** runs as a container on Cloudflare Containers. It validates every input with a schema, checks the token and the session on protected routes, and checks the admin permission on console routes. It is the only component that reaches the database.
- **The database** is managed PostgreSQL. The API connects to it through the provider's connection pooler (ADR-0016). It has two roles: one owns the schema and is used only by migrations, and the runtime role reads and writes data but cannot change the schema.
- **Photos** of Gelper profiles, requests, and ratings live in private object storage on Cloudflare, reachable only by the API Worker, with no public access. The app uploads them through the API.
- **The assistant connector's Workers** never reach the database. They call the API through a private binding between Workers, and the API checks each delegated request (ADR-0023).
- The app, the website, and the admin console are served as static assets from Cloudflare.
- There is no self-managed server.

## A request from end to end

A signed-in person opens a screen of the app that needs data.

```mermaid
sequenceDiagram
  participant A as App
  participant W as Worker
  participant C as API container
  participant D as PostgreSQL
  A->>W: HTTPS request with the access token
  W->>C: Forward the request
  C->>C: Validate the input and the token
  C->>C: Check the session and the permission
  C->>D: Query through the pooler, filtered by the account
  D-->>C: Rows
  C-->>W: JSON response
  W-->>A: Response, never cached
```

## Environments

There are two environments: **test** and **production**.

| | Test | Production |
|---|---|---|
| Branch | `staging` | `main` |
| Android | The internal preview build | The Google Play build, on the internal testing track |

Each environment has its own Workers, database, secrets, OAuth clients, and passkey configuration. Test never holds production personal data, and a test credential is never valid in production.

## Build and release flow

```mermaid
flowchart LR
  branch[Branch] --> gate[npm run ci:local<br/>and its evidence]
  gate --> pr[Pull request]
  pr --> build[Workers Builds<br/>build, secret scan, preview]
  build --> staging[Merge to staging]
  staging --> test[Deploy to test]
  test --> release[Release pull request<br/>staging to main]
  release --> prod[Deploy to production<br/>GitHub Release and tag]
```

- Work starts on a branch and merges into `staging` after the local gate and the pull request checks pass. `staging` deploys to test.
- A release pull request promotes `staging` to `main`, which deploys to production. It needs the owner's explicit approval.
- While the builds run on Cloudflare Workers Builds, production rebuilds the same source tree that was tested on `staging`.
- **MVP mode (ADR-0018):** the tests run only in each repository's local gate, and its evidence goes on the pull request. Cloudflare Workers Builds builds, scans for secrets, publishes the preview, and deploys. The GitHub workflows stay as a manual failover. Since 2026-12-06 the Android native build runs again on GitHub Actions, while the app's web and its over-the-air update stay on Workers Builds.
- SonarCloud is paused in every repository since 2026-11-19.
- Releases follow Semantic Versioning. Each production deploy creates a GitHub Release and a tag, with notes from the changelog (ADR-0004).

The gates of each component are on the [Quality overview](../quality/overview.md).

## Data ownership

| Data | Owner | Rule |
|------|-------|------|
| The schema | The database repository | SQL migrations are the only source. The API generates its client from them and never changes the schema. Migrations run before the API deploys and follow expand and contract, so the old and the new API version both work during a release (ADR-0009) |
| Accounts, sessions, profiles | The API, in PostgreSQL | Each account has a UUID, and sensitive queries filter by it. Passwords are stored only as salted hashes; passkey private keys are never stored |
| Design tokens | The design system | No color, font family, or logo is hard-coded outside it (ADR-0010) |
| Website content | The website repository | Files in the repository, in Spanish and English |
| Analytics | The website, behind consent; the app, planned | The website loads Google Analytics and Microsoft Clarity only after the person allows it, and never on the complaints book pages. In the app, third parties would get a pseudonymous analytics ID, never the account ID (ADR-0020) |

## Decisions

| ADR | What it decides |
|-----|-----------------|
| 0002 | One repository per deployable, plus one for governance |
| 0005 | Two environments: `staging` is test and `main` is production |
| 0006 | Cloudflare as the platform |
| 0009 | SQL migrations are the source of the schema |
| 0016 | The API connects through the provider's pooler |
| 0017 | Validate once, deploy on merge, no deploy secrets in pull requests |
| 0018 | CI/CD on Cloudflare Workers Builds, and the MVP mode |
| 0019 | Phase 2: a controlled marketplace pilot |
| 0020 | Measurement by design, behind consent |
| 0022 | Headquarters: one production office for the agent team's events |
| 0023 | Read-only delegated access for AI assistants |

## Related pages

- [Data flow](./data-flow.md)
- [App shell](./app-shell.md)
- [Push notifications](./push.md)
- [Commercial website](./website.md)
- [Quality overview](../quality/overview.md)
- [Security overview](../security/overview.md)
