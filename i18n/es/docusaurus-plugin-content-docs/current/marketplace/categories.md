---
sidebar_position: 3
title: Categorías
description: El catálogo de oficios y servicios en tres niveles, cómo lo recorren los clientes y la búsqueda asistida.
---

# Categorías

Los oficios son filas de la base de datos, en tres niveles: raíz, oficio y servicio. La carga inicial tiene 6 raíces, 27 oficios y 135 servicios, y el equipo los administra desde la consola.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación. El catálogo funciona en la consola de administración detrás de sus permisos.

:::

## Para usuarios

- Inicio, en modo Gelpie, muestra las seis raíces como tarjetas con íconos. Una raíz abierta abre Explorar; las demás muestran «Abre pronto». En la carga inicial, solo Hogar está abierta.
- Explorar muestra las categorías activas, con una caja de búsqueda que filtra en el dispositivo e ignora las tildes. Ese texto de búsqueda nunca se envía ni se guarda.
- Cada oficio tiene una descripción de 1 a 120 caracteres, en español e inglés, que dice qué incluye y qué deja fuera.

### Búsqueda asistida

Una caja al pie de Inicio. El cliente escribe lo que necesita, aparece «Gelping…» y se abre la lista del oficio sugerido. Sin coincidencia, con un error, con un límite alcanzado o con el interruptor apagado, vuelve al filtro en el dispositivo.

```mermaid
sequenceDiagram
  participant A as App
  participant G as API de Gelpy
  participant M as Modelo de IA
  A->>G: El texto de la búsqueda
  G->>G: Lo deja en 200 caracteres como máximo, sin correos ni números largos
  G->>M: El texto y el catálogo activo
  M-->>G: Un código de categoría, o sin coincidencia
  G->>G: Comprueba el código contra el catálogo
  G-->>A: El oficio sugerido, o la alternativa
```

## Para desarrolladores

### Datos

`categories` guarda el padre, el código, los nombres y las descripciones en español e inglés, `active`, `accepts_gelpers`, `allows_emergencies` (solo oficios, false por defecto), la clave `icon`, el orden y un borrado lógico.

### Rutas

| Ruta | Qué devuelve |
|------|--------------|
| `GET /api/v1/catalog/categories` | Las categorías activas |
| `GET /api/v1/catalog/roots` | Las raíces, cada una con su estado: `open` o pronto |
| `GET /api/v1/catalog/roots/:id/categories` | Las categorías de una raíz |

### Consola

- El catálogo necesita `categories:read`, `categories:create`, `categories:update` y `categories:delete`.
- Cada cambio se audita con quién, cuándo y el valor anterior.
- «Admite emergencias» se configura por oficio.

### Búsqueda asistida

- La API envía el texto del cliente y el catálogo activo a Claude Haiku 5.5 de Anthropic. El texto tiene como máximo 200 caracteres, sin correos ni secuencias de 7 o más dígitos. No se envía ningún dato de la cuenta (ni nombre, ni correo, ni id) ni el distrito. El resto del texto va tal como lo escribió el cliente, así que un nombre escrito en la búsqueda llega al modelo.
- El modelo debe responder un código de categoría activa o "sin coincidencia", y la API comprueba la respuesta contra el catálogo.
- El texto nunca se guarda ni va a los logs.
- Un registro propio guarda quién buscó, el distrito, la categoría sugerida, el resultado (coincidencia, sin coincidencia o error) y la hora.
- Hay límites por cliente y por día.
- Un interruptor en «Configuración de la plataforma» la enciende: `PUT /api/v1/admin/platform-settings/assist`, con el permiso `platform:manage`. Está apagada por defecto.

## Aún no está

- Reservar la cuota de búsqueda antes de llamar al proveedor de IA.
- Mostrar a los Gelpers las búsquedas por oficio y distrito.

## Páginas relacionadas

- [Visión general del marketplace](./overview.md)
- [Perfil del Gelper](./gelper-profile.md)
- [Directorio y fotos](./directory-photos.md)
