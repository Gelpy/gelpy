---
sidebar_position: 6
title: Marketplace
description: Cómo los Gelpies encuentran y reservan Gelpers, y las reglas que protegen a ambos.
---

# Marketplace

El marketplace es donde un Gelpie encuentra al Gelper adecuado cerca de casa, le pide un Gelp, y ambos se califican después del trabajo. Abre primero como un piloto controlado, solo con personas invitadas (ADR-0019). La vista para desarrolladores está en [Visión general del marketplace](../marketplace/overview.md).

:::note Estado

En producción. El marketplace salió con la versión 0.6.0 (2026-11-28), y el equipo lo encendió el 2026-12-08. Gelpy está en prelanzamiento: solo tienen cuenta las personas con una invitación de registro.

:::

## Qué hace

| Para | Qué |
|------|-----|
| Gelpers | Armar un perfil en tres pasos (sus oficios y servicios, una descripción y los distritos donde trabajan), y luego agregar disponibilidad, fotos de trabajos y detalles opcionales como una tarifa de referencia |
| Gelpers | Confirmar o rechazar cada Gelp, y cerrarlo con un código QR |
| Gelpers | Ver cómo los encuentran los clientes: cuántas veces apareció y se abrió el perfil, solo como conteos |
| Gelpies | Recorrer las categorías abiertas, ver los Gelpers del distrito de una dirección guardada y abrir el perfil público de un Gelper |
| Gelpies | Guardar los lugares donde necesitan ayuda, como la casa o la oficina |
| Gelpies | Describir la necesidad en pocas palabras y recibir un oficio sugerido |
| Gelpies | Pedirle un Gelp a un Gelper con «Solicitar Gelp»: una nota, hasta 4 fotos, un día, una hora y una dirección |
| Ambos | Calificarse después del cierre, con estrellas, un comentario y fotos |

El pago queda fuera de Gelpy: el cliente le paga directamente al Gelper. El equipo enciende o apaga la búsqueda asistida en la consola.

## Encontrar y reservar un Gelper

```mermaid
flowchart TD
  I[Inicio en modo Gelpie] --> E[Explorar por categoría]
  I --> B[Describir la necesidad]
  B --> M{¿Se sugiere un oficio?}
  M -- Sí --> LIST
  M -- No --> E
  E --> C[Elegir una categoría]
  C --> LIST[Gelpers del distrito de la dirección elegida]
  LIST --> PR[Perfil público]
  PR --> R[Solicitar Gelp]
  R --> CF[El Gelper confirma]
  CF --> Q[Cierre con QR]
  Q --> RT[Ambos se califican]
```

## Reglas que protegen a las personas

- **Un perfil completo.** Un Gelper aparece en la lista solo con un nombre visible, al menos un oficio y un servicio, una descripción, un distrito activo y un teléfono verificado. Un perfil completo no significa una persona verificada, y el perfil nunca afirma una revisión de antecedentes.
- **Lo que ven los clientes.** El nombre visible es el primer nombre y la inicial del apellido, o solo el primer nombre. El perfil público muestra los oficios, los servicios, la descripción, los distritos y, solo si están puestos, los detalles opcionales. Nunca muestra un teléfono, un correo, una dirección ni el nombre completo.
- **La foto.** Un Gelper puede mostrar la foto de Google de su cuenta solo si marca una casilla, y puede desmarcarla en cualquier momento. Gelpy no guarda una copia.
- **Calificaciones honestas.** Los perfiles muestran que son nuevos hasta que existan calificaciones. No se inventan estrellas, promedios ni conteos de trabajos. Un comentario se muestra solo después de que el equipo lo revisa, y nunca se retiene por ser negativo.
- **El contacto.** El teléfono, el correo y la dirección completa se muestran solo a las dos partes de un Gelp confirmado, y nunca antes ni después.
- **Direcciones.** Las direcciones de un Gelpie nunca son públicas. En Android, el Gelpie puede confirmar una dirección con la ubicación del teléfono: el teléfono la compara con la dirección, y Gelpy solo recibe que coinciden y la fecha, nunca la ubicación.
- **Búsqueda asistida.** La app envía solo el texto de la búsqueda, y Gelpy le quita correos y números largos. Un servicio de inteligencia artificial (Anthropic) sugiere un oficio del catálogo activo. Gelpy no le envía el nombre, el correo ni ningún dato de la cuenta. Gelpy no guarda el texto. Anthropic lo borra en 30 días como máximo, o en hasta 2 años si sus sistemas lo marcan por incumplir sus políticas de uso. Un aviso debajo de la caja de búsqueda dice que el texto va a un servicio de inteligencia artificial antes de enviar nada.
- **Estadísticas.** Un Gelper ve solo conteos, nunca quién vio su perfil.

## Páginas relacionadas

- [Qué funciona en producción](./overview.md)
- [Visión general del marketplace](../marketplace/overview.md)
- [Cuentas y perfil](./accounts.md)
- [Visión general de la arquitectura](../architecture/overview.md)
