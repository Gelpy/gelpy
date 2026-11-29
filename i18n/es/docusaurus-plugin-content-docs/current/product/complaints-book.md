---
sidebar_position: 5
title: Libro de Reclamaciones
description: El Libro de Reclamaciones virtual de Gelpy, como pide la ley peruana.
---

# Libro de Reclamaciones

Como atenderá a consumidores también por internet, Gelpy tiene un Libro de Reclamaciones virtual, como pide la ley peruana. Es un formulario en el sitio web que cualquier persona puede usar, y un módulo en la consola de administración donde el equipo responde.

:::note Estado

En producción desde el 2026-11-15: el formulario del sitio web, la constancia, los correos y el módulo de la consola de administración. La app en la web lo enlaza; la app de Android recibe los enlaces con su próximo build.

:::

## Quién puede hacer qué

| Acción | Cualquier persona | Equipo |
|--------|-------------------|--------|
| Presentar un reclamo o una queja, sin cuenta | Sí | — |
| Recibir una constancia con un número y una copia por correo. Si la copia no se puede enviar, la constancia en pantalla lo dice y pide imprimirla o guardarla | Sí | — |
| Leer, responder, exportar e imprimir los reclamos, y reenviar un correo de respuesta que no se pudo enviar | — | Sí, con el permiso |

## El flujo

```mermaid
sequenceDiagram
  participant C as Consumidor
  participant W as Formulario del sitio web
  participant G as Gelpy
  participant T as Equipo
  C->>W: Llena el reclamo y acepta
  W->>G: Envía el reclamo
  G->>G: Le da el siguiente número y su fecha límite
  G-->>W: Constancia con el número, la fecha y los datos
  G-->>C: Copia por correo
  T->>G: Abre el reclamo en la consola
  T->>G: Escribe y confirma la respuesta
  G-->>C: Respuesta por correo
```

## Cómo funciona

- El formulario está en el sitio web, en español (`/libro-de-reclamaciones/`) e inglés (`/en/complaints-book/`), y no necesita cuenta. La página define qué es un reclamo y qué es una queja, y muestra los datos del proveedor y un aviso.
- El formulario pide los datos que lista la norma (DS 011-2011-PCM): la identidad y los datos de contacto de quien reclama, lo que se contrató, el detalle del reclamo y el pedido. Para un menor de edad, el nombre, la dirección, el teléfono y el correo de su apoderado son todos obligatorios; para un adulto, deben estar todos vacíos.
- Cada reclamo pasa por una verificación antibots de Cloudflare Turnstile.
- El envío se rinde a los 45 segundos, muestra un reintento y conserva los campos. Con JavaScript apagado, un aviso explica cómo contactar al proveedor. La pantalla de la constancia avisa antes de que se pierda.
- Cada reclamo recibe un número correlativo de su año. La constancia muestra el número, la fecha, la fecha límite de la respuesta y los datos enviados. Se puede imprimir o guardar como PDF.
- Si la copia por correo falla, Gelpy la reintenta sola, hasta 3 veces.
- Gelpy responde en un plazo de 15 días hábiles, por correo. Presentar un reclamo no impide que el consumidor acuda a Indecopi, la autoridad de protección al consumidor.
- Un reclamo presentado no se puede borrar ni cambiar: solo cambian su estado y su respuesta. Los reclamos se guardan al menos 2 años, como pide la norma.
- En la consola, la lista muestra el número, la fecha, el tipo, el estado y los días hábiles que quedan de cada reclamo, y marca los que vencen pronto o ya vencieron. Una respuesta necesita una confirmación y, una vez enviada, no se puede editar. Si el correo de la respuesta no se pudo enviar, el reclamo lo dice, y un miembro del equipo que responde reclamos puede reenviarlo.
- El enlace aparece en la página de inicio y el pie del sitio web, en las pantallas de bienvenida, inicio de sesión e Inicio de la app, y en las dos pantallas del onboarding. La app abre la página en el navegador.
- El Libro de Reclamaciones no depende del marketplace: funciona con el marketplace encendido o apagado.

## Datos personales

- Solo los miembros del equipo con el permiso ven los datos personales de un reclamo, en la consola. Solo `claims:read` ve el documento de identidad.
- Los datos de un reclamo nunca van a la barra de direcciones del navegador, a su almacenamiento ni a los logs, y los logs nunca guardan el texto de un reclamo.

## Para desarrolladores

### Datos

- Las tablas `claims` y `claim_responses`, más tablas para las copias reintentadas, un correo corregido, una respuesta por correo postal y los adjuntos.
- El rol de la API nunca borra reclamos, y la base de datos impide las escrituras inconsistentes.

### Presentar un reclamo

- `POST /api/v1/claims` no pide sesión y solo acepta los orígenes del sitio web.
- Un campo o una aceptación que falta responde 400 `VALIDATION_FAILED`. Un token de Turnstile que falta, inválido, vencido, reusado o que no corresponde responde 400 `CAPTCHA_FAILED`.
- La constancia lleva el número, la fecha, la hora y los datos enviados. La fecha límite es 15 días hábiles después, sin contar fines de semana ni los feriados del Perú de una lista en el código para 2026 y 2027.
- Primero corre la verificación de Turnstile y luego la de duplicados. El mismo cuerpo dentro de 10 minutos, con un token nuevo y válido, responde 201 con la primera constancia y no envía una segunda copia. Un reintento que reenvía un token ya usado responde 400 `CAPTCHA_FAILED` y no guarda nada, así que un reintento necesita un token nuevo.
- Después de 3 copias a un mismo correo en 24 horas, el reclamo igual se registra y solo se retiene la copia (`copySent: false`). Hay textos aprobados para una copia retenida y para demasiados reclamos desde una misma red.
- Los reintentos de la copia corren desde una cola en el servidor, y la consola muestra «copia no entregada».

### Consola

| Ruta | Permiso |
|------|---------|
| `GET /api/v1/admin/claims` | `claims:read` |
| `GET /api/v1/admin/claims/:id` | `claims:read` |
| `POST /api/v1/admin/claims/:id/response/email` | `claims:respond` |
| La exportación CSV | `claims:export` |

- Sin el permiso, una ruta responde 403.
- Una respuesta registra quién y cuándo, se envía por correo y no puede cambiar una vez enviada.
- Un miembro del equipo puede registrar un reclamo que llegó por correo, con ese correo adjunto.
- La consola tiene la lista, con los días hábiles que quedan y los reclamos vencidos marcados; el detalle; una hoja de impresión A4, siempre clara; la respuesta; la exportación; «Reenviar el correo»; y los datos del apoderado.

### Compuertas

- Cada despliegue de la API comprueba el preflight CORS de la ruta de reclamos, y espera un 204 que permita `POST`.
- Las transacciones dan tiempo a una conexión fría a la base de datos.

## Aún no está

- La purga al vencer el plazo de 2 años, que espera el plazo del abogado.
- Una respuesta estándar en una sola página A4.
- Filtrar y paginar la lista de la consola en el servidor. Hoy la lista se detiene en 5,000 reclamos, con un aviso.
- El inventario de bancos de datos, que espera el registro del dueño ante la autoridad de protección de datos.

## Páginas relacionadas

- [Qué funciona en producción](./overview.md)
- [Consola de administración](./console.md)
- [Sitio web comercial](../architecture/website.md)
- [Visión general del marketplace](../marketplace/overview.md)
