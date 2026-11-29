---
sidebar_position: 1
title: Marketplace overview
description: How the Phase 2 marketplace fits together, its modules, its permissions, the marketplace mode, and the launch gate.
---

# Marketplace overview

Phase 2 builds the marketplace: a Gelpie finds a Gelper near home, asks for a Gelp, meets the Gelper, closes the Gelp with a QR code, and both rate each other. This section is for developers: it shows how the modules fit together, who may do what, and what keeps the marketplace closed until the launch.

:::note Status

Built and running in the test environment, not yet released. In production the marketplace is off: its routes answer 404 until the launch gate below is met. The admin modules and the complaints book work in production behind their permissions.

:::

## Words used here

| Word | Meaning |
|------|---------|
| Gelper | A professional who offers a service |
| Gelpie | A person who needs help: the client |
| Gelp | A booking request. The API, the data model, and the legal texts say "booking" |
| Team | The Gelpy staff who run the platform from the admin console |

Times are Lima time, shown in 12 hours with a.m. and p.m. The app's visible texts no longer say "pilot"; internal names such as the `pilot:*` permissions keep it.

## The modules

| Module | What it does | Page |
|--------|--------------|------|
| Complaints book | A claim or a complaint without an account, answered within 15 business days | [Complaints book](../product/complaints-book.md) |
| Gelper profile | A three-step wizard that builds the public profile | [Gelper profile](./gelper-profile.md) |
| Categories | The catalog of trades and services, and the assisted search | [Categories](./categories.md) |
| Directory and photos | Explorar, the public profile, client addresses, and work photos | [Directory and photos](./directory-photos.md) |
| Bookings | «Solicitar Gelp», the states of a Gelp, and its notices | [Bookings](./bookings.md) |
| Contact | The phone and email, shown only in a confirmed Gelp | [Contact reveal](./contact.md) |
| QR closing | A one-use code that closes the Gelp | [QR closing](./qr-closing.md) |
| Rating | Stars and a reviewed comment from each party | [Rating](./rating.md) |
| Measurement | Counts of use, never who | [Measurement](./measurement.md) |
| Invitations | The sign-up invitation with a plan, Lite or Pro | [Invitations and plans](./invitations.md) |
| Account deletion | The 7-day cancel window, the purge, and «Cuenta eliminada» | [Account deletion](./account-deletion.md) |

## The life of a Gelp

```mermaid
flowchart TD
  P[Gelper completes the profile] --> D[Listed in the directory]
  D --> S[Gelpie finds the Gelper]
  S --> R[Solicitar Gelp: pending]
  R -->|Gelper confirms| C[Confirmed: contact and address shown]
  R -->|Gelper rejects, either side cancels, or the start passes| E[Ends: no contact, no address]
  C --> Q[QR closing: closed]
  Q --> RT[Each party rates the other]
```

## Marketplace mode

The API reads `MARKETPLACE_MODE`, with three values. Any other value means `off`.

| Value | Who reaches the marketplace |
|-------|-----------------------------|
| `off` | Nobody. Every user-facing marketplace route answers 404, and `/api/v1/me` carries `features.marketplace: false`, so the app shows a coming-soon screen |
| `invited` | Only users with an active invitation. A revoked invitation closes access on the next request |
| `on` | Every signed-in user |

- The test environment runs `on`. Production runs `off` until the launch gate is met; then the owner approves `invited` in writing.
- The app reads `GET /api/v1/me` once at start, so Inicio knows the marketplace state before it draws.
- Public routes without a session (the root categories, the Gelper list, and a profile by alias) show no contact and are rate-limited. They work while the mode is not `off`. A Lite profile asks the visitor to sign in. Cards show «Pro» or «Lite» badges, and the badge does not change the order.

## The launch gate

No user enters the marketplace before all three hold:

1. A lawyer has approved the privacy policy, the terms, the cookies page, and the complaints book in writing.
2. The data banks are registered with the data-protection authority, and the privacy policy shows the registration code.
3. The complaints book answers in production.

## Permissions

Each console module needs its permission, and answers 403 without it.

| Area | Permissions |
|------|-------------|
| Complaints book | `claims:read`, `claims:respond`, `claims:export` |
| Catalog | `categories:read`, `categories:create`, `categories:update`, `categories:delete` |
| Platform settings, including the assisted search | `platform:manage` |
| Ratings review | `ratings:read`, `ratings:read_comments`, `ratings:moderate` |
| Measurement and access invitations | `pilot:read`, `pilot:invite`, `pilot:update` |
| Sign-up invitations and plans | `signup_invites:*`, `plans:assign` |

The console menu is grouped in five themes.

## Other changes in test

- **Legal texts.** Each acceptance and consent can carry the SHA-256 hash of the text shown, in its language. A mismatch answers 409 `LEGAL_TEXT_OUTDATED`, and nothing is written. The app does not send the hashes yet.
- **Web session.** The app on the web keeps its session across reloads with a secure cookie, for 30 days without use. The console still asks to sign in on a reload.

## Related pages

- [Marketplace (in test)](../product/marketplace-pilot.md)
- [Admin console](../product/console.md)
- [Architecture overview](../architecture/overview.md)
