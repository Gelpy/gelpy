---
sidebar_position: 10
title: Invitaciones y planes
description: La invitación de registro con un plan, los dos tipos de Pro, qué pasa cuando termina un plan y las invitaciones de acceso.
---

# Invitaciones y planes

Hay una sola invitación: la invitación de registro, en la consola en Acceso > Invitaciones. Lleva un plan, Lite o Pro. Un Gelper recibe el plan elegido; un cliente recibe Gelpie Lite. Una cuenta que ya existe la acepta en la app con «Aceptar».

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación. El módulo de la consola funciona detrás de sus permisos.

:::

## Para usuarios

- El correo lleva la línea del plan, como `por {n} meses` para un Pro gratis.
- Cada inicio de sesión desde una invitación, con un correo que ya tiene cuenta, termina en «Aceptar».
- Pro es solo por invitación. Max y Gelpie Pro llegan pronto.

### Los dos tipos de Pro

| Tipo | Qué da |
|------|--------|
| Embajador | Pro gratis por los meses asignados, con avisos 30 y 7 días antes de que termine |
| Invitado | Pro gratis por un año. Mientras el Pro pagado no abra, continúa hasta que Gelpy escriba con 30 días de anticipación |

- Cuando un plan termina, baja a Lite, sin cobro automático.
- «Tu plan» muestra la tabla de planes, lo que llega pronto y «Termina pronto» dentro de los 30 días previos al final.

## Para desarrolladores

### Invitaciones de registro

- Viven en `signup_invitations`, y la consola necesita `signup_invites:*`. Asignar Pro también necesita `plans:assign`.
- Rutas: `/api/v1/admin/signup-invitations`, `POST /api/v1/auth/invitations/check` y `POST /api/v1/me/invitations/accept`.
- Aceptar responde `accepted`, `already_has`, `expired`, `revoked` o `wrong_account`, sin revelar el correo invitado.
- Aceptar inicia el plan y el acceso al marketplace en una sola transacción. Los planes no se acumulan.

### Planes

- El plan vive en el perfil: `lite`, `pro` o `max`, con el tipo, los meses y el final.
- Un plan pasado su final se lee como Lite al leerlo; ningún proceso lo baja.
- El Pro pagado espera detrás de un interruptor, `pro_payments_open`, que por ahora es false.
- `/api/v1/me` lleva el plan, su final y lo que está activo.

### Invitaciones de acceso

Las invitaciones de acceso separadas de antes ya no existen: sus rutas de la consola se quitaron, y la invitación de registro lleva ahora el acceso al marketplace.

## Aún no está

- Revocar desde la consola el acceso de una persona al marketplace.
- Borrar las filas de las invitaciones de acceso de antes.
- Borrar las filas de invitaciones de registro después de 2 años.

## Páginas relacionadas

- [Visión general del marketplace](./overview.md)
- [Cuentas y perfil](../product/accounts.md)
- [Consola de administración](../product/console.md)
