---
sidebar_position: 10
title: Invitations and plans
description: The sign-up invitation with a plan, the two Pro types, what happens when a plan ends, and the access invitations.
---

# Invitations and plans

There is one invitation: the sign-up invitation, in the console under Acceso > Invitaciones. It carries a plan, Lite or Pro. A Gelper gets the chosen plan; a client gets Gelpie Lite. An existing account accepts it in the app with «Aceptar».

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only. The console module works behind its permissions.

:::

## For users

- The email carries the plan line, such as `por {n} meses` for a free Pro.
- Every sign-in from an invitation, for an email that already has an account, ends on «Aceptar».
- Pro is by invitation only. Max and Gelpie Pro are coming soon.

### The two Pro types

| Type | What it gives |
|------|---------------|
| Embajador | Free Pro for the months assigned, with notices 30 and 7 days before it ends |
| Invitado | Free Pro for one year. While paid Pro is not open, it continues until Gelpy writes 30 days ahead |

- When a plan ends, it drops to Lite, with no automatic charge.
- «Tu plan» shows the plan table, the items coming soon, and «Termina pronto» within 30 days of the end.

## For developers

### Sign-up invitations

- They live in `signup_invitations`, and the console needs `signup_invites:*`. Assigning Pro also needs `plans:assign`.
- Routes: `/api/v1/admin/signup-invitations`, `POST /api/v1/auth/invitations/check`, and `POST /api/v1/me/invitations/accept`.
- Accepting answers `accepted`, `already_has`, `expired`, `revoked`, or `wrong_account`, without revealing the invited email.
- Accepting starts the plan and the marketplace access in one transaction. Plans do not stack.

### Plans

- The plan lives on the profile: `lite`, `pro`, or `max`, with the type, the months, and the end.
- A plan past its end reads as Lite when it is read; no process lowers it.
- Paid Pro waits behind a switch, `pro_payments_open`, which is false for now.
- `/api/v1/me` carries the plan, its end, and what is active.

### Access invitations

The older separate access invitations are gone: their console routes were removed, and the sign-up invitation now carries the marketplace access.

## Not there yet

- Revoking a person's marketplace access from the console.
- Deleting the older access-invitation rows.
- Deleting sign-up invitation rows after 2 years.

## Related pages

- [Marketplace overview](./overview.md)
- [Accounts and profile](../product/accounts.md)
- [Admin console](../product/console.md)
