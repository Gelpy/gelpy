---
sidebar_position: 6
title: Contact reveal
description: When each party of a Gelp sees the other's phone and email, and how the reveal is protected.
---

# Contact reveal

Each party sees the other's verified phone and email only after the Gelper confirms the Gelp.

:::note Status

Built and running in the test environment, not yet released. In production the marketplace is off.

:::

## For users

- In a confirmed Gelp, the app shows the other party's name, phone, and email, with «Llamar» and «Escribir correo».
- From the closing on, only the name and the district remain.

## For developers

| Booking state | `GET /api/v1/bookings/:id/contact` |
|---------------|-------------------------------------|
| `confirmed` | The name, the verified phone, and the verified email |
| `pending`, `rejected`, or `cancelled` | 403 `CONTACT_NOT_AVAILABLE` |
| A third party asks | 404 |

- Each reveal is audited, without the phone or the email.
- The app never caches the contact.
- An unverified email is never shown.
- Phones, emails, and addresses are never public.

## Related pages

- [Bookings](./bookings.md)
- [QR closing](./qr-closing.md)
- [Security overview](../security/overview.md)
