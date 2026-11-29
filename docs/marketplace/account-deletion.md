---
sidebar_position: 11
title: Account deletion
description: What happens when a person deletes the account, what the purge removes, what the law makes Gelpy keep, and «Cuenta eliminada».
---

# Account deletion

A person can delete the account. Gelpy locks it at once, gives 7 days to cancel, and then removes it for real, keeping only what the law requires.

:::note Status

In test, not yet released. The app screens to request and cancel the deletion are not there yet.

:::

## The flow

```mermaid
flowchart TD
  R[The person confirms the deletion] --> L[Sessions end, devices and passkeys are revoked, the Gelper profile hides, the account is locked]
  L --> W{Cancelled within 7 days?}
  W -- Yes --> B[The account comes back]
  W -- No --> E[Record email]
  E --> P[Daily purge removes the account]
```

## What happens at once

After the person confirms:

- Every session ends.
- Devices and passkeys are revoked.
- The Gelper profile hides at once.
- The account is locked.

The person can cancel for 7 days.

## The purge

A daily purge removes the account for real, never later than the 30 days that the privacy policy names. It removes the identities, sessions, passkeys, devices, preferences, the Gelper profile, the photos, the ratings of the account's bookings in both directions, and its own notices.

A record email goes out before the purge. If the purge runs on a later day, a short correction with the real date goes out first.

## What the law makes Gelpy keep

- The proof of consent, kept apart under a key that is not the id, the email, or the phone.
- The record of the request and of its fulfilment.
- The complaints book.
- The account's bookings, for 2 years, locked and detached from the person, with the other party's notices about them.

## «Cuenta eliminada»

In kept bookings, in the console, and in the other party's notices, the deleted person reads as «Cuenta eliminada», with no name, comment, or stars. Each booking view says, per party, whether that party was deleted.

## Not there yet

- The app screens to request and cancel the deletion, which wait on design.
- How the app draws a deleted party, which is in review.

## Related pages

- [Accounts and profile](../product/accounts.md)
- [Bookings](./bookings.md)
- [Security overview](../security/overview.md)
