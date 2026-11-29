---
sidebar_position: 6
title: Marketplace (in test)
description: What the Phase 2 marketplace does for Gelpies and Gelpers, and what keeps it closed until the launch.
---

# Marketplace (in test)

The marketplace is where a Gelpie finds the right Gelper near home. Gelpy opens it first in a controlled way, with invited people only (ADR-0019).

:::note Status

Built and running in the test environment, not yet released. In production the marketplace is off, and the app shows a coming-soon screen in its place. It opens only after the launch gate is met, and then only for invited people. The team's modules already work in the admin console in production, behind their permissions.

:::

## What it does

| For | What |
|-----|------|
| Gelpers | Build a profile in three steps (their trades and services, a description, and the districts where they work), then add optional details: a reference rate, availability, and photos of their work |
| Gelpers | Confirm or reject each Gelp, close it with a QR code, and rate the client |
| Gelpers | See how clients find the profile, as counts only |
| Gelpies | Browse the open categories, or describe the need and get a suggested trade |
| Gelpies | Save the places where they need help, see the Gelpers of a district, and open a Gelper's public profile |
| Gelpies | Ask for a Gelp, see the Gelper's contact once it is confirmed, and rate the Gelper after the closing |

Payment is outside Gelpy: the client pays the Gelper directly.

## Rules that protect people

- **A complete profile.** A Gelper is listed only with a display name, at least one trade and service, a description, an active district, and a verified phone. A complete profile does not mean a verified person, and the profile never claims a background check.
- **What clients see.** The display name is the first name and the initial of the surname. The public profile never shows a phone, an email, an address, or the full name.
- **The contact.** Each party sees the other's phone and email only after the Gelper confirms the Gelp.
- **Ratings.** Stars and comments appear only after real Gelps close. A comment shows only after the team's review, and it is never withheld for being negative. Profiles show «Nuevo» until the first review.
- **Addresses.** A Gelpie's addresses are never public. On Android, the phone can confirm an address with its location; Gelpy keeps only the date, never the location.
- **Assisted search.** The app sends only the text of the search, and Gelpy removes emails and long numbers from it. An AI service (Anthropic) suggests a trade from the active catalog. Gelpy does not send it the name, the email, or any account data, and does not store the text. The rest of the text goes as typed.
- **Statistics.** A Gelper sees counts only, never who viewed the profile.

## For developers

The [Marketplace](../marketplace/overview.md) section describes each module, its routes, its permissions, the marketplace mode, and the launch gate.

## Related pages

- [What works in production](./overview.md)
- [Admin console](./console.md)
- [Marketplace overview](../marketplace/overview.md)
