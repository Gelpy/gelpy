---
sidebar_position: 6
title: Marketplace
description: How Gelpies find and book Gelpers, and the rules that protect both.
---

# Marketplace

The marketplace is where a Gelpie finds the right Gelper near home, asks for a Gelp, and both rate each other after the work. It opens first as a controlled pilot, with invited people only (ADR-0019). The developer view is in [Marketplace overview](../marketplace/overview.md).

:::note Status

In production. The marketplace shipped with release 0.6.0 (2026-11-28), and the team turned it on on 2026-12-08. Gelpy is in pre-launch: only people with a sign-up invitation have an account.

:::

## What it does

| For | What |
|-----|------|
| Gelpers | Build a profile in three steps (their trades and services, a description, and the districts where they work), then add availability, work photos, and optional details such as a reference rate |
| Gelpers | Confirm or reject each Gelp, and close it with a QR code |
| Gelpers | See how clients find the profile: how many times it appeared and was opened, as counts only |
| Gelpies | Browse the open categories, see the Gelpers of the district of a saved address, and open a Gelper's public profile |
| Gelpies | Save the places where they need help, such as home or the office |
| Gelpies | Describe the need in a few words and get a suggested trade |
| Gelpies | Ask a Gelper for a Gelp with «Solicitar Gelp»: a note, up to 4 photos, a day, a time, and an address |
| Both | Rate each other after the closing, with stars, a comment, and photos |

Payment is outside Gelpy: the client pays the Gelper directly. The team turns the assisted search on or off in the console.

## Finding and booking a Gelper

```mermaid
flowchart TD
  I[Inicio in Gelpie mode] --> E[Explorar by category]
  I --> B[Describe the need]
  B --> M{A trade suggested?}
  M -- Yes --> LIST
  M -- No --> E
  E --> C[Pick a category]
  C --> LIST[Gelpers of the selected address's district]
  LIST --> PR[Public profile]
  PR --> R[Solicitar Gelp]
  R --> CF[The Gelper confirms]
  CF --> Q[QR closing]
  Q --> RT[Both rate each other]
```

## Rules that protect people

- **A complete profile.** A Gelper is listed only with a display name, at least one trade and service, a description, an active district, and a verified phone. A complete profile does not mean a verified person, and the profile never claims a background check.
- **What clients see.** The display name is the first name and the initial of the surname, or the first name only. The public profile shows the trades, the services, the description, the districts, and, only when set, the optional details. It never shows a phone, an email, an address, or the full name.
- **The photo.** A Gelper can show the account's Google photo only by checking a box, and can uncheck it at any time. Gelpy keeps no copy.
- **Honest ratings.** Profiles show that they are new until ratings exist. No stars, averages, or job counts are invented. A comment shows only after the team reviews it, and it is never withheld for being negative.
- **The contact.** The phone, the email, and the full address show only to the two parties of a confirmed Gelp, and never before or after.
- **Addresses.** A Gelpie's addresses are never public. On Android, the Gelpie can confirm an address with the phone's location: the phone compares it with the address, and Gelpy only receives that they match and the date, never the location.
- **Assisted search.** The app sends only the text of the search, and Gelpy removes emails and long numbers from it. An artificial intelligence service (Anthropic) suggests a trade from the active catalog. Gelpy does not send it the name, the email, or any account data. Gelpy does not store the text. Anthropic deletes it within 30 days at most, or within up to 2 years if its systems flag it for breaking its usage policies. A notice under the search box says that the text goes to an AI service before anything is sent.
- **Statistics.** A Gelper sees counts only, never who viewed the profile.

## Related pages

- [What works in production](./overview.md)
- [Marketplace overview](../marketplace/overview.md)
- [Accounts and profile](./accounts.md)
- [Architecture overview](../architecture/overview.md)
