---
sidebar_position: 7
title: Cierre con QR
description: Cómo se cierra un Gelp confirmado con un código QR de un solo uso o un código de 6 dígitos.
---

# Cierre con QR

Al terminar el servicio, el Gelper muestra un código QR de un solo uso y un código de 6 dígitos. El cliente escanea el QR o escribe el código, el Gelp se cierra y se abre la calificación.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación.

:::

```mermaid
sequenceDiagram
  participant GP as App del Gelper
  participant G as API de Gelpy
  participant C as App del cliente
  GP->>G: Pide un código de cierre
  G-->>GP: Un token QR y un código de 6 dígitos, válidos por 15 minutos
  C->>GP: Escanea el QR o lee el código
  C->>G: Envía el token o el código
  G-->>C: El Gelp está cerrado; se abre la calificación
```

## Para desarrolladores

### `POST /api/v1/bookings/:id/closure-code`

Lo llama el Gelper.

- Devuelve un token y un código, válidos por 15 minutos. Los dos se guardan solo como hashes.
- Un código nuevo anula el anterior. Pedirlo mientras hay un código vigente devuelve el mismo código.

### `POST /api/v1/bookings/:id/close`

Lo llama el cliente.

- Solo un Gelp confirmado puede cerrarse, y se cierra una vez.
- El Gelper que envía su propio código recibe 403.
- Un código vencido, usado o incorrecto responde 400 `CLOSURE_CODE_INVALID`.
- 5 intentos incorrectos anulan el código.

## Páginas relacionadas

- [Reservas](./bookings.md)
- [Calificación](./rating.md)
