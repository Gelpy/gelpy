---
sidebar_position: 5
title: Complaints book
description: The virtual Libro de Reclamaciones of Gelpy, as Peruvian law asks.
---

# Complaints book

Because it will serve consumers online too, Gelpy has a virtual Libro de Reclamaciones, as Peruvian law asks. It is a form on the website that anyone can use, and a module in the admin console where the team answers.

:::note Status

In production since 2026-11-15: the form on the website, the receipt, the emails, and the module in the admin console. The app on the web links to it; the Android app gets the links with its next build.

:::

## Who can do what

| Action | Anyone | Team |
|--------|--------|------|
| File a claim (a reclamo or a queja), without an account | Yes | — |
| Get a receipt with a number, and a copy by email. If the copy cannot be sent, the receipt on screen says so and asks the person to print or save it | Yes | — |
| Read, answer, export, and print the claims, and resend an answer email that could not be sent | — | Yes, with the permission |

## The flow

```mermaid
sequenceDiagram
  participant C as Consumer
  participant W as Form on the website
  participant G as Gelpy
  participant T as Team
  C->>W: Fills in the claim and accepts
  W->>G: Sends the claim
  G->>G: Gives it the next number and its due date
  G-->>W: Receipt with the number, the date, and the data
  G-->>C: Copy by email
  T->>G: Opens the claim in the console
  T->>G: Writes and confirms the answer
  G-->>C: Answer by email
```

## How it works

- The form is on the website, in Spanish (`/libro-de-reclamaciones/`) and English (`/en/complaints-book/`), and needs no account. The page defines a reclamo and a queja, and shows the provider's data and a notice.
- The form asks for the data that the regulation (DS 011-2011-PCM) lists: the claimant's identity and contact details, what was contracted, the detail of the claim, and the request. For a minor, the guardian's name, address, phone, and email are all required; for an adult, they must all be empty.
- Every claim passes a Cloudflare Turnstile anti-bot check.
- The submit gives up after 45 seconds, shows a retry, and keeps the fields. With JavaScript off, a notice explains how to reach the provider. The receipt screen warns before it is lost.
- Each claim gets a correlative number for its year. The receipt shows the number, the date, the due date of the answer, and the data sent. It can be printed or saved as PDF.
- If the copy by email fails, Gelpy retries it on its own, up to 3 times.
- Gelpy answers within 15 business days, by email. Filing a claim does not stop the consumer from going to Indecopi, the consumer protection authority.
- A filed claim cannot be deleted or changed: only its status and its answer change. Claims are kept for at least 2 years, as the regulation asks.
- In the console, the list shows each claim's number, date, type, status, and business days left, and marks the claims that are due soon or overdue. An answer needs a confirmation, and once sent it cannot be edited. If the answer email could not be sent, the claim says so, and a team member who answers claims can resend it.
- The link appears on the website's home page and footer, on the app's welcome, sign-in, and Inicio screens, and on the two onboarding screens. The app opens the page in the browser.
- The complaints book does not depend on the marketplace: it works whether the marketplace is on or off.

## Personal data

- Only team members with the permission see a claim's personal data, in the console. Only `claims:read` sees the identity document.
- Claim data never goes into the browser's address bar, its storage, or the logs, and the logs never hold the text of a claim.

## For developers

### Data

- The tables `claims` and `claim_responses`, plus tables for the retried copies, a corrected email, an answer by post, and attachments.
- The API role never deletes claims, and the database guards against inconsistent writes.

### Filing a claim

- `POST /api/v1/claims` takes no session and accepts the website origins only.
- A missing field or acceptance answers 400 `VALIDATION_FAILED`. A missing, invalid, expired, reused, or mismatched Turnstile token answers 400 `CAPTCHA_FAILED`.
- The receipt carries the number, the date, the time, and the data sent. The due date is 15 business days later, skipping weekends and Peru's holidays from a list in the code for 2026 and 2027.
- The Turnstile check runs first, then the duplicate check. The same body within 10 minutes, with a fresh valid token, answers 201 with the first receipt and sends no second copy. A retry that resends a token already used answers 400 `CAPTCHA_FAILED` and stores nothing, so a retry needs a new token.
- After 3 copies to one email in 24 hours, the claim is still filed and only the copy is withheld (`copySent: false`). Approved texts exist for a withheld copy and for too many claims from one network.
- The retries of the copy run from a queue on the server, and the console shows «copia no entregada».

### Console

| Route | Permission |
|-------|------------|
| `GET /api/v1/admin/claims` | `claims:read` |
| `GET /api/v1/admin/claims/:id` | `claims:read` |
| `POST /api/v1/admin/claims/:id/response/email` | `claims:respond` |
| The CSV export | `claims:export` |

- Without the permission, a route answers 403.
- An answer records who and when, is sent by email, and cannot change once sent.
- A team member can register a claim that arrived by email, with that email attached.
- The console has the list, with the business days left and the overdue claims marked; the detail; an A4 print sheet, always light; the answer; the export; «Reenviar el correo»; and the guardian's data.

### Gates

- Every API deploy checks the CORS preflight of the claims route, and expects 204 allowing `POST`.
- Transactions allow time for a cold database connection.

## Not there yet

- The purge after the 2-year term, which waits for the lawyer's term.
- A standard answer on one A4 page.
- Filtering and paging the console list on the server. Today the list stops at 5,000 claims, with a notice.
- The inventory of data banks, which waits for the owner's registration with the data-protection authority.

## Related pages

- [What works in production](./overview.md)
- [Admin console](./console.md)
- [Commercial website](../architecture/website.md)
- [Marketplace overview](../marketplace/overview.md)
