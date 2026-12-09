---
sidebar_position: 4
title: Admin console
description: Who enters the Gelpy admin console, what it does today, and what is planned.
---

# Admin console

The admin console is where the Gelpy team runs the platform. It is a web app for the team only, not for Gelpies or Gelpers.

:::note Status

In production since 2026-11-07. Console 0.9.1 is in production since 2026-12-09. The marketplace modules arrived with release 0.6.0 (2026-11-28), the request of an account deletion by email with 0.7.0 (2026-12-08), the marketplace switch with 0.8.0 (2026-12-08), and «Asistentes › Cuentas admitidas» with 0.9.1 (2026-12-09). The planned items are at the end of this page.

:::

## Who enters

- Only Google accounts of the Gelpy company organization. The console has no email and password sign-in.
- An app account cannot use the console.
- An account outside the organization is refused. An organization account without a role sees a request to ask the Super admin for one. Console sign-in never creates accounts.
- The console keeps its session only in the open page, so a reload asks to sign in again.

```mermaid
flowchart TD
  A[Sign in with Google] --> B{Account of the Gelpy organization?}
  B -- No --> X[This account is not Gelpy's]
  B -- Yes --> C{A team member with a role?}
  C -- No --> NO[Ask the Super admin for a role]
  C -- Yes --> S[Console session]
  S --> M[Menu with the allowed modules]
```

## What it does today

The menu has five groups: Inicio; Marketplace; Personas; Atención; and Administración.

| Group | Module | What it does |
|-------|--------|--------------|
| Marketplace | Calificaciones | Reviews the ratings in both directions: publishes or withholds a comment, leaves a rating out of an average, deletes a comment and keeps its stars, and shows a rating's photos. See [Rating](../marketplace/rating.md) |
| Marketplace | Fotos de trabajos | Reviews the Gelpers' work photos and their titles, reported photos first, and removes one. See [Directory and photos](../marketplace/directory-photos.md) |
| Marketplace | Categorías, Funciones | The catalog: the trades and services, the details of the work, and which trades admit emergencies. See [Categories](../marketplace/categories.md) |
| Marketplace | Panel del marketplace | The measurement of the marketplace, as counts only. See [Measurement](../marketplace/measurement.md) |
| Marketplace | Proveedores | The register of the outside services that Gelpy pays for or uses |
| Personas | Usuarios del app | Finds an app account by its exact email, shows its plan, and deactivates or activates it with a reason after a confirmation. «Pedir borrado» records an account deletion asked by email. See [Accounts and profile](./accounts.md) and [Account deletion](../marketplace/account-deletion.md) |
| Personas | Invitaciones | Invites a person to create an app account while sign-up is closed, with a plan, and resends or revokes an invitation. See [Invitations and plans](../marketplace/invitations.md) |
| Atención | Libro de Reclamaciones | Reads, answers, exports, and prints each claim, resends an answer email that could not be sent, and registers a claim that arrived by email. See [Complaints book](./complaints-book.md) |
| Atención | Push: Enviar, Historial | Writes and sends a push after a confirmation, and lists each send with its delivery counts. See [Notifications](./notifications.md) |
| Administración | Acceso | The Super admin decides who on the team enters the console, builds roles from permissions, and gives them to team members. Only the Super admin sees this module |
| Administración | Plataforma | Opens or closes sign-up, pauses the app's sign-in for maintenance, turns the assisted search on or off, and sets the marketplace mode (`off`, `invited`, `on`). See [Marketplace overview](../marketplace/overview.md) |
| Administración | Idiomas de la app | The languages of the app |
| Administración | Asistentes › Cuentas admitidas | The list of accounts allowed to connect an assistant, with who added each and when. The list is empty, and its permission, `assistants:admit`, is held by no role. See [Assistant connector](../security/assistant-connector.md) |

Each person sees only the modules and the actions that their roles allow; a module without the permission says so. Each send and each change records who made it, and no log or audit record holds an email.

## Planned

- **Automatic review of rating comments by AI**, with the team's review as the fallback, and its switch in «Plataforma». It is in progress. See [Comment review](../marketplace/comment-review.md).
- **Revoking a person's marketplace access.**
- **Headquarters:** the office view of the agent team runs only in the test console. The production console does not read it. See [Headquarters](../framework/headquarters.md).

## Related pages

- [What works in production](./overview.md)
- [Identity and sign-in](../security/identity.md)
- [Push notifications](../architecture/push.md)
