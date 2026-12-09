---
sidebar_position: 3
title: Notificaciones
description: Las notificaciones push, los correos y los SMS que envía Gelpy, y cómo se encienden o apagan las push.
---

# Notificaciones

Gelpy avisa a las personas de cuatro formas: una notificación push en la app de Android, un aviso en la campana de la app, un correo y un código por SMS. El lado técnico de las push está en [Notificaciones push](../architecture/push.md).

:::note Estado

Las push están en producción desde el 2026-11-08: en la app de Android y en la consola de administración. El correo de invitación de registro y los correos del Libro de Reclamaciones están en producción desde el 2026-11-15. Los avisos sobre los Gelps (push, correo y la campana) salieron con el marketplace en la versión 0.6.0 (2026-11-28). Los cambios previstos están al final de esta página.

:::

## Quién puede hacer qué

| Acción | Gelpie o Gelper | Equipo |
|--------|-----------------|--------|
| Encender o apagar "Novedades de Gelpy" o los avisos de Gelps | Sí, en Android | — |
| Recibir una push | Con el tipo encendido, en un dispositivo Android con sesión en Gelpy | — |
| Recibir correos de cuenta | Sí | — |
| Ver el alcance y enviar una push desde la consola | — | Sí |
| Leer el historial y actualizar los estados de entrega | — | Sí |

## Push en la app

- Hay dos tipos de push:
  - "Novedades de Gelpy", noticias sobre Gelpy. Es publicitaria, así que se activa por elección y empieza apagada.
  - Los avisos sobre los Gelps (`booking.updates`): un Gelp solicitado, confirmado, rechazado o cancelado. Son transaccionales, así que empiezan encendidos, y la persona puede apagarlos. Su texto nunca lleva una dirección, un teléfono, un correo ni la nota del Gelp.
- Los interruptores están en Perfil, en Notificaciones.
- Android pide el permiso de notificaciones cuando hace falta: en el paso de la bienvenida en Android 13 o más nuevo, y cuando la persona enciende el interruptor.
- Las push funcionan solo en la app de Android. La versión web de la app no tiene la fila de notificaciones. Las push en el navegador y en iOS están fuera del alcance.
- "Cerrar sesión" también detiene las push a ese dispositivo.

```mermaid
sequenceDiagram
  participant P as Persona
  participant A as App de Android
  participant G as Gelpy
  P->>A: Enciende Novedades de Gelpy
  A->>P: Android pide el permiso, si todavía puede pedirlo
  P->>A: Lo permite
  A->>G: Guarda la elección
  A->>G: Registra este dispositivo
  A-->>P: El interruptor muestra el valor guardado
```

## Enviar desde la consola

- El equipo envía una push a una persona, encontrada por el correo exacto de la cuenta, o a todos los Gelpies, todos los Gelpers o ambos.
- Solo la reciben las personas con el tipo encendido y un dispositivo activo. Una persona con dos teléfonos la recibe en ambos.
- Un envío tiene un título, un texto corto y la pantalla de la app que se abre al tocarla.
- Antes de enviar, la consola muestra a cuántas personas y dispositivos llega. La push sale solo después de que el miembro del equipo confirma.
- Un envío de la consola siempre es una push, nunca un correo.
- El historial muestra cada envío. Los estados de entrega pasan de enviado a entregado o fallido cuando se lee el historial o cuando el equipo presiona "Actualizar estados".

## La campana

La campana de la app guarda los avisos sobre los Gelps de la persona, con la cuenta de los no leídos. Los avisos no llevan texto libre ni datos personales. Ver [Reservas](../marketplace/bookings.md).

## Correos y SMS

- **Correos de cuenta**, nunca de marketing: el link de confirmación, el aviso al dueño de un correo que ya tiene cuenta (solo mientras el registro está abierto) la invitación de registro, la recuperación de contraseña, y el acuse y la constancia de la eliminación de la cuenta. Siguen la marca Gelpy, y un token de un link nunca llega a un log del servidor.
- **Correos del Libro de Reclamaciones:** la copia de un reclamo y la respuesta del equipo. Ver [Libro de Reclamaciones](./complaints-book.md).
- **Correos de los Gelps:** cada evento de un Gelp, con el texto aprobado, el día y un botón a la app, sin datos personales ni id en el enlace.
- **SMS:** solo el código que verifica un teléfono.

## Lo que ve la persona cuando algo falla

| Situación | Lo que ve la persona | Qué hacer |
|-----------|----------------------|-----------|
| El permiso de Android está bloqueado | El interruptor bloqueado, con un botón para abrir los ajustes del teléfono | Permitir las notificaciones en los ajustes del teléfono |
| El interruptor no puede guardar | El interruptor vuelve atrás, con un mensaje para revisar la conexión | Intentar otra vez con conexión |
| Se usa la app web | No hay fila de notificaciones | Usar la app de Android |

## Previsto

- Un envío repetido por error sale una sola vez.
- Las push en el idioma de quien las recibe.

## Páginas relacionadas

- [Qué funciona en producción](./overview.md)
- [Notificaciones push](../architecture/push.md)
- [Consola de administración](./console.md)
