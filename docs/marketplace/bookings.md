---
sidebar_position: 5
title: Bookings
description: How a Gelpie asks a Gelper for a Gelp, the states of a booking, what each party sees, and the notices.
---

# Bookings

A client asks a Gelper for help with «Solicitar Gelp». The request stays pending until the Gelper confirms or rejects it; nothing is accepted on its own. Payment is outside Gelpy: the client pays the Gelper directly.

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only.

:::

## For users

«Solicitar Gelp» has two steps:

1. **What you need**: a required note of 20 to 500 characters, and up to 4 photos, compressed on the device.
2. **When and where**: a day up to 60 days ahead, one of the Gelper's times, and an address.

- A normal Gelp needs 2 hours of notice. An emergency, a start within 2 hours, is built but off; it is turned on trade by trade.
- «Mis Gelps» has tabs for active and past Gelps. The past tab filters by status, district, and month.
- A pending Gelp whose start has passed shows as expired. The same request sent again returns the existing pending Gelp; a different request while one is pending answers 409 `BOOKING_ALREADY_PENDING`.
- For each event (requested, urgent, confirmed, rejected, or cancelled by either side), both parties get a push, an email, and a notice in the bell.

## States

The main paths of a Gelp:

```mermaid
stateDiagram-v2
  [*] --> pending: Solicitar Gelp
  pending --> confirmed: The Gelper confirms
  pending --> rejected: The Gelper rejects
  pending --> cancelled: The client cancels
  confirmed --> cancelled: Either side cancels
  confirmed --> closed: QR closing
  rejected --> [*]
  cancelled --> [*]
  closed --> [*]
```

## For developers

### Data

- `bookings` holds the client, the Gelper, the category, the district, the date and time, the address, the note, the status, the origin, and the exact `origin_channel`.
- The states are `pending`, `confirmed`, `rejected`, `cancelled`, and `closed`. Booking views carry `confirmedAt` and `startPassed`, computed on the server.

### Routes

| Route | What it does |
|-------|--------------|
| `POST /api/v1/bookings` | Creates a booking. It needs an `Idempotency-Key` header: the same key returns the same booking, and CORS allows the header. A missing note answers 400 `BOOKING_NOTE_REQUIRED` |
| `GET /api/v1/bookings` | Lists bookings, filtered by `status`, `party`, and `when` |
| `GET /api/v1/gelpers/:id/slots` | The Gelper's free times |
| Confirm, reject, and cancel | The actions on a booking |

### What each party sees

- The Gelper sees the district and the note before confirming, and the full address only while the Gelp is confirmed.
- A cancelled, rejected, or unanswered Gelp never shows the address or the contact.
- A confirmed Gelp blocks the Gelper's time for their minimum hours, or 2 hours if unset. A pending one blocks nothing.
- A third party gets 404.
- The request photos are seen only by that Gelper while the Gelp is active, and by the team. They are never public, and the client removes one in one tap.

### Notices

- Push type `booking.updates` is transactional, apart from the promotional `gelpy.news`. It is on by default and the person can switch it off. Its text never carries an address, a phone, an email, or the note.
- Emails carry the approved text, the day, and a button to a fixed app route, with no personal data or id in the link.
- The bell: `GET /api/v1/me/notifications`, `GET /api/v1/me/notifications/unread-count`, and `POST /api/v1/me/notifications/read`. The notices hold no free text or personal data.

## Not there yet

- The end time of a Gelp.
- Pushes in the receiver's language.
- Chat before the Gelper accepts.

## Related pages

- [Contact reveal](./contact.md)
- [QR closing](./qr-closing.md)
- [Notifications](../product/notifications.md)
