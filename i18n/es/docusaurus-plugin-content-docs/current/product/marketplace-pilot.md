---
sidebar_position: 6
title: Marketplace (en test)
description: Qué hace el marketplace de la Fase 2 para Gelpies y Gelpers, y qué lo mantiene cerrado hasta el lanzamiento.
---

# Marketplace (en test)

El marketplace es donde un Gelpie encuentra al Gelper adecuado cerca de casa. Gelpy lo abre primero de forma controlada, solo con personas invitadas (ADR-0019).

:::note Estado

Construido y funcionando en el entorno de test, aún no lanzado. En producción el marketplace está apagado, y la app muestra en su lugar una pantalla que anuncia que llega pronto. Abre solo cuando se cumpla la compuerta de lanzamiento, y entonces solo para personas invitadas. Los módulos del equipo ya funcionan en la consola de administración en producción, detrás de sus permisos.

:::

## Qué hace

| Para | Qué |
|------|-----|
| Gelpers | Arman un perfil en tres pasos (sus oficios y servicios, una descripción y los distritos donde trabajan), y luego agregan detalles opcionales: una tarifa de referencia, su disponibilidad y fotos de sus trabajos |
| Gelpers | Confirman o rechazan cada Gelp, lo cierran con un código QR y califican al cliente |
| Gelpers | Ven cómo los clientes encuentran su perfil, solo como conteos |
| Gelpies | Recorren las categorías abiertas, o describen lo que necesitan y reciben un oficio sugerido |
| Gelpies | Guardan los lugares donde necesitan ayuda, ven a los Gelpers de un distrito y abren el perfil público de un Gelper |
| Gelpies | Piden un Gelp, ven el contacto del Gelper cuando está confirmado y califican al Gelper después del cierre |

El pago queda fuera de Gelpy: el cliente le paga al Gelper directamente.

## Reglas que protegen a las personas

- **Un perfil completo.** Un Gelper aparece solo con un nombre visible, al menos un oficio y un servicio, una descripción, un distrito activo y un celular verificado. Un perfil completo no significa una persona verificada, y el perfil nunca afirma una verificación de antecedentes.
- **Lo que ven los clientes.** El nombre visible es el nombre y la inicial del apellido. El perfil público nunca muestra un teléfono, un correo, una dirección ni el nombre completo.
- **El contacto.** Cada parte ve el teléfono y el correo de la otra solo después de que el Gelper confirma el Gelp.
- **Calificaciones.** Las estrellas y los comentarios aparecen solo cuando se cierran Gelps reales. Un comentario se muestra solo después de la revisión del equipo, y nunca se retiene por ser negativo. Los perfiles muestran «Nuevo» hasta la primera reseña.
- **Direcciones.** Las direcciones de un Gelpie nunca son públicas. En Android, el teléfono puede confirmar una dirección con su ubicación; Gelpy guarda solo la fecha, nunca la ubicación.
- **Búsqueda asistida.** La app envía solo el texto de la búsqueda, y Gelpy le quita los correos y los números largos. Un servicio de IA (Anthropic) sugiere un oficio del catálogo activo. Gelpy no le envía el nombre, el correo ni ningún dato de la cuenta, y no guarda el texto. El resto del texto va tal como se escribió.
- **Estadísticas.** Un Gelper ve solo conteos, nunca quién vio su perfil.

## Para desarrolladores

La sección [Marketplace](../marketplace/overview.md) describe cada módulo, sus rutas, sus permisos, el modo del marketplace y la compuerta de lanzamiento.

## Páginas relacionadas

- [Qué funciona en producción](./overview.md)
- [Consola de administración](./console.md)
- [Visión general del marketplace](../marketplace/overview.md)
