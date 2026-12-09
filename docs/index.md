---
slug: /
sidebar_position: 1
title: Introduction
---

# Gelpy Engineering

Gelpy is being built to connect general-services professionals with people who need help, with safety and trust. Gelpy is in pre-launch and has no customers. "In production" means deployed in the production environment, where the team tests it before the launch. Sign-up is by invitation only, and the website is not promoted.

This site holds Gelpy's public engineering documentation. It covers what works in production, high-level architecture, data flow, quality, security posture, and the engineering method. Phase 1 built the application base, and Phase 2 adds the marketplace.

## Start here

- [What works in production](./product/overview.md): what works in the production environment today, and what is planned.
- [Marketplace overview](./marketplace/overview.md): the Phase 2 marketplace, its modules, its permissions, and its switch. It is on in production since 2026-12-08.
- [Assistant connector](./security/assistant-connector.md): read-only delegated access for a person's assistant, by invitation, and its runbook.
- [Architecture overview](./architecture/overview.md): components, platform, environments, and release flow.
- [Data flow](./architecture/data-flow.md): how requests and data move through the system.
- [App shell](./architecture/app-shell.md): navigation, onboarding, languages, and themes in the app.
- [Security overview](./security/overview.md): security posture and data-handling rules.
- [Identity and sign-in](./security/identity.md): registration, sign-in, the admin console, and identity data.
- [Quality overview](./quality/overview.md): how every change is tested and checked before production.
- [Agentic framework](./framework/overview.md): the working method that builds Gelpy, with one human owner and a team of AI agents.
- [Documentation rules](./contributing/documentation-rules.md): how these docs grow and what may be published.

## How this site works

- The `docs/` folder in the [Gelpy/gelpy](https://github.com/Gelpy/gelpy) repository is the source.
- English is the default language. Spanish pages live under `i18n/es`.
- Every merge to `main` builds and publishes the site, and mirrors these pages into the repository's wiki. The build fails on any broken link.

## Who leads this work

**Edgardo Gutierrez**, Co-founder, CTO, and Forward Deployed Engineer (FDE). He leads Gelpy's engineering.

Website: [edgardo-gutierrez.com](https://edgardo-gutierrez.com)

Gelpy is a product of Analytic's & Code Associates S.A.C.
