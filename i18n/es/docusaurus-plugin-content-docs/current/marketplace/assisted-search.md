---
sidebar_position: 3.5
title: Búsqueda asistida
description: Cómo la búsqueda asistida convierte las palabras de un cliente en un oficio del catálogo, qué le envía al modelo de IA y qué nunca le envía, sus límites y sus respaldos.
---

# Búsqueda asistida

Un cliente escribe lo que necesita con sus propias palabras, y la búsqueda asistida sugiere un oficio del catálogo activo. Luego la app abre los Gelpers de ese oficio.

:::note Estado

En producción, detrás de su interruptor en «Plataforma» de la consola.

:::

## El flujo

```mermaid
sequenceDiagram
  participant A as App (Inicio)
  participant API as Contenedor de la API
  participant R as Relay en el Worker de la API
  participant M as Modelo de IA (Anthropic)
  A->>API: El texto y la dirección elegida
  API->>API: Revisa el interruptor, el tipo cliente y los límites
  API->>API: Recorta a 200 caracteres, quita correos y secuencias de 7 o más dígitos
  API->>R: El texto limpio y el catálogo activo
  R->>M: Petición con la clave del proveedor, que solo tiene el relay
  M-->>R: Un código de categoría, o sin coincidencia
  R-->>API: La respuesta
  API->>API: Comprueba el código contra el catálogo activo
  API->>API: Escribe el registro de la búsqueda, nunca el texto
  API-->>A: Una categoría, o sin coincidencia
  A->>A: Abre los Gelpers de ese oficio, o Explorar
```

- La caja está al pie de Inicio, solo para el tipo cliente. Una línea debajo dice, antes de enviar nada, que el texto va a un servicio de IA.
- La app muestra «Gelping…» mientras espera.
- El modelo es un modelo de IA de Anthropic, al que se le pide una respuesta estructurada: un código del catálogo activo, o sin coincidencia.
- La clave del proveedor vive solo en el relay del Worker de la API. Nunca llega al contenedor de la API.

## Qué se envía y qué no

| Se envía al modelo | Nunca se envía |
|--------------------|----------------|
| El texto, de 1 a 200 caracteres tras recortarlo, sin correos ni secuencias de 7 o más dígitos | El id de la cuenta, el nombre, el correo ni el teléfono |
| El catálogo activo de oficios | La dirección, el distrito ni la ubicación |
| | La dirección IP |

- El resto del texto va tal como lo escribió el cliente, así que un nombre escrito en la búsqueda llega al modelo.
- La inferencia es global, sin región fija, por eso la política de privacidad dice «Estados Unidos y otros países».
- Anthropic no entrena con el texto. Lo guarda 30 días como máximo, o hasta 2 años si sus sistemas lo marcan por incumplir sus políticas de uso.

## Qué guarda Gelpy

- **Nunca el texto.** No se guarda en la base de datos, los logs, la auditoría ni un reporte de errores.
- **Un registro por cada búsqueda que llegó al modelo**, en `assisted_searches`: el cliente, el distrito de la dirección elegida o ninguno, la categoría sugerida o ninguna, un resultado cerrado (`matched`, `no_match` o `error`) y la fecha y hora.
- El registro se guarda mientras exista la cuenta, y se borra con ella.
- Una búsqueda que frenan el interruptor o un límite no deja registro y no envía nada.

## Límites y respaldos

| Situación | Respuesta | Qué hace la app |
|-----------|-----------|-----------------|
| El interruptor está apagado | Un código que la app lleva a su propio filtro | Filtra el catálogo en el dispositivo; no sale nada |
| Se alcanza un límite por cliente por hora, o el límite global por día | 429 `RATE_LIMITED`, con `retry-after` | El mismo filtro en el dispositivo |
| El modelo se niega, tarda demasiado (unos 8 segundos) o responde un código fuera del catálogo | Sin coincidencia, nunca un 500 | Abre Explorar para elegir una categoría |
| La cuenta no tiene el tipo cliente | 403 `CLIENT_REQUIRED` | — |
| El modo del marketplace está en `off` | 404 | La pantalla de próximamente |

Los límites se pueden configurar, y el equipo enciende o apaga el interruptor con `PUT /api/v1/admin/platform-settings/assist`, con `platform:manage`. Cada cambio escribe una fila de auditoría. `GET /api/v1/config` le dice a la app si el interruptor está encendido.

## Calidad

Un conjunto fijo de 40 pedidos ficticios en español del Perú, cada uno con su oficio esperado, mide el modelo: tiene que acertar al menos 36, o responder sin coincidencia donde no encaja ninguno.

## Aún no está

- Reservar la cuota de búsquedas antes de llamar al modelo.
- Mostrar a los Gelpers las búsquedas por oficio y distrito.

## Páginas relacionadas

- [Categorías](./categories.md)
- [Directorio y fotos](./directory-photos.md)
- [Visión general del marketplace](./overview.md)
