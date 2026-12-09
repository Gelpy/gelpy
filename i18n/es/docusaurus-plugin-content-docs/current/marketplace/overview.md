---
sidebar_position: 1
title: Visión general del marketplace
description: Cómo encaja el marketplace de la Fase 2, sus módulos, sus permisos, el modo del marketplace y lo que falta antes del lanzamiento público.
---

# Visión general del marketplace

La Fase 2 es el marketplace: un Gelpie encuentra a un Gelper cerca de casa, pide un Gelp, se encuentra con el Gelper, cierra el Gelp con un código QR, y ambos se califican. Esta sección es para desarrolladores: muestra cómo encajan los módulos, quién puede hacer qué y qué falta antes del lanzamiento público.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28). Desde la versión 0.8.0 (2026-12-08) el modo del marketplace es un interruptor de la consola de administración, y el equipo lo puso en `on` ese día. Gelpy está en prelanzamiento y no tiene clientes: el registro es solo por invitación y el sitio web no se promociona.

:::

## Palabras que se usan aquí

| Palabra | Significado |
|---------|-------------|
| Gelper | Un profesional que ofrece un servicio |
| Gelpie | Una persona que necesita ayuda: el cliente |
| Gelp | Una solicitud de reserva. La API, el modelo de datos y los textos legales dicen "reserva" |
| Equipo | El personal de Gelpy que opera la plataforma desde la consola de administración |

Las horas son hora de Lima, en formato de 12 horas con a. m. y p. m. Los textos visibles de la app ya no dicen "piloto"; los nombres internos, como los permisos `pilot:*`, lo conservan.

## Los módulos

| Módulo | Qué hace | Página |
|--------|----------|--------|
| Libro de Reclamaciones | Un reclamo o una queja sin cuenta, respondido en 15 días hábiles | [Libro de Reclamaciones](../product/complaints-book.md) |
| Perfil del Gelper | Un asistente de tres pasos que arma el perfil público | [Perfil del Gelper](./gelper-profile.md) |
| Categorías | El catálogo de oficios y servicios | [Categorías](./categories.md) |
| Búsqueda asistida | Las palabras del cliente se convierten en un oficio, mediante un modelo de IA | [Búsqueda asistida](./assisted-search.md) |
| Directorio y fotos | Explorar, el perfil público, las direcciones del cliente y las fotos de trabajos | [Directorio y fotos](./directory-photos.md) |
| Reservas | «Solicitar Gelp», los estados de un Gelp y sus avisos | [Reservas](./bookings.md) |
| Contacto | El teléfono y el correo, visibles solo en un Gelp confirmado | [Revelación del contacto](./contact.md) |
| Cierre con QR | Un código de un solo uso que cierra el Gelp | [Cierre con QR](./qr-closing.md) |
| Calificación | Estrellas y un comentario revisado de cada parte | [Calificación](./rating.md) |
| Revisión de comentarios | Los estados de un comentario, y la revisión con IA con una persona como respaldo (en curso) | [Revisión de comentarios](./comment-review.md) |
| Medición | Conteos de uso, nunca quién | [Medición](./measurement.md) |
| Invitaciones | La invitación de registro con un plan, Lite o Pro | [Invitaciones y planes](./invitations.md) |
| Eliminación de cuenta | La ventana de 7 días para cancelar, la purga y «Cuenta eliminada» | [Eliminación de cuenta](./account-deletion.md) |

## La vida de un Gelp

```mermaid
flowchart TD
  P[El Gelper completa el perfil] --> D[Aparece en el directorio]
  D --> S[El Gelpie encuentra al Gelper]
  S --> R[Solicitar Gelp: pendiente]
  R -->|El Gelper confirma| C[Confirmado: se muestran el contacto y la dirección]
  R -->|El Gelper rechaza, una parte cancela o pasa el inicio| E[Termina: sin contacto ni dirección]
  C --> Q[Cierre con QR: cerrado]
  Q --> RT[Cada parte califica a la otra]
```

