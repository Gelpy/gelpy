---
sidebar_position: 4
title: Directorio y fotos
description: Cómo los clientes recorren a los Gelpers, qué muestra un perfil público, las direcciones del cliente y cómo se guardan y revisan las fotos.
---

# Directorio y fotos

Explorar es donde un cliente encuentra Gelpers, y el perfil público es lo que el cliente lee antes de pedir un Gelp. Las fotos acompañan a los dos, y son privadas por defecto.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación. La revisión de las fotos de trabajos funciona en la consola detrás de su permiso.

:::

## Directorio

- Explorar lista las categorías activas, con un filtro opcional de distrito, y los Gelpers de una categoría: solo perfiles completos en categorías activas, solo con campos públicos.
- Rutas: `GET /api/v1/gelpers` y `GET /api/v1/gelpers/:id`.
- Un Gelper tiene un alias único. El perfil público se abre por alias, y los buscadores no lo indexan.
- Un invitado ve una foto de perfil solo en Pro, y antes debe elegir un distrito; sin él, la lista responde 400.

## Perfil público

El perfil muestra «Acerca de», el horario y las etiquetas, la tarifa, la galería de fotos, los comentarios aprobados y una barra fija con la tarifa y «Solicitar Gelp». «Nuevo» se muestra hasta la primera reseña.

Nunca muestra un teléfono, un correo, una dirección ni el nombre completo.

## Direcciones del cliente

- Hasta 10 direcciones, cada una con un alias, la calle, un interior y una referencia opcionales, y un distrito activo. Una está seleccionada.
- Rutas: `POST /api/v1/me/addresses`, `DELETE /api/v1/me/addresses/:id`, `PUT /api/v1/me/addresses/:id/default` y `POST /api/v1/me/addresses/:id/gps`.
- En Android, el teléfono confirma una dirección una vez por GPS. Solo se guarda la fecha, nunca las coordenadas, y una edición la borra.

## Fotos

### Almacenamiento y procesamiento

- Almacenamiento privado, en la jurisdicción de Estados Unidos, sin dirección pública. Las fotos se sirven solo a través de la API.
- La autorización es expresa y revocable. Se registra con la versión del texto, su hash SHA-256 y el idioma.
- Las fotos de trabajos no muestran personas ni direcciones visibles, como confirma el Gelper.
- Cada foto pesa como máximo 300 KB, con su lado más largo de 1,600 px como máximo. Se le quitan todos los metadatos, GPS incluido, y se hace una miniatura. La app comprime primero, y la API vuelve a procesar la foto.
- Una foto de trabajo puede tener un título opcional de hasta 60 caracteres.
- Las fotos y los atributos personales se enmascaran en la reproducción de sesiones de la web.

### Cuota

| Dónde | Fotos |
|-------|-------|
| Fotos de trabajos, Lite | 4 |
| Fotos de trabajos, Pro | 8 |
| Fotos de trabajos, Max | 16 |
| Una calificación | Hasta 4 |
| Una solicitud de Gelp | Hasta 4 |

Cuando un plan termina por encima de su cuota, las fotos que sobran se ocultan por 30 días y luego se borran. Vuelven si vuelve el plan.

### Rutas

- `PUT` y `DELETE /api/v1/me/gelper-profile/photo`
- `POST /api/v1/me/gelper-profile/work-photos`
- `DELETE /api/v1/me/gelper-profile/work-photos/:id`

### Revisión y reportes

- Las fotos y los títulos nuevos entran a «Fotos de trabajos» en la consola, y se revisan dentro de 2 días hábiles.
- Un miembro del equipo quita una foto o su título con uno de trece motivos cerrados, y al Gelper se le avisa en la campana.
- Cualquier persona puede reportar una foto o un título, con o sin sesión:
  - `GET /api/v1/public/work-photo-report-reasons`
  - `POST /api/v1/public/gelpers/:alias/work-photos/:photoId/report`
  - El equipo cierra un reporte con `POST /api/v1/admin/work-photos/:id/report/close`.
- Un reporte no oculta nada por sí solo; lleva la foto al frente de la cola de revisión.
- La API corre la purga de fotos y vacía la cola de objetos por borrar en plazos fijos. Un objeto que falla no bloquea la cola.

## Aún no está

- Borrar los objetos guardados a los que ninguna fila apunta, que espera a que una persona lea una pasada del reporte.

## Páginas relacionadas

- [Perfil del Gelper](./gelper-profile.md)
- [Categorías](./categories.md)
- [Calificación](./rating.md)
