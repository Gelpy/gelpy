---
sidebar_position: 11
title: Eliminación de cuenta
description: Qué pasa cuando una persona elimina su cuenta, qué borra la purga, qué obliga la ley a conservar y «Cuenta eliminada».
---

# Eliminación de cuenta

Una persona puede eliminar su cuenta. Gelpy la bloquea al instante, da 7 días para cancelar y luego la borra de verdad, y conserva solo lo que la ley exige.

:::note Estado

En test, aún no lanzado. Las pantallas de la app para pedir y cancelar la eliminación aún no están.

:::

## El flujo

```mermaid
flowchart TD
  R[La persona confirma la eliminación] --> L[Terminan las sesiones, se revocan dispositivos y passkeys, se oculta el perfil de Gelper, se bloquea la cuenta]
  L --> W{¿Cancela dentro de 7 días?}
  W -- Sí --> B[La cuenta vuelve]
  W -- No --> E[Correo de constancia]
  E --> P[La purga diaria borra la cuenta]
```

## Qué pasa al instante

Después de que la persona confirma:

- Terminan todas las sesiones.
- Se revocan los dispositivos y las passkeys.
- El perfil de Gelper se oculta al instante.
- La cuenta se bloquea.

La persona puede cancelar durante 7 días.

## La purga

Una purga diaria borra la cuenta de verdad, nunca después de los 30 días que indica la política de privacidad. Borra las identidades, las sesiones, las passkeys, los dispositivos, las preferencias, el perfil de Gelper, las fotos, las calificaciones de las reservas de la cuenta en ambas direcciones y sus propios avisos.

Antes de la purga sale un correo de constancia. Si la purga corre un día después, primero sale una corrección corta con la fecha real.

## Qué obliga la ley a conservar

- La prueba del consentimiento, guardada aparte bajo una clave que no es el id, el correo ni el teléfono.
- El registro de la solicitud y de su cumplimiento.
- El Libro de Reclamaciones.
- Las reservas de la cuenta, por 2 años, bloqueadas y desvinculadas de la persona, con los avisos de la otra parte sobre ellas.

## «Cuenta eliminada»

En las reservas conservadas, en la consola y en los avisos de la otra parte, la persona eliminada se lee como «Cuenta eliminada», sin nombre, comentario ni estrellas. Cada vista de una reserva dice, por parte, si esa parte fue eliminada.

## Aún no está

- Las pantallas de la app para pedir y cancelar la eliminación, que esperan el diseño.
- Cómo la app dibuja a una parte eliminada, que está en revisión.

## Páginas relacionadas

- [Cuentas y perfil](../product/accounts.md)
- [Reservas](./bookings.md)
- [Visión general de seguridad](../security/overview.md)
