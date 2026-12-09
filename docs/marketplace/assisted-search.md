---
sidebar_position: 3.5
title: Assisted search
description: How the assisted search turns a client's words into one trade of the catalog, what it sends to the AI model and what it never sends, its limits, and its fallbacks.
---

# Assisted search

A client writes what they need in their own words, and the assisted search suggests one trade of the active catalog. The app then opens the Gelpers of that trade.

:::note Status

In production, behind its switch in the console's «Plataforma».

:::

## The flow

```mermaid
sequenceDiagram
  participant A as App (Inicio)
  participant API as API container
  participant R as Relay in the API Worker
  participant M as AI model (Anthropic)
  A->>API: The text and the selected address
  API->>API: Checks the switch, the client type, and the limits
  API->>API: Trims to 200 characters, removes emails and runs of 7 or more digits
  API->>R: The cleaned text and the active catalog
  R->>M: Request with the provider key, which only the relay holds
  M-->>R: One category code, or no match
  R-->>API: The answer
  API->>API: Checks the code against the active catalog
  API->>API: Writes the search record, never the text
  API-->>A: A category, or no match
  A->>A: Opens the Gelpers of that trade, or Explorar
```

- The box sits at the bottom of Inicio, for the client type only. A line under it says, before anything is sent, that the text goes to an AI service.
- The app shows a «Gelping…» loader while it waits.
- The model is an AI model from Anthropic, asked for a structured answer: one code of the active catalog, or no match.
- The provider key lives only in the relay of the API Worker. It never reaches the API container.

## What is sent, and what is not

| Sent to the model | Never sent |
|-------------------|------------|
| The text, 1 to 200 characters after trimming, with emails and runs of 7 or more digits removed | The account id, the name, the email, or the phone |
| The active catalog of trades | The address, the district, or the location |
| | The IP address |

- The rest of the text goes as the client typed it, so a name written in the search reaches the model.
- Inference is global, with no region pinned, so the privacy policy says «Estados Unidos y otros países».
- Anthropic does not train on the text. It keeps it for 30 days at most, or up to 2 years if its systems flag it for breaking its usage policies.

## What Gelpy keeps

- **Never the text.** It is not stored in the database, the logs, the audit, or an error report.
- **One record per search that reached the model**, in `assisted_searches`: the client, the district of the selected address or none, the suggested category or none, a closed result (`matched`, `no_match`, or `error`), and the date and time.
- The record is kept while the account exists, and deleted with it.
- A search stopped by the switch or a limit leaves no record and sends nothing.

## Limits and fallbacks

| Situation | Answer | What the app does |
|-----------|--------|-------------------|
| The switch is off | A code the app maps to its own filter | Filters the catalog on the device; nothing leaves |
| A limit per client per hour, or the global limit per day, is reached | 429 `RATE_LIMITED`, with `retry-after` | The same on-device filter |
| The model refuses, times out (about 8 seconds), or answers a code outside the catalog | No match, never a 500 | Opens Explorar to pick a category |
| The account has no client type | 403 `CLIENT_REQUIRED` | — |
| The marketplace mode is `off` | 404 | The coming-soon screen |

The limits are configurable, and the team turns the switch on or off with `PUT /api/v1/admin/platform-settings/assist`, with `platform:manage`. Each change writes one audit row. `GET /api/v1/config` tells the app whether the switch is on.

## Quality

A fixed set of 40 fictitious requests in Peruvian Spanish, each with its expected trade, measures the model: it has to get at least 36 right, or answer no match where none fits.

## Not there yet

- Reserving the search quota before calling the model.
- Showing Gelpers the searches per trade and district.

## Related pages

- [Categories](./categories.md)
- [Directory and photos](./directory-photos.md)
- [Marketplace overview](./overview.md)
