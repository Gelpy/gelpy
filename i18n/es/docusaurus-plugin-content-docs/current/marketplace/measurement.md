---
sidebar_position: 9
title: Medición
description: Cómo el equipo lee el uso del marketplace solo en conteos, y qué ve un Gelper sobre su perfil.
---

# Medición

El equipo lee cómo se usa el marketplace, solo en conteos. Un Gelper ve cómo los clientes encuentran su perfil, nunca quién.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación. Los módulos de la consola funcionan detrás de sus permisos.

:::

## En la consola

- «Panel del marketplace» muestra seis bloques semanales (esta semana, la semana anterior y una tendencia de 8 semanas), filtrados por oficio y distrito.
- «Medición del piloto» marca cada Gelp como inducido u orgánico.

| Ruta | Permiso | Qué hace |
|------|---------|----------|
| `GET /api/v1/admin/pilot/metrics` | `pilot:read` | Por origen y semana: las reservas, las confirmaciones, la mediana del tiempo de respuesta y los cierres con QR frente a los Gelps confirmados |
| `PUT /api/v1/admin/bookings/:id/origin` | `pilot:update` | Marca un Gelp como inducido u orgánico |
| `GET /api/v1/admin/marketplace/dashboard` | `pilot:read` | El panel del marketplace |

## Qué se registra

- **El canal de cada Gelp.** Cada Gelp guarda un `origin_channel` exacto: el directorio, un enlace compartido o la búsqueda asistida. Se escribe una vez.
- **Totales diarios sin cuenta.** Una fila por día de Lima, tipo, oficio y valor de una lista cerrada, sin cuenta, id, hora del día ni texto libre. Las solicitudes del equipo y de quienes prueban no se cuentan.
- **Eventos del directorio.** `directory_events` registra `category_view`, `gelper_impression` y `profile_view`, como máximo una vez por cliente, objetivo y día de Lima.
  - Las filas se borran con cualquiera de las dos cuentas.
  - Las visitas de un Gelper a su propio perfil nunca cuentan.
  - No se guarda ningún texto de búsqueda ni contacto.
  - El directorio se sirve solo a cuentas con el tipo cliente; las demás reciben 403 `CLIENT_REQUIRED`.

## Qué ve un Gelper

`GET /api/v1/gelper/stats` devuelve este mes de Lima y el anterior:

- «te vieron»: una vez por cliente y día.
- «abrieron tu perfil».
- Las personas que buscaron cada uno de los oficios del Gelper.

Lite ve el resumen, y Pro ve el detalle.

## Aún no está

- La purga de los eventos del directorio después de un plazo de retención, que espera al abogado.

## Páginas relacionadas

- [Visión general del marketplace](./overview.md)
- [Invitaciones y planes](./invitations.md)
- [Consola de administración](../product/console.md)
