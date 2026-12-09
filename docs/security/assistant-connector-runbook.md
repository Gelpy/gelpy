---
sidebar_position: 5
title: Connector runbook
description: How the team revokes an assistant's access, rotates the delegation keys, and handles a token incident in the assistant connector.
---

# Connector runbook

This runbook is for the team that operates the [assistant connector](./assistant-connector.md). It covers three tasks: revoking access, rotating the delegation keys, and handling a token incident. It names secrets, never their values.

:::note Status

The connector is deployed to production since release 0.9.0 (2026-12-09) and closed: the list of admitted accounts is empty. The incident procedure applies to the connector from its first real connection.

:::

## Rules for every task

- The owner decides. A session or an agent acts only on the owner's decision, and a Worker secret is written only after the owner names it, and who loads it, by form.
- Secret values are entered by the owner. Agents never read, print, or store them.
- Each action in the console is audited with who and when. Nothing in a log or a ticket holds a token, a key, or an email.

## Revoke access

Use the narrowest step that solves the problem.

| Scope | Step | Where |
|-------|------|-------|
| One connection | Revoke the connection | Console, with `assistants:revoke` |
| One account, all its connections | Take the account off «Asistentes › Cuentas admitidas», or deactivate the account | Console, with `assistants:admit` or the app-accounts permission |
| The person themselves | Perfil › Seguridad y acceso › «Asistentes conectados» › «Desconectar» | The app |

To check the result:

1. The connection shows as revoked in the console.
2. The next tool call of that assistant is refused, and a refresh of its grant is refused too.
3. The audit row names who revoked it and when.

## Rotate the delegation keys

The connector Worker signs each delegation token with `DELEGATION_PRIVATE_KEY`, under the key id `DELEGATION_KEY_ID`. The API accepts any key in its set `DELEGATION_PUBLIC_KEYS`. Because the API holds a set of keys by id, a rotation has no outage.

```mermaid
flowchart TD
  A[Generate a new Ed25519 key pair, never printed] --> B[Add the new public key, with a new kid, to DELEGATION_PUBLIC_KEYS]
  B --> C[Switch the connector Worker to the new private key and DELEGATION_KEY_ID]
  C --> D[Check that delegated reads pass with the new kid]
  D --> E[Remove the old kid from DELEGATION_PUBLIC_KEYS]
```

1. Generate a new key pair in memory. The private key is never printed or saved outside the secret store.
2. Add the new public key to `DELEGATION_PUBLIC_KEYS` under a new key id. Both keys are now accepted.
3. Load the new private key into `DELEGATION_PRIVATE_KEY`, and set `DELEGATION_KEY_ID` to the new id.
4. Check that delegated reads pass, signed with the new id.
5. Remove the old key id from `DELEGATION_PUBLIC_KEYS`. Tokens signed with the old key are refused from then on.

Production and test have separate key pairs. Rotate them separately, and never copy a key between them. After a suspected exposure, rotate at once and follow the incident steps below.

## Handle a token incident

### What counts as an incident

- A token or a delegation key that was stolen or exposed.
- A read that the account could not make in the app.
- A read after a connection was revoked.
- A connection by an account that was not admitted.
- A note whose text made an assistant pull out another person's data.

### The steps

```mermaid
flowchart TD
  D[Detect] --> R[Report to the owner and the Technical Product Manager]
  R --> C[Contain: the narrowest step first]
  C --> N[Notify, when the law requires it]
  N --> V[Recover]
  V --> L[Learn: record, fix, update]
```

1. **Detect.** An incident can come from a person, from an assistant's provider, from unusual activity in the logs (heavy reads on one connection, repeated pauses, refused permissions), or from a review of the code. Whoever detects it tells the owner and the Technical Product Manager at once, and it is recorded in the security register.
2. **Contain, narrowest first.**
   1. Revoke the connection involved.
   2. Take the account off the list of admitted accounts, or deactivate it.
   3. If more than one account may be affected, cut every delegated call: end all the assistants' grants, so every assistant has to connect again, and set `ASSISTANT_CONNECTOR_MODE` to `off`.
   4. If a delegation key may be exposed, rotate the keys as above, and remove the old key id at once instead of after a check.
   5. Pause the connector's deploys until the cause is known.
3. **Notify.** The owner decides and sends every notice. When the legal criteria apply, the owner notifies the data-protection authority within 48 hours. The people affected are told in plain language, for example: «Desconectamos tu asistente por seguridad. Puedes conectarlo de nuevo desde "Asistentes conectados" cuando quieras.» Agents never contact the authority or the people affected.
4. **Recover.** The connector is turned back on only with a new key pair, the cause fixed, the deploys resumed, and the owner's approval by form.
5. **Learn.** Record the incident, fix the cause in the next release, and update the security documents and this runbook.

## Related pages

- [Assistant connector](./assistant-connector.md)
- [Security overview](./overview.md)
- [Admin console](../product/console.md)
