---
sidebar_position: 2
title: Perfil del Gelper
description: El asistente que arma el perfil público de un Gelper, qué hace completo un perfil y las partes opcionales.
---

# Perfil del Gelper

Un asistente corto arma el perfil público del Gelper. Un perfil está «completo» solo con lo que los clientes necesitan, y un perfil completo en un oficio abierto aparece en el directorio.

:::note Estado

En producción. El código del marketplace salió con la versión 0.6.0 (2026-11-28), y el marketplace está abierto desde el 2026-12-08, cuando el equipo puso el modo del marketplace en `on`. Gelpy está en prelanzamiento: el registro es solo por invitación.

:::

## Para usuarios

- **Tres pasos obligatorios**, que se muestran como «Paso n de 3»:
  1. «Oficio»: uno o más oficios, cada uno con al menos un servicio.
  2. «Así te verán»: la descripción. El servidor deriva el nombre visible.
  3. «Distritos»: dónde trabaja el Gelper.
- Sigue una pantalla de éxito, con una vista previa y una pregunta opcional con chips: cómo conociste Gelpy.
- Sin un celular verificado, primero aparece un paso «Confirma tu celular» que no se puede saltar. Sin nombre, el Gelper lo pone en Perfil > Cuenta.
- Un Gelper puede tener varios oficios. Un oficio que aún no abre muestra «Abre pronto»: el perfil se guarda pero queda fuera del directorio.
- El nombre público es el nombre más la inicial del apellido, como «Ana P.», nunca el nombre completo.

### «Mejora tu perfil»

Las partes opcionales:

- **«Tarifa»**: «desde S/ X por hora», las horas mínimas y una etiqueta «Emito recibos por honorarios». La etiqueta es una declaración del propio Gelper; Gelpy no la verifica.
- **«Detalles»**: características por oficio, como transporte propio o herramientas propias, y los idiomas de la app (español e inglés).
- **Disponibilidad**: horario semanal, hasta 2 rangos por día, en pasos de 30 minutos, hora de Lima. «Atiendo emergencias» aparece solo en los oficios que admiten emergencias. Las etiquetas «Atiende temprano» (un inicio antes de las 8:00 a. m.) y «Atiende de noche» (después de las 8:00 p. m.) se derivan. Sin horario, el Gelper sigue listado pero «Solicitar Gelp» está apagado.
- **Fotos**: ver [Directorio y fotos](./directory-photos.md).

La foto de Google se muestra solo después de una autorización expresa que el Gelper puede revocar, desmarcada por defecto. Una cuenta de correo y contraseña puede vincular Google desde Perfil («Vincula tu Google»).

### Modos

Una persona con los dos tipos de cuenta cambia entre «Modo Gelpie / Modo Gelper» en Perfil.

| Modo | Pestañas |
|------|----------|
| Gelpie | Inicio, Explorar, Mis Gelps, Perfil |
| Gelper | Inicio, Mis Gelps, Estadísticas, Perfil |

Perfil es una lista de filas, y cada una abre una pantalla.

## Para desarrolladores

### Datos

- Tablas: `gelper_profiles`, `gelper_categories`, `gelper_services`, `gelper_districts`, `features`, `category_features`, `app_languages`, el horario semanal y `geo_areas`.
- `geo_areas` es recursiva, del país al distrito. Solo 5 distritos están activos: Miraflores, San Isidro, San Borja, Magdalena del Mar y San Miguel. Los otros 45 distritos de Lima Metropolitana se cargan inactivos, y un trigger de la base de datos solo permite distritos activos en un perfil.

### Rutas

| Ruta | Qué hace |
|------|----------|
| `GET` y `PUT /api/v1/me/gelper-profile` | Lee el perfil, lo guarda paso a paso y lista los pasos que faltan |
| `PUT /api/v1/me/gelper-profile/availability` | Guarda el horario semanal |
| `GET /api/v1/catalog/categories`, `GET /api/v1/catalog/districts` | El catálogo y los distritos |
| `PATCH /api/v1/me`, `PUT /api/v1/me/name` | La cuenta y el nombre |
| `POST /api/v1/me/identities/google` | Vincula Google |
| `DELETE /api/v1/me/gelper-profile/google-photo` | Revoca la foto de Google |

- La API acepta de 1 a 20 oficios, y de 1 a 30 servicios por oficio.
- **Completo** significa: un nombre visible, un oficio activo o que acepta Gelpers, al menos un servicio por oficio, una descripción, un distrito activo y un celular verificado. Todo lo demás es opcional.
- Vincular Google rechaza el correo de otra cuenta viva (`GOOGLE_EMAIL_IN_USE`).
- Cada autorización o revocación de la foto escribe una fila de consentimiento con la versión y el idioma del texto.
- El perfil nunca pide un documento de identidad, una verificación de antecedentes ni una dirección.
- La consola tiene los módulos de funciones y de idiomas de la app.

## Aún no está

- La razón social a partir del RUC, que se muestra como «Próximamente».
- Un botón que mejora la descripción con IA.
- La sincronización con Google Calendar, que espera la verificación de Google.
- Microsoft Clarity en la app de Android.

## Páginas relacionadas

- [Visión general del marketplace](./overview.md)
- [Categorías](./categories.md)
- [Cuentas y perfil](../product/accounts.md)
