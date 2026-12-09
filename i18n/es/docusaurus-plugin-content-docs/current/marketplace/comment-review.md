---
sidebar_position: 8.5
title: Revisión de comentarios
description: La vida de un comentario de una calificación, de pendiente a publicado, retenido o quitado, y la revisión con IA con una persona como respaldo, su interruptor, su cola y el pedido del autor.
---

# Revisión de comentarios

Cada comentario de una calificación se revisa antes de que alguien lo vea. Hoy una persona del equipo revisa cada uno. La revisión con IA suma un primer lector: un modelo de IA publica un comentario, lo retiene por uno de cuatro motivos o lo deja para una persona.

:::note Estado

En curso. La revisión de una persona está en producción. El contrato de la base de datos de la revisión con IA está en staging; su API está en curso, y su interruptor sale en `off`.

:::

## Los estados de un comentario

```mermaid
stateDiagram-v2
  [*] --> pending: Se envía la calificación con un comentario
  pending --> published: La IA o una persona
  pending --> withheld: La IA o una persona
  pending --> observed: Solo la IA (no puede decidir, o falla)
  observed --> published: Una persona
  observed --> withheld: Una persona
  withheld --> observed: El autor pide una vez a una persona (solo retención de la IA)
  published --> withheld: Una persona
  withheld --> published: Una persona
  withheld --> removed: Una persona
  removed --> [*]
```

| Estado | Significado | Se muestra |
|--------|-------------|------------|
| `pending` | Espera su primera revisión | No |
| `observed` | Espera a una persona: la IA no pudo decidir, o el autor pidió la revisión de una persona | No |
| `published` | Aprobado | Sí, a quien puede ver la calificación |
| `withheld` | No se muestra, con un motivo de una lista cerrada | No |
| `removed` | Final: el comentario se vacía y se conservan las estrellas | No |

- Solo se muestra un comentario `published`, lo haya publicado quien lo haya publicado.
- Un comentario nunca vuelve a `pending`, nada sale de `removed`, y a `removed` se llega solo desde `withheld`.
- La base de datos hace cumplir cada paso: cualquier otro paso se rechaza.

## Quién decide: el origen de la revisión

Cada paso de revisión registra su origen:

| Origen | Quién | Reglas |
|--------|-------|--------|
| `human` | Un miembro de la consola con los permisos de calificaciones, nombrado en la fila | Cualquier paso salvo el de `pending` a `observed` |
| `ai` | La revisión con IA de la API | Solo al salir de `pending`, nunca con un revisor nombrado, solo mientras el interruptor está encendido, y solo en un comentario escrito después de encenderlo |

La base de datos marca la hora de cada paso de revisión. La API escribe un evento de auditoría por paso, así que la historia de un comentario está en la auditoría, no en la fila.

## La revisión con IA

```mermaid
flowchart TD
  P[Comentario pendiente, escrito después de encender el interruptor] --> AI[El modelo de IA lee el texto]
  AI -->|Cumple las reglas| PUB[published]
  AI -->|Datos sensibles, datos de otras personas, un contacto externo, insultos o amenazas| W[withheld, con su motivo]
  AI -->|No es claro, podría ser discriminatorio, policía o un delito| O[observed: decide una persona]
  AI -->|Falla, tarda demasiado o responde fuera de la lista cerrada| O
  W --> N[El autor ve un aviso en la app]
  N -->|Pedir revisión, una vez| O
```

### Las reglas

- **Publicar** un comentario que cumple las reglas. Un comentario nunca se retiene por ser negativo: se muestran los buenos y los malos.
- **Retener** por uno de cuatro motivos, de una lista cerrada: datos sensibles (`sensitive_data`), datos de otras personas (`third_party_data`), un contacto para seguir fuera de Gelpy (`off_platform_contact`), o insultos o amenazas (`abuse_or_threat`).
- **Observar**, para que decida una persona, cuando la respuesta no es concluyente (`inconclusive`), cuando el modelo pide una persona (`needs_human`), por ejemplo ante lo que podría ser discriminatorio o menciona a la policía o un delito, y cuando no se puede llegar al modelo o falla (`ai_unavailable`).

La IA revisa solo el texto. Nunca cambia las estrellas ni el promedio, y las fotos de una calificación las sigue revisando una persona.

### Qué recibe el modelo

Solo el texto del comentario, hasta 280 caracteres, con sus estrellas y si lo escribió un Gelpie o un Gelper. Nunca un id, un nombre, la reserva ni un distrito. El modelo es un modelo de IA de Anthropic, al que se llega por el mismo relay que la [búsqueda asistida](./assisted-search.md). Su respuesta es una de un conjunto cerrado de salidas y nunca repite el texto.

### El interruptor

- `rating_ai_review` en la configuración de la plataforma: `off` (cada comentario espera a una persona, como antes) u `on`. Está en `off` en todos los entornos hasta que el equipo lo encienda en la consola.
- Al encenderlo, la base de datos marca `rating_ai_review_on_since`. Solo un comentario escrito en ese momento o después va a la IA; uno anterior conserva la revisión de una persona, como prometía la política de privacidad cuando se escribió.
- La API lee el interruptor en cada corrida y lo trata como `off` cuando no puede leerlo.
- Cada cambio escribe el evento de auditoría `platform.rating_ai_review_changed`, con el valor anterior y el nuevo.

### El pedido del autor

Cuando la IA retiene un comentario, su autor ve un aviso en la app con el motivo, en palabras simples. Desde ahí, el autor puede pedir una vez la revisión de una persona, con una nota opcional de 1 a 500 caracteres:

- El comentario pasa a `observed` con el motivo `author_request`. El motivo de la IA queda para la persona que decide.
- Solo se puede apelar así una retención de la IA, y una sola vez por calificación.
- La nota es un dato personal del autor. Se vacía si el comentario se quita.
- El autor también puede escribir a la dirección de privacidad de Gelpy, y recibe respuesta dentro de 10 días hábiles.

## La cola

La cola de la consola guarda los comentarios `pending` y `observed`, del más antiguo al más nuevo, por páginas. Un miembro con `ratings:read`, `ratings:read_comments` y `ratings:moderate` decide cada comentario observado: lo publica, o lo retiene con un motivo. Esa persona también puede revertir cualquier decisión de la IA, y el paso registra quién y cuándo.

## Páginas relacionadas

- [Calificación](./rating.md)
- [Búsqueda asistida](./assisted-search.md)
- [Consola de administración](../product/console.md)
