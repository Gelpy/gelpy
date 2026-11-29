---
sidebar_position: 8
title: Calificación
description: Cómo las dos partes se califican después del cierre, cuándo se muestran las calificaciones y cómo el equipo revisa los comentarios.
---

# Calificación

Después del cierre, cada parte califica a la otra una vez: de 1 a 5 estrellas, un comentario opcional de hasta 280 caracteres y hasta 4 fotos de hasta 300 KB cada una.

:::note Estado

Construido y funcionando en el entorno de test, aún no lanzado. En producción el marketplace está apagado.

:::

## Para usuarios

- Cada parte ve la calificación de la otra cuando las dos calificaron, o 14 días después del cierre. La calificación se cierra a los 14 días.
- Un comentario se muestra solo después de la revisión del equipo.
- Un Gelper ve el promedio de un cliente solo desde 3 calificaciones.
- El perfil público muestra el promedio del Gelper y los comentarios aprobados, del más nuevo al más antiguo, sin el nombre del cliente.
- Los clientes ven su propio promedio en «Tus estrellas como Gelpie».
- Las fotos de una calificación las ven la persona calificada y el equipo; las fotos de un Gelper sobre un cliente van solo al equipo. Nunca son públicas. Quien la subió quita una con un toque: su archivo se borra al instante y su fila dentro de 7 días.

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

## Páginas relacionadas

- [Cierre con QR](./qr-closing.md)
- [Directorio y fotos](./directory-photos.md)
- [Consola de administración](../product/console.md)
