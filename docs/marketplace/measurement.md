---
sidebar_position: 9
title: Measurement
description: How the team reads the use of the marketplace in counts only, and what a Gelper sees about their profile.
---

# Measurement

The team reads how the marketplace is used, in counts only. A Gelper sees how clients find the profile, never who.

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only. The console modules work behind their permissions.

:::

## In the console

- «Panel del marketplace» shows six weekly blocks (this week, the previous week, and an 8-week trend), filtered by trade and district.
- «Medición del piloto» marks each Gelp as induced or organic.

| Route | Permission | What it does |
|-------|------------|--------------|
| `GET /api/v1/admin/pilot/metrics` | `pilot:read` | Per origin and week: the bookings, the confirmations, the median response time, and the QR closings against the confirmed Gelps |
| `PUT /api/v1/admin/bookings/:id/origin` | `pilot:update` | Marks a Gelp as induced or organic |
| `GET /api/v1/admin/marketplace/dashboard` | `pilot:read` | The marketplace panel |

## What is recorded

- **The channel of each Gelp.** Each Gelp stores an exact `origin_channel`: the directory, a shared link, or the assisted search. It is written once.
- **Daily totals with no account.** One row per Lima day, kind, trade, and value from a closed list, with no account, id, time of day, or free text. Requests from the team and from testers are not counted.
- **Directory events.** `directory_events` records `category_view`, `gelper_impression`, and `profile_view`, at most once per client, target, and Lima day.
  - The rows are deleted with either account.
  - A Gelper's views of their own profile never count.
  - No search text or contact is stored.
  - The directory is served only to accounts with the client type; others get 403 `CLIENT_REQUIRED`.

## What a Gelper sees

`GET /api/v1/gelper/stats` returns this Lima month and the previous one:

- «te vieron»: once per client and day.
- «abrieron tu perfil».
- The people who searched each of the Gelper's trades.

Lite sees the summary, and Pro sees the detail.

## Not there yet

- Purging the directory events after a retention term, which waits for the lawyer.

## Related pages

- [Marketplace overview](./overview.md)
- [Invitations and plans](./invitations.md)
- [Admin console](../product/console.md)
