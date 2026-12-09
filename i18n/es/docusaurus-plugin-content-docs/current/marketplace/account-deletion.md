---
sidebar_position: 11
title: Eliminación de cuenta
description: Qué pasa cuando una persona elimina su cuenta, qué borra la purga, qué obliga la ley a conservar y «Cuenta eliminada».
---

# Eliminación de cuenta

Una persona puede eliminar su cuenta. Gelpy la bloquea al instante, da 7 días para cancelar y luego la borra de verdad, y conserva solo lo que la ley exige.

:::note Estado

En producción de punta a punta desde el 2026-12-08: las pantallas de la app para pedir y cancelar desde la app 0.7.0 (2026-12-07), el pedido por correo a través de la consola de administración desde la consola 0.7.0, y la página del sitio web desde el sitio 0.9.0 (2026-12-08).

:::

## Tres formas de pedirla

| Dónde | Cómo |
|-------|------|
| La app | Perfil › «Borrar mi cuenta». La persona confirma dentro de 10 minutos |
| El sitio web | `/borrar-cuenta/` y `/en/delete-account/` explican qué se borra y qué se conserva, para quien no tiene la app, y cómo pedirlo por correo. Google Play enlaza a esta página |
| Por correo, a través de la consola | Un miembro del equipo con `app_users:request_deletion`, un permiso que ningún rol tiene por defecto, registra el pedido en «Usuarios del app» › «Pedir borrado». Gelpy verifica la identidad con un código enviado al correo registrado de la cuenta, nunca con un documento de identidad. El pedido se inicia dentro de 3 días hábiles; sin respuesta en 10 días hábiles, se tiene por no presentado |

Todos los caminos terminan en el mismo flujo y el mismo correo de acuse.

## El flujo

```mermaid
flowchart TD
  R[La persona confirma la eliminación] --> L[Terminan las sesiones, se revocan dispositivos, passkeys y el vínculo con Google, se cancelan los Gelps próximos, se oculta el perfil de Gelper, se bloquea la cuenta]
  L --> W{¿Cancela dentro de 7 días?}
  W -- Sí --> B[La cuenta vuelve]
  W -- No --> E[Correo de constancia]
  E --> P[La purga diaria borra la cuenta]
```

## Qué pasa al instante

Después de que la persona confirma:

- Terminan todas las sesiones.
- Se revocan los dispositivos, las passkeys y el vínculo con Google.
- Se cancelan los Gelps próximos, y la otra parte recibe el aviso.
- Las fotos de las solicitudes de la persona se borran para siempre.
- El perfil de Gelper se oculta al instante.
- La cuenta se bloquea.

La persona puede cancelar durante 7 días desde el enlace del correo de acuse. La página de cancelación pide un toque: abrir el enlace no cancela nada por sí solo. Cancelar devuelve la cuenta, pero no las passkeys ni el vínculo con Google, que la persona vuelve a agregar.

## La purga

Una purga diaria borra la cuenta de verdad: nunca antes del día 7, al día 8 como meta, y nunca después de los 30 días que indica la política de privacidad. Borra las identidades, las sesiones, las passkeys, los dispositivos, las preferencias, el perfil de Gelper, las fotos, las calificaciones de las reservas de la cuenta en ambas direcciones y sus propios avisos.

Antes de la purga sale un correo de constancia. Si la purga corre un día después, primero sale una corrección corta con la fecha real.

## Qué obliga la ley a conservar

- La prueba del consentimiento, guardada aparte bajo una clave que no es el id, el correo ni el teléfono.
- El registro de la solicitud y de su cumplimiento.
- El Libro de Reclamaciones.
- Las reservas de la cuenta, por 2 años, bloqueadas y desvinculadas de la persona, con los avisos de la otra parte sobre ellas.

## «Cuenta eliminada»

En las reservas conservadas, en la consola y en los avisos de la otra parte, la persona eliminada se lee como «Cuenta eliminada», sin nombre, comentario ni estrellas. Cada vista de una reserva dice, por parte, si esa parte fue eliminada.

## Aún no está

- Rechazar un Gelp nuevo con una cuenta cuya eliminación está pendiente.
- Una línea en `/borrar-cuenta/` sobre cómo borrar solo algunos datos.

## Páginas relacionadas

- [Cuentas y perfil](../product/accounts.md)
- [Reservas](./bookings.md)
- [Visión general de seguridad](../security/overview.md)
