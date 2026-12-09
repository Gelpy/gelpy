---
sidebar_position: 5
title: Reservas
description: Cómo un Gelpie le pide un Gelp a un Gelper, los estados de una reserva, qué ve cada parte y los avisos.
---

# Reservas

Un cliente le pide ayuda a un Gelper con «Solicitar Gelp». La solicitud queda pendiente hasta que el Gelper la confirma o la rechaza; nada se acepta solo. El pago queda fuera de Gelpy: el cliente le paga al Gelper directamente.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación.

:::

## Para usuarios

«Solicitar Gelp» tiene dos pasos:

1. **Qué necesitas**: una nota obligatoria de 20 a 500 caracteres, y hasta 4 fotos, comprimidas en el dispositivo.
2. **Cuándo y dónde**: un día de hasta 60 días adelante, uno de los horarios del Gelper y una dirección.

- Un Gelp normal necesita 2 horas de anticipación. Una emergencia, un inicio dentro de 2 horas, está construida pero apagada; se enciende oficio por oficio.
- «Mis Gelps» tiene pestañas de Gelps activos y pasados. La pestaña de pasados filtra por estado, distrito y mes.
- Un Gelp pendiente cuyo inicio ya pasó se muestra como vencido. La misma solicitud enviada otra vez devuelve el Gelp pendiente existente; una solicitud distinta mientras hay una pendiente responde 409 `BOOKING_ALREADY_PENDING`.
- Por cada evento (solicitado, urgente, confirmado, rechazado o cancelado por cualquiera de las partes), las dos partes reciben un push, un correo y un aviso en la campana.

## Estados

Los caminos principales de un Gelp:

```mermaid
stateDiagram-v2
  [*] --> pending: Solicitar Gelp
  pending --> confirmed: El Gelper confirma
  pending --> rejected: El Gelper rechaza
  pending --> cancelled: El cliente cancela
  confirmed --> cancelled: Una parte cancela
  confirmed --> closed: Cierre con QR
  rejected --> [*]
  cancelled --> [*]
  closed --> [*]
```

## Para desarrolladores

### Datos

- `bookings` guarda el cliente, el Gelper, la categoría, el distrito, la fecha y la hora, la dirección, la nota, el estado, el origen y el `origin_channel` exacto.
- Los estados son `pending`, `confirmed`, `rejected`, `cancelled` y `closed`. Las vistas de una reserva llevan `confirmedAt` y `startPassed`, calculados en el servidor.

### Rutas

| Ruta | Qué hace |
|------|----------|
| `POST /api/v1/bookings` | Crea una reserva. Necesita una cabecera `Idempotency-Key`: la misma clave devuelve la misma reserva, y CORS permite la cabecera. Una nota que falta responde 400 `BOOKING_NOTE_REQUIRED` |
| `GET /api/v1/bookings` | Lista las reservas, filtradas por `status`, `party` y `when` |
| `GET /api/v1/gelpers/:id/slots` | Los horarios libres del Gelper |
| Confirmar, rechazar y cancelar | Las acciones sobre una reserva |

### Qué ve cada parte

- El Gelper ve el distrito y la nota antes de confirmar, y la dirección completa solo mientras el Gelp está confirmado.
- Un Gelp cancelado, rechazado o sin respuesta nunca muestra la dirección ni el contacto.
- Un Gelp confirmado bloquea el tiempo del Gelper por sus horas mínimas, o 2 horas si no las definió. Uno pendiente no bloquea nada.
- Un tercero recibe 404.
- Las fotos de la solicitud las ve solo ese Gelper mientras el Gelp está activo, y el equipo. Nunca son públicas, y el cliente quita una con un toque.

### Avisos

- El tipo de push `booking.updates` es transaccional, aparte del promocional `gelpy.news`. Está encendido por defecto y la persona puede apagarlo. Su texto nunca lleva una dirección, un teléfono, un correo ni la nota.
- Los correos llevan el texto aprobado, el día y un botón a una ruta fija de la app, sin datos personales ni ids en el enlace.
- La campana: `GET /api/v1/me/notifications`, `GET /api/v1/me/notifications/unread-count` y `POST /api/v1/me/notifications/read`. Los avisos no guardan texto libre ni datos personales.

## Aún no está

- La hora de fin de un Gelp.
- Los push en el idioma de quien los recibe.
- Un chat antes de que el Gelper acepte.

## Páginas relacionadas

- [Revelación del contacto](./contact.md)
- [Cierre con QR](./qr-closing.md)
- [Notificaciones](../product/notifications.md)
