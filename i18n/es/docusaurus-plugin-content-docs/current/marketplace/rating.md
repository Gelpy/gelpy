---
sidebar_position: 8
title: Calificación
description: Cómo las dos partes se califican después del cierre, cuándo se muestran las calificaciones y cómo el equipo revisa los comentarios.
---

# Calificación

Después del cierre, cada parte califica a la otra una vez: de 1 a 5 estrellas, un comentario opcional de hasta 280 caracteres y hasta 4 fotos de hasta 300 KB cada una.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación. La revisión automática de comentarios con IA está planificada; ver el final de esta página.

:::

## Para usuarios

- Cada parte ve la calificación de la otra cuando las dos calificaron, o 14 días después del cierre. La calificación se cierra a los 14 días.
- Las estrellas se muestran sin revisión. Un comentario se muestra solo después de que el equipo lo publica; un comentario pendiente o retenido nunca se sirve.
- Un Gelper ve el promedio de un cliente solo desde 3 calificaciones.
- El perfil público muestra el promedio del Gelper y los comentarios aprobados, del más nuevo al más antiguo, sin el nombre del cliente.
- Los clientes ven su propio promedio en «Tus estrellas como Gelpie».
- Las fotos de una calificación las ven la persona calificada y el equipo; las fotos de un Gelper sobre un cliente van solo al equipo. El equipo revisa las fotos de un cliente antes de que el Gelper las vea, en la misma cola que el comentario. Nunca son públicas. Quien la subió quita una con un toque: su archivo se borra al instante y su fila dentro de 7 días.

## Para desarrolladores

### Datos

`booking_ratings` guarda el autor (`client` o `gelper`), las estrellas, el comentario, el estado de revisión (pendiente, publicado o retenido), quién lo revisó y una marca que deja una calificación fuera del promedio.

### Rutas

| Ruta | Qué hace |
|------|----------|
| `POST /api/v1/bookings/:id/rating` | Califica a la otra parte. Una segunda calificación responde 409, y también un Gelp que no está cerrado |
| `GET /api/v1/me/ratings/summary` | El promedio propio de la persona |
| `GET /api/v1/gelpers/:id` | El perfil del Gelper, con la calificación y los comentarios publicados |

### Revisión en la consola

La revisión necesita `ratings:read`, `ratings:read_comments` y `ratings:moderate`. Un miembro del equipo puede:

- Publicar o retener un comentario. Retenerlo necesita un motivo de una lista cerrada, y un comentario nunca se retiene por ser negativo.
- Dejar una calificación fuera de un promedio, con un motivo.
- Borrar un comentario y conservar sus estrellas.

## Aún no está

- Las respuestas públicas a un comentario.
- Editar o borrar tu propia calificación.

## Planificado: revisión automática de comentarios

Planificado, no está en producción: la revisión automática de los comentarios de las calificaciones con IA, con la revisión humana del equipo como respaldo. Empieza en un modo observado («observada»). Hasta que llegue a producción, el equipo revisa cada comentario como describe esta página, y la regla sigue igual: un comentario nunca se retiene por ser negativo. Esta página dirá cuándo esté activa.

## Páginas relacionadas

- [Cierre con QR](./qr-closing.md)
- [Directorio y fotos](./directory-photos.md)
- [Consola de administración](../product/console.md)
