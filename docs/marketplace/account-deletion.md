---
sidebar_position: 11
title: Account deletion
description: What happens when a person deletes the account, what the purge removes, what the law makes Gelpy keep, and «Cuenta eliminada».
---

# Account deletion

A person can delete the account. Gelpy locks it at once, gives 7 days to cancel, and then removes it for real, keeping only what the law requires.

:::note Status

In production end to end since 2026-12-08: the app screens to request and cancel since app 0.7.0 (2026-12-07), the request by email through the admin console since console 0.7.0, and the website's page since website 0.9.0 (2026-12-08).

:::

## Three ways to ask

| Where | How |
|-------|-----|
| The app | Perfil › «Borrar mi cuenta». The person confirms within 10 minutes |
| The website | `/borrar-cuenta/` and `/en/delete-account/` explain what is deleted and what is kept, for people without the app, and how to ask by email. Google Play links to this page |
| By email, through the console | A team member with `app_users:request_deletion`, a permission no role holds by default, records the request in «Usuarios del app» › «Pedir borrado». Gelpy checks the identity with a code sent to the account's registered email, never with an identity document. The request starts within 3 business days; with no answer in 10 business days it counts as not presented |

Every path ends in the same flow and the same acknowledgement email.

## The flow

```mermaid
flowchart TD
  R[The person confirms the deletion] --> L[Sessions end, devices, passkeys, and the Google link are revoked, upcoming Gelps are cancelled, the Gelper profile hides, the account is locked]
  L --> W{Cancelled within 7 days?}
  W -- Yes --> B[The account comes back]
  W -- No --> E[Record email]
  E --> P[Daily purge removes the account]
```

## What happens at once

After the person confirms:

- Every session ends.
- Devices, passkeys, and the Google link are revoked.
- Upcoming Gelps are cancelled, and the other party gets the notice.
- The photos of the person's requests are deleted for good.
- The Gelper profile hides at once.
- The account is locked.

The person can cancel for 7 days from the link in the acknowledgement email. The cancel page needs a tap: opening the link alone cancels nothing. Cancelling brings the account back, but not the passkeys or the Google link, which the person adds again.

## The purge

A daily purge removes the account for real: never before day 7, by day 8 as the target, and never later than the 30 days that the privacy policy names. It removes the identities, sessions, passkeys, devices, preferences, the Gelper profile, the photos, the ratings of the account's bookings in both directions, and its own notices.

A record email goes out before the purge. If the purge runs on a later day, a short correction with the real date goes out first.

## What the law makes Gelpy keep

- The proof of consent, kept apart under a key that is not the id, the email, or the phone.
- The record of the request and of its fulfilment.
- The complaints book.
- The account's bookings, for 2 years, locked and detached from the person, with the other party's notices about them.

## «Cuenta eliminada»

In kept bookings, in the console, and in the other party's notices, the deleted person reads as «Cuenta eliminada», with no name, comment, or stars. Each booking view says, per party, whether that party was deleted.

## Not there yet

- Refusing a new Gelp with an account whose deletion is pending.
- A line on `/borrar-cuenta/` on how to delete only some data.

## Related pages

- [Accounts and profile](../product/accounts.md)
- [Bookings](./bookings.md)
- [Security overview](../security/overview.md)