## Modo del marketplace

Desde la versión 0.8.0 (2026-12-08), el modo del marketplace es una configuración de la plataforma en «Plataforma» de la consola, junto al registro, el inicio de sesión y la búsqueda asistida. Antes de esa versión era una variable de arranque de la API, y un cambio necesitaba un despliegue.

| Posición | Quién llega al marketplace |
|----------|----------------------------|
| `off` | Nadie. Cada ruta del marketplace para usuarios responde 404, y `/api/v1/me` lleva `features.marketplace: false`, así que la app muestra una pantalla que anuncia que llega pronto |
| `invited` | Solo los usuarios con una invitación activa. Las rutas públicas sin sesión funcionan |
| `on` | Todo usuario con sesión |

- La API lee el modo de la base de datos en cada petición, sin caché. Si no puede leerlo, el modo es `off`.
- `GET /api/v1/admin/platform-settings` lo devuelve, y `PUT /api/v1/admin/platform-settings/marketplace` lo cambia. Cada cambio escribe una fila de auditoría, `platform.marketplace_mode_changed`, con el miembro del equipo que lo hizo.
- Producción está en `on` desde el 2026-12-08. Un cambio rige desde la siguiente petición, sin despliegue.
- La app lee `GET /api/v1/me` una vez al iniciar, así Inicio conoce el estado del marketplace antes de dibujarse.
- Las rutas públicas sin sesión (las categorías raíz, la lista de Gelpers y un perfil por alias) no muestran contacto y tienen límite de peticiones. Funcionan mientras el modo no sea `off`. Un perfil Lite le pide al visitante que inicie sesión. Las tarjetas muestran las insignias «Pro» o «Lite», y la insignia no cambia el orden.

## Antes del lanzamiento público

Gelpy está en prelanzamiento: el registro es solo por invitación y el sitio web no se promociona. Antes del lanzamiento público, Gelpy cumple estas condiciones:

1. Un abogado aprueba por escrito la política de privacidad, los términos, la página de cookies y el Libro de Reclamaciones. Hasta entonces las páginas legales llevan el aviso «Borrador en revisión».
2. Los bancos de datos se registran ante la autoridad de protección de datos, y la política de privacidad muestra el código de registro.
3. El Libro de Reclamaciones responde en producción. Esta se cumple: responde desde el 2026-11-15.

## Permisos

Cada módulo de la consola necesita su permiso, y sin él responde 403.

| Área | Permisos |
|------|----------|
| Libro de Reclamaciones | `claims:read`, `claims:respond`, `claims:export` |
| Catálogo | `categories:read`, `categories:create`, `categories:update`, `categories:delete` |
| Configuración de la plataforma, incluidos la búsqueda asistida y el modo del marketplace | `platform:manage` |
| Revisión de calificaciones | `ratings:read`, `ratings:read_comments`, `ratings:moderate` |
| Medición | `pilot:read` |
| Invitaciones de registro y planes | `signup_invites:*`, `plans:assign` |
| Eliminación de cuenta pedida por correo | `app_users:request_deletion` |

El menú de la consola se agrupa en cinco temas.

## Textos legales y sesión web

- **Textos legales.** Cada aceptación y cada consentimiento llevan el hash SHA-256 del texto mostrado, en su idioma, y la app lo envía. Si no coincide, responde 409 `LEGAL_TEXT_OUTDATED` y no se escribe nada.
- **Sesión web.** La app en la web conserva su sesión al recargar con una cookie segura, por 30 días sin uso. La consola todavía pide iniciar sesión al recargar.

## Aún no está

- Revocar desde la consola el acceso de una persona al marketplace.
- El sitio web todavía muestra el marketplace como próximo.

## Páginas relacionadas

- [Marketplace](../product/marketplace-pilot.md)
- [Consola de administración](../product/console.md)
- [Visión general de la arquitectura](../architecture/overview.md)
