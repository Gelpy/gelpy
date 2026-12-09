---
sidebar_position: 1
title: Marketplace overview
description: How the Phase 2 marketplace fits together, its modules, its permissions, the marketplace mode, and what remains before the public launch.
---

# Marketplace overview

Phase 2 is the marketplace: a Gelpie finds a Gelper near home, asks for a Gelp, meets the Gelper, closes the Gelp with a QR code, and both rate each other. This section is for developers: it shows how the modules fit together, who may do what, and what remains before the public launch.

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28). Since release 0.8.0 (2026-12-08) the marketplace mode is a switch in the admin console, and the team set it to `on` that day. Gelpy is in pre-launch and has no customers: sign-up is by invitation only, and the website is not promoted.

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
| Categories | The catalog of trades and services | [Categories](./categories.md) |
| Assisted search | The client's words become one trade, through an AI model | [Assisted search](./assisted-search.md) |
| Directory and photos | Explorar, the public profile, client addresses, and work photos | [Directory and photos](./directory-photos.md) |
| Bookings | «Solicitar Gelp», the states of a Gelp, and its notices | [Bookings](./bookings.md) |
| Contact | The phone and email, shown only in a confirmed Gelp | [Contact reveal](./contact.md) |
| QR closing | A one-use code that closes the Gelp | [QR closing](./qr-closing.md) |
| Rating | Stars and a reviewed comment from each party | [Rating](./rating.md) |
| Comment review | The states of a comment, and the AI review with a person as the fallback (in progress) | [Comment review](./comment-review.md) |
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

Since release 0.8.0 (2026-12-08), the marketplace mode is a platform setting in the console's «Plataforma», next to sign-up, sign-in, and the assisted search. Before that release it was a startup variable of the API, and a change needed a deploy.

| Position | Who reaches the marketplace |
|----------|-----------------------------|
| `off` | Nobody. Every user-facing marketplace route answers 404, and `/api/v1/me` carries `features.marketplace: false`, so the app shows a coming-soon screen |
| `invited` | Only users with an active invitation. The public routes without a session work |
| `on` | Every signed-in user |

- The API reads the mode from the database on every request, with no cache. If it cannot read it, the mode is `off`.
- `GET /api/v1/admin/platform-settings` returns it, and `PUT /api/v1/admin/platform-settings/marketplace` changes it. Each change writes an audit row, `platform.marketplace_mode_changed`, with the team member who made it.
- Production has been `on` since 2026-12-08. A change takes effect on the next request, with no deploy.
- The app reads `GET /api/v1/me` once at start, so Inicio knows the marketplace state before it draws.
- Public routes without a session (the root categories, the Gelper list, and a profile by alias) show no contact and are rate-limited. They work while the mode is not `off`. A Lite profile asks the visitor to sign in. Cards show «Pro» or «Lite» badges, and the badge does not change the order.

## Before the public launch

Gelpy is in pre-launch: sign-up is by invitation only, and the website is not promoted. Before the public launch, Gelpy completes these conditions:

1. A lawyer approves the privacy policy, the terms, the cookies page, and the complaints book in writing. Until then the legal pages carry the notice «Borrador en revisión».
2. The data banks are registered with the data-protection authority, and the privacy policy shows the registration code.
3. The complaints book answers in production. This one is met: it has answered since 2026-11-15.

## Permissions

Each console module needs its permission, and answers 403 without it.

| Area | Permissions |
|------|-------------|
| Complaints book | `claims:read`, `claims:respond`, `claims:export` |
| Catalog | `categories:read`, `categories:create`, `categories:update`, `categories:delete` |
| Platform settings, including the assisted search and the marketplace mode | `platform:manage` |
| Ratings review | `ratings:read`, `ratings:read_comments`, `ratings:moderate` |
| Measurement | `pilot:read` |
| Sign-up invitations and plans | `signup_invites:*`, `plans:assign` |
| Account deletion requested by email | `app_users:request_deletion` |

The console menu is grouped in five themes.

## Legal texts and the web session

- **Legal texts.** Each acceptance and consent carries the SHA-256 hash of the text shown, in its language, and the app sends it. A mismatch answers 409 `LEGAL_TEXT_OUTDATED`, and nothing is written.
- **Web session.** The app on the web keeps its session across reloads with a secure cookie, for 30 days without use. The console still asks to sign in on a reload.

## Not there yet

- Revoking a person's marketplace access from the console.
- The website still shows the marketplace as coming soon.

## Related pages

- [Marketplace](../product/marketplace-pilot.md)
- [Admin console](../product/console.md)
- [Architecture overview](../architecture/overview.md)
