---
sidebar_position: 3
title: Categories
description: The three-level catalog of trades and services, how clients browse it, and the assisted search.
---

# Categories

Trades are rows in the database, in three levels: root, trade, and service. The seed has 6 roots, 27 trades, and 135 services, and the team manages them from the console.

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only. The catalog works in the admin console behind its permissions.

:::

## For users

- Inicio, in Gelpie mode, shows the six roots as cards with icons. An open root opens Explorar; the others show «Abre pronto». On the seed, only Hogar is open.
- Explorar shows the active categories, with a search box that filters on the device and ignores accents. That search text is never sent or stored.
- Each trade has a description of 1 to 120 characters, in Spanish and English, that says what it includes and what it leaves out.

### Assisted search

A box at the foot of Inicio. The client writes what they need, «Gelping…» shows, and the list of the suggested trade opens. With no match, an error, a limit reached, or the switch off, it falls back to the filter on the device.

```mermaid
sequenceDiagram
  participant A as App
  participant G as Gelpy API
  participant M as AI model
  A->>G: The text of the search
  G->>G: Keeps it to 200 characters at most, without emails or long numbers
  G->>M: The text and the active catalog
  M-->>G: One category code, or no match
  G->>G: Checks the code against the catalog
  G-->>A: The suggested trade, or a fallback
```

## For developers

### Data

`categories` holds the parent, the code, the names and descriptions in Spanish and English, `active`, `accepts_gelpers`, `allows_emergencies` (trades only, false by default), the `icon` key, the order, and a logical delete.

### Routes

| Route | What it returns |
|-------|-----------------|
| `GET /api/v1/catalog/categories` | The active categories |
| `GET /api/v1/catalog/roots` | The roots, each with its state: `open` or soon |
| `GET /api/v1/catalog/roots/:id/categories` | The categories of one root |

### Console

- The catalog needs `categories:read`, `categories:create`, `categories:update`, and `categories:delete`.
- Every change is audited with who, when, and the previous value.
- «Admite emergencias» is set per trade.

### Assisted search

- The API sends the client's text and the active catalog to Anthropic's Claude Haiku 5.5. The text has at most 200 characters, with emails and runs of 7 or more digits removed. No account data is sent with it (no name, email, or id) and no district. The rest of the text goes as the client typed it, so a name written in the search reaches the model.
- The model must answer one active category code or "no match", and the API checks the answer against the catalog.
- The text is never stored or logged.
- A first-party record keeps who searched, the district, the suggested category, the result (matched, no match, or error), and the time.
- There are limits per client and per day.
- A switch in «Configuración de la plataforma» turns it on: `PUT /api/v1/admin/platform-settings/assist`, with the permission `platform:manage`. It is off by default.

## Not there yet

- Reserving the search quota before calling the AI provider.
- Showing Gelpers the searches per trade and district.

## Related pages

- [Marketplace overview](./overview.md)
- [Gelper profile](./gelper-profile.md)
- [Directory and photos](./directory-photos.md)
