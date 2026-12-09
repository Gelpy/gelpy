---
sidebar_position: 1
title: What works in production
description: What works in Gelpy's production environment, where the team tests it before the launch, and what is planned.
---

# What works in production

Gelpy is being built to connect general-services professionals with people who need help at home, with safety and trust. This section describes the product from the point of view of the people who will use it: what they can do, who can do it, and whether it is in production yet.

:::note Status

Gelpy is in pre-launch and has no customers. "In production" means deployed in the production environment, where the team tests it before the launch. Sign-up is by invitation only, and the website is not promoted.

State on 2026-12-09, after release 0.9.0. Only what runs in production is described as available. Everything else is marked as planned, and this section changes when it reaches production.

:::

## Words used here

| Word | Meaning |
|------|---------|
| Gelpie | A person who needs help: the client |
| Gelper | A professional who offers a service |
| Gelp | A request for help from a Gelpie to a Gelper: a booking |
| Team | The Gelpy staff who run the platform from the admin console |

## Where Gelpy runs

| Surface | For whom | In production |
|---------|-------------|---------------|
| The Gelpy app on the web | Gelpies and Gelpers | Since 2026-11-03; app 0.8.0 since 2026-12-09 |
| The Gelpy app on Android | Gelpies and Gelpers | On Google Play's internal testing track since 2026-12-07 (build 0.7.0, package `app.gelpy.android`), for the team's own accounts. It is not public on Google Play. App changes reach it as over-the-air updates for its native build; changes that need a new native build wait for the next one |
| The website | Anyone | Since 2026-11-08; website 0.10.0 since 2026-12-09, with the legal texts dated 2026-12-08 |
| The admin console | The Gelpy team | Since 2026-11-07; console 0.9.1 since 2026-12-09. See [Admin console](./console.md) |

## What works in production today

Accounts and sign-in:

| What | Where |
|------|-------|
| Create an account with an invitation from the Gelpy team: with email and password, confirmed by an email link, or with Google, as a Gelpie, a Gelper, or both | Web |
| Sign in with email and password or with Google, and recover a forgotten password | Web and Android |
| Sign in with a passkey, and create, list, and revoke passkeys | Web |
| Add a phone number and verify it by SMS | Web and Android |
| Link Google to the account from Perfil | Web and Android |
| Unlock the app with a fingerprint or the face | Android |
| Delete the account, with 7 days to cancel. See [Account deletion](../marketplace/account-deletion.md) | Web and Android, the website, or by email |

The marketplace, on since 2026-12-08. See [Marketplace](./marketplace-pilot.md):

| What | Who |
|------|-----|
| Build a public profile in three steps, with work photos, availability, and a plan, Lite or Pro | Gelpers |
| Browse the categories, describe the need in a few words, and find Gelpers near a saved address | Gelpies |
| Ask a Gelper for a Gelp, and confirm or reject it | Gelpies and Gelpers |
| See the other party's contact and address only while the Gelp is confirmed | Gelpies and Gelpers |
| Close the Gelp with a one-use QR code | Gelpies and Gelpers |
| Rate each other, with stars, a comment that the team reviews, and photos | Gelpies and Gelpers |
| See how many times the profile appeared and was opened, as counts | Gelpers |

Notifications: the "Novedades de Gelpy" push on Android, and notices about each Gelp by push, email, and the app's bell. See [Notifications](./notifications.md).

The website has its public pages, the privacy, cookies, and terms pages, the [complaints book](./complaints-book.md), which takes a claim without an account, and the page that explains how to delete an account. The website measures its own use with Google Analytics and Microsoft Clarity only if the person allows it, in "Cookie preferences".

## The legal texts of 2026-12-08

Website 0.10.0 publishes the privacy policy, the terms, and the cookie policy, in Spanish and English, dated 2026-12-08. Each page still carries the notice «Borrador en revisión» (Draft under review) until a lawyer approves it in writing.

- The privacy policy adds a section on connected assistants: what an assistant may read, who receives it, what Gelpy keeps, and how a person disconnects it. It also says what Gelpy keeps about the accounts admitted to connect one.
- The terms add the rules for connected assistants: they only read, and the app's data prevails over what an assistant says.
- The cookie policy adds one necessary cookie of 10 minutes, set by the assistant authorization host when a person starts to connect an assistant.
- Since 2026-12-06 the privacy policy and the terms also cover two-way ratings.

The app records the exact text that each person accepted: each acceptance carries the hash of the text shown, in its language.

## Planned

These capabilities are not in production yet:

- **The assistant connector:** read-only access for an assistant the person chooses, by invitation and for admitted accounts only. It is deployed, and the list of admitted accounts is empty, so no account can connect yet. See [Assistant connector](../security/assistant-connector.md).
- **Automatic review of rating comments by AI**, with the team's review as the fallback. It is being built.
- **The Android app:** passkeys, which the app offers but which do not work yet in the Google Play build; and the public listing on Google Play.
- **Account rules:** adding the other account type from Perfil.
- **Notifications:** a repeated send that goes out only once, and push in the receiver's language.
- **Usage analytics** of the app with Google Analytics and Microsoft Clarity, which turn on only with the person's permission. Other technical and operating data are handled without that permission, as the [privacy policy](https://gelpy.app/en/privacy/) explains.
- **Headquarters**, the office view of the agent team, which runs only in the test console. See [Headquarters](../framework/headquarters.md).

## In this section

- [Accounts and profile](./accounts.md)
- [Notifications](./notifications.md)
- [Admin console](./console.md)
- [Complaints book](./complaints-book.md)
- [Marketplace](./marketplace-pilot.md)
- [Marketplace overview for developers](../marketplace/overview.md)

## Related pages

- [Architecture overview](../architecture/overview.md)
- [Identity and sign-in](../security/identity.md)
- [Quality overview](../quality/overview.md)
