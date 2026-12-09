---
sidebar_position: 1
title: Qué funciona en producción
description: Lo que funciona en el entorno de producción de Gelpy, donde el equipo lo prueba antes del lanzamiento, y lo que está previsto.
---

# Qué funciona en producción

Gelpy se está construyendo para conectar a profesionales de servicios generales con personas que necesitan ayuda en casa, con seguridad y confianza. Esta sección describe el producto desde el punto de vista de quienes lo usarán: qué pueden hacer, quién puede hacerlo y si ya está en producción.

:::note Estado

Gelpy está en prelanzamiento y no tiene clientes. «En producción» significa desplegado en el entorno de producción, donde el equipo lo prueba antes del lanzamiento. El registro es solo por invitación, y el sitio web no se promociona.

Estado al 2026-12-09, después de la versión 0.9.0. Solo lo que funciona en producción se describe como disponible. Todo lo demás figura como previsto, y esta sección cambia cuando llega a producción.

:::

## Palabras que se usan aquí

| Palabra | Significado |
|---------|-------------|
| Gelpie | Una persona que necesita ayuda: el cliente |
| Gelper | Un profesional que ofrece un servicio |
| Gelp | Un pedido de ayuda de un Gelpie a un Gelper: una reserva |
| Equipo | El personal de Gelpy que opera la plataforma desde la consola de administración |

## Dónde funciona Gelpy

| Superficie | Para quién | En producción |
|------------|--------------|---------------|
| La app de Gelpy en la web | Gelpies y Gelpers | Desde el 2026-11-03; la app 0.8.0 desde el 2026-12-09 |
| La app de Gelpy en Android | Gelpies y Gelpers | En la pista de prueba interna de Google Play desde el 2026-12-07 (build 0.7.0, paquete `app.gelpy.android`), para las cuentas propias del equipo. No es pública en Google Play. Los cambios de la app le llegan como actualizaciones por aire para su build nativo; los cambios que necesitan un build nativo nuevo esperan al siguiente |
| El sitio web | Cualquiera | Desde el 2026-11-08; el sitio 0.10.0 desde el 2026-12-09, con los textos legales fechados el 2026-12-08 |
| La consola de administración | El equipo de Gelpy | Desde el 2026-11-07; la consola 0.9.0 desde el 2026-12-09. Ver [Consola de administración](./console.md) |

## Qué funciona hoy en producción

Cuentas e inicio de sesión:

| Qué | Dónde |
|-----|-------|
| Crear una cuenta con una invitación del equipo de Gelpy: con correo y contraseña, confirmada por un link en el correo, o con Google, como Gelpie, Gelper o ambos | Web |
| Iniciar sesión con correo y contraseña o con Google, y recuperar una contraseña olvidada | Web y Android |
| Iniciar sesión con una passkey, y crear, listar y revocar passkeys | Web |
| Agregar un número de teléfono y verificarlo por SMS | Web y Android |
| Vincular Google a la cuenta desde Perfil | Web y Android |
| Desbloquear la app con la huella o el rostro | Android |
| Eliminar la cuenta, con 7 días para cancelar. Ver [Eliminación de cuenta](../marketplace/account-deletion.md) | Web y Android, el sitio web o por correo |

El marketplace, encendido desde el 2026-12-08. Ver [Marketplace](./marketplace-pilot.md):

| Qué | Quién |
|-----|-------|
| Armar un perfil público en tres pasos, con fotos de trabajos, disponibilidad y un plan, Lite o Pro | Gelpers |
| Recorrer las categorías, describir la necesidad en pocas palabras y encontrar Gelpers cerca de una dirección guardada | Gelpies |
| Pedirle un Gelp a un Gelper, y confirmarlo o rechazarlo | Gelpies y Gelpers |
| Ver el contacto y la dirección de la otra parte solo mientras el Gelp está confirmado | Gelpies y Gelpers |
| Cerrar el Gelp con un código QR de un solo uso | Gelpies y Gelpers |
| Calificarse, con estrellas, un comentario que revisa el equipo y fotos | Gelpies y Gelpers |
| Ver cuántas veces apareció y se abrió el perfil, como conteos | Gelpers |

Notificaciones: la push "Novedades de Gelpy" en Android, y avisos sobre cada Gelp por push, correo y la campana de la app. Ver [Notificaciones](./notifications.md).

El sitio web tiene sus páginas públicas, las páginas de privacidad, cookies y términos, el [Libro de Reclamaciones](./complaints-book.md), que recibe un reclamo sin cuenta, y la página que explica cómo eliminar una cuenta. El sitio web mide su propio uso con Google Analytics y Microsoft Clarity solo si la persona lo permite, en "Preferencias de cookies".

## Los textos legales del 2026-12-08

El sitio 0.10.0 publica la política de privacidad, los términos y la política de cookies, en español e inglés, fechados el 2026-12-08. Cada página sigue llevando el aviso «Borrador en revisión» hasta que un abogado la apruebe por escrito.

- La política de privacidad agrega una sección sobre los asistentes conectados: qué puede leer un asistente, quién lo recibe, qué guarda Gelpy y cómo una persona lo desconecta. También dice qué guarda Gelpy sobre las cuentas admitidas para conectar uno.
- Los términos agregan las reglas de los asistentes conectados: solo leen, y los datos de la app prevalecen sobre lo que diga un asistente.
- La política de cookies agrega una cookie necesaria de 10 minutos, que fija el host de autorización de asistentes cuando una persona empieza a conectar un asistente.
- Desde el 2026-12-06 la política de privacidad y los términos también cubren las calificaciones en ambas direcciones.

La app registra el texto exacto que cada persona aceptó: cada aceptación lleva el hash del texto mostrado, en su idioma.

## Previsto

Estas capacidades aún no están en producción:

- **El conector de asistentes:** acceso de solo lectura para un asistente que la persona elige, por invitación y solo para cuentas admitidas. Está desplegado, y la lista de cuentas admitidas está vacía, así que ninguna cuenta puede conectarse todavía. Ver [Conector de asistentes](../security/assistant-connector.md).
- **La revisión automática de los comentarios de las calificaciones con IA**, con la revisión del equipo como respaldo. Se está construyendo.
- **La app de Android:** las passkeys, que la app ofrece pero que todavía no funcionan en el build de Google Play; y la publicación abierta en Google Play.
- **Reglas de cuenta:** agregar el otro tipo de cuenta desde Perfil.
- **Notificaciones:** un envío repetido que sale una sola vez, y las push en el idioma de quien las recibe.
- **La analítica de uso** de la app con Google Analytics y Microsoft Clarity, que solo se enciende con el permiso de la persona. Otros datos técnicos y de funcionamiento se tratan sin ese permiso, como explica la [política de privacidad](https://gelpy.app/privacidad/).
- **Headquarters**, la vista de oficina del equipo de agentes, que corre solo en la consola de test. Ver [Headquarters](../framework/headquarters.md).

## En esta sección

- [Cuentas y perfil](./accounts.md)
- [Notificaciones](./notifications.md)
- [Consola de administración](./console.md)
- [Libro de Reclamaciones](./complaints-book.md)
- [Marketplace](./marketplace-pilot.md)
- [Visión general del marketplace para desarrolladores](../marketplace/overview.md)

## Páginas relacionadas

- [Visión general de la arquitectura](../architecture/overview.md)
- [Identidad e inicio de sesión](../security/identity.md)
- [Visión general de la calidad](../quality/overview.md)
