---
sidebar_position: 2
title: Gelper profile
description: The wizard that builds a Gelper's public profile, what makes a profile complete, and the optional parts.
---

# Gelper profile

A short wizard builds the Gelper's public profile. A profile is «complete» only with what clients need, and a complete profile in an open trade appears in the directory.

:::note Status

In production. The marketplace code shipped with release 0.6.0 (2026-11-28), and the marketplace has been reachable since 2026-12-08, when the team set the marketplace mode to `on`. Gelpy is in pre-launch: sign-up is by invitation only.

:::

## For users

- **Three required steps**, shown as «Paso n de 3»:
  1. «Oficio»: one or more trades, each with at least one service.
  2. «Así te verán»: the description. The server derives the display name.
  3. «Distritos»: where the Gelper works.
- A success screen follows, with a preview and an optional chip question: how did you meet Gelpy.
- With no verified phone, a «Confirma tu celular» step comes first and cannot be skipped. With no name, the Gelper sets it in Perfil > Cuenta.
- A Gelper can have several trades. A trade that is not open yet shows «Abre pronto»: the profile is saved but stays out of the directory.
- The public name is the first name plus the initial of the surname, such as «Ana P.», never the full name.

### «Mejora tu perfil»

The optional parts:

- **«Tarifa»**: «desde S/ X por hora», the minimum hours, and an «Emito recibos por honorarios» tag. The tag is the Gelper's own statement; Gelpy does not verify it.
- **«Detalles»**: features per trade, such as own transport or own tools, and the app languages (Spanish and English).
- **Availability**: weekly hours, up to 2 ranges a day, in 30-minute steps, Lima time. «Atiendo emergencias» appears only for trades that allow emergencies. The tags «Atiende temprano» (a start before 8:00 a.m.) and «Atiende de noche» (after 8:00 p.m.) are derived. With no hours, the Gelper stays listed but «Solicitar Gelp» is off.
- **Photos**: see [Directory and photos](./directory-photos.md).

The Google photo shows only after an express authorization that the Gelper can revoke, unchecked by default. An email-and-password account can link Google from Perfil («Vincula tu Google»).

### Modes

A person with both account types switches «Modo Gelpie / Modo Gelper» in Perfil.

| Mode | Tabs |
|------|------|
| Gelpie | Inicio, Explorar, Mis Gelps, Perfil |
| Gelper | Inicio, Mis Gelps, Estadísticas, Perfil |

Perfil is a list of rows, each opening a screen.

## For developers

### Data

- Tables: `gelper_profiles`, `gelper_categories`, `gelper_services`, `gelper_districts`, `features`, `category_features`, `app_languages`, the weekly hours, and `geo_areas`.
- `geo_areas` is recursive, from country to district. Only 5 districts are active: Miraflores, San Isidro, San Borja, Magdalena del Mar, and San Miguel. The other 45 districts of Lima Metropolitana are seeded inactive, and a database trigger allows only active districts on a profile.

### Routes

| Route | What it does |
|-------|--------------|
| `GET` and `PUT /api/v1/me/gelper-profile` | Reads the profile, saves it step by step, and lists the missing steps |
| `PUT /api/v1/me/gelper-profile/availability` | Saves the weekly hours |
| `GET /api/v1/catalog/categories`, `GET /api/v1/catalog/districts` | The catalog and the districts |
| `PATCH /api/v1/me`, `PUT /api/v1/me/name` | The account and the name |
| `POST /api/v1/me/identities/google` | Links Google |
| `DELETE /api/v1/me/gelper-profile/google-photo` | Revokes the Google photo |

- The API takes 1 to 20 trades, and 1 to 30 services per trade.
- **Complete** means: a display name, an active trade or one that accepts Gelpers, at least one service per trade, a description, an active district, and a verified phone. Everything else is optional.
- Linking Google refuses the email of another live account (`GOOGLE_EMAIL_IN_USE`).
- Each grant or revoke of the photo writes a consent row with the version and the language of the text.
- The profile never asks for an identity document, a background check, or an address.
- The console has the features and app-languages modules.

## Not there yet

- The business name from the RUC, shown as «Próximamente».
- A button that improves the description with AI.
- Google Calendar sync, which waits for Google's verification.
- Microsoft Clarity in the Android app.

## Related pages

- [Marketplace overview](./overview.md)
- [Categories](./categories.md)
- [Accounts and profile](../product/accounts.md)
