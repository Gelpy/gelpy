---
sidebar_position: 4
title: Assistant connector
description: The read-only delegated access that lets a person's AI assistant read what the Gelpy app already shows them, by invitation, and how it is gated, checked, and revoked.
---

# Assistant connector

The assistant connector lets a person connect an AI assistant of their choice to their Gelpy account, so that the assistant can read what the Gelpy app already shows that person. The assistant only reads: it never requests, accepts, cancels, rates, or writes anything. The decision is ADR-0023.

:::note Status

In production since release 0.9.0 (2026-12-09), and closed; «Cuentas admitidas» reached the production console with console 0.9.1. Only accounts on the list of admitted accounts can connect, and that list is empty, so no account can connect an assistant yet. Opening it to invited accounts is planned, and needs the owner's approval. This page does not announce it.

:::

## Words used here

| Word | Meaning |
|------|---------|
| Assistant | An AI assistant that the person chooses and connects to Gelpy. Gelpy does not name, endorse, or partner with any assistant |
| Connection | One assistant linked to one Gelpy account, with the permissions the person granted |
| Admitted account | An account that the team added to the list of accounts that may connect an assistant |

## The parts

```mermaid
flowchart LR
  AS[The person's assistant] -->|Authorization| AU[Authorization Worker]
  AU -->|Consent screen| APP[Gelpy app on the web]
  AS -->|Read-only tools| MCP[Connector Worker]
  MCP -->|Delegated request, signed per call| API[Gelpy API]
  API --> DB[(Database)]
```

| Part | What it does |
|------|--------------|
| Authorization Worker | Runs OAuth 2.1: the authorization code with PKCE, and the registration of assistant clients. Its grants are stored only as hashes |
| Gelpy app on the web | Shows the consent screen to the signed-in person |
| Connector Worker | Serves the Model Context Protocol (MCP) over HTTPS with read-only tools. It never touches the database: it calls the API through a private binding between Workers, which never crosses the internet |
| Gelpy API | Checks every delegated request, reads the data, and returns only the allowed fields |

Both Workers live in their own repository, `gelpy-mcp`, and are released with the platform's release train. Their first production release is 0.1.0.

## Connecting an assistant

```mermaid
sequenceDiagram
  participant P as Person
  participant AS as Assistant
  participant AU as Authorization Worker
  participant APP as Gelpy app
  participant API as Gelpy API
  P->>AS: Adds Gelpy to the assistant
  AS->>AU: Starts the authorization (PKCE)
  AU->>APP: Sends the person to the consent screen
  APP->>API: Is this account admitted?
  API-->>APP: Yes or no
  P->>APP: Checks each permission and presses Permitir
  APP->>AU: Consent with the chosen permissions
  AU-->>AS: Authorization code, to the exact registered address only
  AS->>AU: Exchanges the code for tokens
```

- **Consent per permission.** The screen shows the assistant's name and domain, and one checkbox per permission, none checked. «Permitir» stays off until one is checked, and «Cancelar» has the same weight. Only the permissions of the account's own roles are offered.
- **Unverified assistants.** An assistant that registered itself is never shown as recognised, and the screen warns «Gelpy no verificó este asistente».
- **Exact return address.** A code goes only to a return address that exactly matches one the assistant registered. Anything else is refused, and nothing is sent to it.
- **A notice for every new connection**, in the app and by email.
- **One cookie.** The authorization host sets one necessary cookie for 10 minutes while the person connects. The cookie policy lists it.

## What an assistant can read

| Permission | What the assistant reads |
|------------|--------------------------|
| «Leer como Gelpie» (`gelpie:read`) | The Gelper directory and public profiles, their free times and published ratings, the person's own Gelps, favorites, and notices |
| «Leer como Gelper» (`gelper:read`) | The Gelps the Gelper received, the agenda for the next 14 days, the availability, and the plan |
| Either one | The catalog of categories, the person's own profile, and the notices |

### The tools

The connector Worker serves 15 tools, all marked read-only. An assistant sees only the tools of the permissions the person granted: 10 with «Leer como Gelpie», 8 with «Leer como Gelper», and all 15 with both.

| Permission | Tools |
|------------|-------|
| «Leer como Gelpie» | `search_gelpers`, `get_gelper_profile`, `get_gelper_open_slots`, `list_gelper_reviews`, `list_my_gelps`, `get_my_gelp`, `list_my_favorites` |
| «Leer como Gelper» | `list_received_gelps`, `get_received_gelp`, `get_my_agenda`, `get_my_availability`, `get_my_plan` |
| Either one | `list_service_categories`, `get_my_profile`, `list_my_notices` |

