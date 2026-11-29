---
sidebar_position: 1
title: Visión general del marketplace
description: Cómo encaja el marketplace de la Fase 2, sus módulos, sus permisos, el modo del marketplace y la compuerta de lanzamiento.
---

# Visión general del marketplace

La Fase 2 construye el marketplace: un Gelpie encuentra a un Gelper cerca de casa, pide un Gelp, se encuentra con el Gelper, cierra el Gelp con un código QR, y ambos se califican. Esta sección es para desarrolladores: muestra cómo encajan los módulos, quién puede hacer qué y qué mantiene cerrado el marketplace hasta el lanzamiento.

:::note Estado

Construido y funcionando en el entorno de test, aún no lanzado. En producción el marketplace está apagado: sus rutas responden 404 hasta que se cumpla la compuerta de lanzamiento de abajo. Los módulos de administración y el Libro de Reclamaciones funcionan en producción detrás de sus permisos.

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
| Categorías | El catálogo de oficios y servicios, y la búsqueda asistida | [Categorías](./categories.md) |
| Directorio y fotos | Explorar, el perfil público, las direcciones del cliente y las fotos de trabajos | [Directorio y fotos](./directory-photos.md) |
| Reservas | «Solicitar Gelp», los estados de un Gelp y sus avisos | [Reservas](./bookings.md) |
| Contacto | El teléfono y el correo, visibles solo en un Gelp confirmado | [Revelación del contacto](./contact.md) |
| Cierre con QR | Un código de un solo uso que cierra el Gelp | [Cierre con QR](./qr-closing.md) |
| Calificación | Estrellas y un comentario revisado de cada parte | [Calificación](./rating.md) |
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

La API lee `MARKETPLACE_MODE`, con tres valores. Cualquier otro valor significa `off`.

| Valor | Quién llega al marketplace |
|-------|----------------------------|
| `off` | Nadie. Cada ruta del marketplace para usuarios responde 404, y `/api/v1/me` lleva `features.marketplace: false`, así que la app muestra una pantalla que anuncia que llega pronto |
| `invited` | Solo los usuarios con una invitación activa. Una invitación revocada cierra el acceso en la siguiente petición |
| `on` | Todo usuario con sesión |

- El entorno de test corre `on`. Producción corre `off` hasta que se cumpla la compuerta de lanzamiento; entonces el dueño aprueba `invited` por escrito.
- La app lee `GET /api/v1/me` una vez al iniciar, así Inicio conoce el estado del marketplace antes de dibujarse.
- Las rutas públicas sin sesión (las categorías raíz, la lista de Gelpers y un perfil por alias) no muestran contacto y tienen límite de peticiones. Funcionan mientras el modo no sea `off`. Un perfil Lite le pide al visitante que inicie sesión. Las tarjetas muestran las insignias «Pro» o «Lite», y la insignia no cambia el orden.

## La compuerta de lanzamiento

Ningún usuario entra al marketplace antes de que se cumplan las tres:

1. Un abogado aprobó por escrito la política de privacidad, los términos, la página de cookies y el Libro de Reclamaciones.
2. Los bancos de datos están registrados ante la autoridad de protección de datos, y la política de privacidad muestra el código de registro.
3. El Libro de Reclamaciones responde en producción.

## Permisos

Cada módulo de la consola necesita su permiso, y sin él responde 403.

| Área | Permisos |
|------|----------|
| Libro de Reclamaciones | `claims:read`, `claims:respond`, `claims:export` |
| Catálogo | `categories:read`, `categories:create`, `categories:update`, `categories:delete` |
| Configuración de la plataforma, incluida la búsqueda asistida | `platform:manage` |
| Revisión de calificaciones | `ratings:read`, `ratings:read_comments`, `ratings:moderate` |
| Medición e invitaciones de acceso | `pilot:read`, `pilot:invite`, `pilot:update` |
| Invitaciones de registro y planes | `signup_invites:*`, `plans:assign` |

El menú de la consola se agrupa en cinco temas.

## Otros cambios en test

- **Textos legales.** Cada aceptación y cada consentimiento pueden llevar el hash SHA-256 del texto mostrado, en su idioma. Si no coincide, responde 409 `LEGAL_TEXT_OUTDATED` y no se escribe nada. La app aún no envía los hashes.
- **Sesión web.** La app en la web conserva su sesión al recargar con una cookie segura, por 30 días sin uso. La consola todavía pide iniciar sesión al recargar.

## Páginas relacionadas

- [Marketplace](../product/marketplace-pilot.md)
- [Consola de administración](../product/console.md)
- [Visión general de la arquitectura](../architecture/overview.md)
