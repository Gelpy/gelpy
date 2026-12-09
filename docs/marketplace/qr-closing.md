---
sidebar_position: 7
title: QR closing
description: How a confirmed Gelp closes with a one-use QR code or a 6-digit code.
---

# QR closing

At the end of the service, the Gelper shows a one-use QR code and a 6-digit code. The client scans the QR or types the code, the Gelp closes, and the rating opens.

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only.

:::

```mermaid
sequenceDiagram
  participant GP as Gelper's app
  participant G as Gelpy API
  participant C as Client's app
  GP->>G: Asks for a closing code
  G-->>GP: A QR token and a 6-digit code, valid for 15 minutes
  C->>GP: Scans the QR or reads the code
  C->>G: Sends the token or the code
  G-->>C: The Gelp is closed; rating opens
```

## For developers

### `POST /api/v1/bookings/:id/closure-code`

Called by the Gelper.

- Returns a token and a code, valid for 15 minutes. Both are stored only as hashes.
- A new code voids the old one. Asking while a code is live returns the same code.

### `POST /api/v1/bookings/:id/close`

Called by the client.

- Only a confirmed Gelp can close, and it closes once.
- The Gelper sending their own code gets 403.
- An expired, used, or wrong code answers 400 `CLOSURE_CODE_INVALID`.
- 5 wrong attempts void the code.

## Related pages

- [Bookings](./bookings.md)
- [Rating](./rating.md)
