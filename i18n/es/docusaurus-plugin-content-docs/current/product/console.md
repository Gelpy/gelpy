---
sidebar_position: 4
title: Consola de administración
description: Quién entra a la consola de administración de Gelpy, qué hace hoy y qué está previsto.
---

# Consola de administración

La consola de administración es donde el equipo de Gelpy opera la plataforma. Es una app web solo para el equipo, no para Gelpies ni Gelpers.

:::note Estado

En producción desde el 2026-11-07. La consola 0.9.1 está en producción desde el 2026-12-09. Los módulos del marketplace llegaron con la versión 0.6.0 (2026-11-28), el pedido por correo de una eliminación de cuenta con la 0.7.0 (2026-12-08), el interruptor del marketplace con la 0.8.0 (2026-12-08), y «Asistentes › Cuentas admitidas» con la 0.9.1 (2026-12-09). Lo previsto está al final de esta página.

:::

## Quién entra

- Solo cuentas de Google de la organización de la empresa Gelpy. La consola no tiene inicio de sesión con correo y contraseña.
- Una cuenta de la app no puede usar la consola.
- Se rechaza una cuenta fuera de la organización. Una cuenta de la organización sin un rol ve un pedido de solicitarle uno al Super admin. El inicio de sesión de la consola nunca crea cuentas.
- La consola guarda su sesión solo en la página abierta, así que al recargar se pide iniciar sesión otra vez.

```mermaid
flowchart TD
  A[Inicio de sesión con Google] --> B{¿Cuenta de la organización Gelpy?}
  B -- No --> X[Esta cuenta no es de Gelpy]
  B -- Sí --> C{¿Un miembro del equipo con un rol?}
  C -- No --> NO[Pedir un rol al Super admin]
  C -- Sí --> S[Sesión de la consola]
  S --> M[Menú con los módulos permitidos]
```

## Qué hace hoy

El menú tiene cinco grupos: Inicio; Marketplace; Personas; Atención; y Administración.

| Grupo | Módulo | Qué hace |
|-------|--------|----------|
| Marketplace | Calificaciones | Revisa las calificaciones en ambas direcciones: publica o retiene un comentario, deja una calificación fuera de un promedio, borra un comentario y conserva sus estrellas, y muestra las fotos de una calificación. Ver [Calificación](../marketplace/rating.md) |
| Marketplace | Fotos de trabajos | Revisa las fotos de trabajos de los Gelpers y sus títulos, primero las reportadas, y quita una. Ver [Directorio y fotos](../marketplace/directory-photos.md) |
| Marketplace | Categorías, Funciones | El catálogo: los oficios y servicios, los detalles del trabajo y qué oficios admiten emergencias. Ver [Categorías](../marketplace/categories.md) |
| Marketplace | Panel del marketplace | La medición del marketplace, solo como conteos. Ver [Medición](../marketplace/measurement.md) |
| Marketplace | Proveedores | El registro de los servicios externos que Gelpy paga o usa |
| Personas | Usuarios del app | Encuentra una cuenta de la app por su correo exacto, muestra su plan, y la desactiva o la activa con un motivo tras una confirmación. «Pedir borrado» registra una eliminación de cuenta pedida por correo. Ver [Cuentas y perfil](./accounts.md) y [Eliminación de cuenta](../marketplace/account-deletion.md) |
| Personas | Invitaciones | Invita a una persona a crear una cuenta de la app mientras el registro está cerrado, con un plan, y reenvía o revoca una invitación. Ver [Invitaciones y planes](../marketplace/invitations.md) |
| Atención | Libro de Reclamaciones | Lee, responde, exporta e imprime cada reclamo, reenvía un correo de respuesta que no se pudo enviar y registra un reclamo que llegó por correo. Ver [Libro de Reclamaciones](./complaints-book.md) |
| Atención | Push: Enviar, Historial | Redacta y envía una push tras una confirmación, y lista cada envío con sus conteos de entrega. Ver [Notificaciones](./notifications.md) |
| Administración | Acceso | El Super admin decide quién del equipo entra a la consola, arma roles a partir de permisos y los asigna a los miembros del equipo. Solo el Super admin ve este módulo |
| Administración | Plataforma | Abre o cierra el registro, pausa el inicio de sesión de la app por mantenimiento, enciende o apaga la búsqueda asistida y fija el modo del marketplace (`off`, `invited`, `on`). Ver [Visión general del marketplace](../marketplace/overview.md) |
| Administración | Idiomas de la app | Los idiomas de la app |
| Administración | Asistentes › Cuentas admitidas | La lista de cuentas que pueden conectar un asistente, con quién agregó cada una y cuándo. La lista está vacía, y su permiso, `assistants:admit`, no lo tiene ningún rol. Ver [Conector de asistentes](../security/assistant-connector.md) |

Cada persona ve solo los módulos y las acciones que sus roles permiten; un módulo sin el permiso lo dice. Cada envío y cada cambio registra quién lo hizo, y ningún log ni registro de auditoría guarda un correo.

## Previsto

- **Revisión automática de los comentarios de las calificaciones con IA**, con la revisión del equipo como respaldo, y su interruptor en «Plataforma». Está en curso. Ver [Revisión de comentarios](../marketplace/comment-review.md).
- **Revocar el acceso de una persona al marketplace.**
- **Headquarters:** la vista de oficina del equipo de agentes corre solo en la consola de test. La consola de producción no la lee. Ver [Headquarters](../framework/headquarters.md).

## Páginas relacionadas

- [Qué funciona en producción](./overview.md)
- [Identidad e inicio de sesión](../security/identity.md)
- [Notificaciones push](../architecture/push.md)