Each tool calls one declared read route of the API, tied to one permission.

### What never leaves

- **Only what the app already shows that role.** A Gelper-only account gets no directory, and no permission exists without its role.
- **Never:** any action; the contact data of either party; addresses; photos; the person's own phone and email; passwords, passkeys, codes, or payments.
- **Notes go out as written.** The note of a Gelp reaches the assistant exactly as the person typed it, so anything typed in a note can be read.
- **Text written by people is marked as data**, in separate fields, so an assistant can tell it apart from Gelpy's own answer.

## How the API checks each request

The connector Worker signs a short-lived delegation token for each call to the API. The API accepts a delegated request only when all of these hold:

1. The signature is valid for a known key (`kid`), with the expected issuer and audience.
2. The connection is live, and the account is active and admitted at the moment of the read.
3. The account's roles, read from the database and never from the token, allow the permission.
4. The route is one of the declared read routes, each tied to one permission. Every other route answers 403: deny by default.
5. The answer is cut to a fixed list of fields before it leaves the API.

Each connection also has usage limits per hour and per day. Past a limit, the connection pauses and resumes by itself.

## Who can connect

The API reads `ASSISTANT_CONNECTOR_MODE`, with three values. A missing or unknown value means `off`.

| Value | Who can connect |
|-------|-----------------|
| `off` | Nobody. A new connection is refused, and no account can be admitted. Disconnecting, revocation, expiry, and account deletion keep working |
| `admitted` | Only the accounts on the list of admitted accounts. Production runs this value |
| `open` | Every account. Production does not run it |

- The list of admitted accounts is a table in the production database, read on every request with no cache. An account taken off the list is refused on its next read.
- The team manages it in the console, in «Asistentes › Cuentas admitidas», with the permission `assistants:admit`. No role holds that permission by default. Each admission and removal is audited with who and when, and needs no deploy.
- **By invitation.** When the connector opens, the team admits invited accounts one by one.

## Revocation and expiry

| Who | How | Effect |
|-----|-----|--------|
| The person | Perfil › Seguridad y acceso › «Asistentes conectados» › «Desconectar», after a confirmation | The assistant loses access right away |
| The team | Revokes one connection in the console, with `assistants:revoke` | The same |
| The team | Takes the account off the list of admitted accounts, or deactivates the account | Every connection of the account is refused on its next read |
| Account deletion | Revokes every connection of the account | The same |
| Time | A connection unused for 90 days expires | The assistant has to connect again |

When a connection is revoked, the API's own check fails on the next call, and the API also ends the assistant's grant in the authorization Worker, so the assistant cannot refresh it. What the assistant read before stays with the assistant's provider, which the person chose.

The access token of an assistant lasts 1 hour, and its refresh token ends after 90 days without use.

## What Gelpy keeps

The privacy policy of 2026-12-08 explains it in full. In short: the record of each connection and of the consent, and a log of each read without its content, for 2 years; and the record of each admission, for up to 2 years, deleted with the account.

## Keys and secrets

Secret values never appear in code, docs, logs, or tickets. These are the names:

| Name | Where | What it is |
|------|-------|------------|
| `DELEGATION_PRIVATE_KEY` | Connector Worker, secret | The private key that signs delegation tokens (Ed25519) |
| `DELEGATION_KEY_ID` | Connector Worker, setting | The `kid` of the key in use |
| `DELEGATION_PUBLIC_KEYS` | API Worker, secret | The set of public keys that the API accepts, by `kid` |
| `DELEGATION_ISSUER` | Both, setting | The expected issuer of delegation tokens |
| `ASSISTANT_CONNECTOR_MODE` | API Worker, setting | `off`, `admitted`, or `open` |

Production has its own key pair, never shared with test. The rotation and the incident steps are in the [connector runbook](./assistant-connector-runbook.md).

## Not there yet

- The opening to invited accounts, after its legal conditions are met and the owner approves it.
- The website page about assistants, which stays off until the opening.

## Related pages

- [Connector runbook](./assistant-connector-runbook.md)
- [Security overview](./overview.md)
- [Identity and sign-in](./identity.md)
- [Admin console](../product/console.md)
