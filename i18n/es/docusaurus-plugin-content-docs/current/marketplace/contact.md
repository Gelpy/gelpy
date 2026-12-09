---
sidebar_position: 6
title: Revelación del contacto
description: Cuándo cada parte de un Gelp ve el teléfono y el correo de la otra, y cómo se protege esa revelación.
---

# Revelación del contacto

Cada parte ve el teléfono y el correo verificados de la otra solo después de que el Gelper confirma el Gelp.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación.

:::

## Para usuarios

- En un Gelp confirmado, la app muestra el nombre, el teléfono y el correo de la otra parte, con «Llamar» y «Escribir correo».
- Desde el cierre, solo quedan el nombre y el distrito.

## Para desarrolladores

| Estado de la reserva | `GET /api/v1/bookings/:id/contact` |
|----------------------|-------------------------------------|
| `confirmed` | El nombre, el teléfono verificado y el correo verificado |
| `pending`, `rejected` o `cancelled` | 403 `CONTACT_NOT_AVAILABLE` |
| Lo pide un tercero | 404 |

- Cada revelación se audita, sin el teléfono ni el correo.
- La app nunca guarda el contacto en caché.
- Un correo no verificado nunca se muestra.
- Los teléfonos, los correos y las direcciones nunca son públicos.

## Páginas relacionadas

- [Reservas](./bookings.md)
- [Cierre con QR](./qr-closing.md)
- [Visión general de seguridad](../security/overview.md)
