---
slug: /
sidebar_position: 1
title: Introducción
---

# Ingeniería de Gelpy

Gelpy se está construyendo para conectar a profesionales de servicios generales con personas que necesitan ayuda, con seguridad y confianza. Gelpy está en prelanzamiento y no tiene clientes. «En producción» significa desplegado en el entorno de producción, donde el equipo lo prueba antes del lanzamiento. El registro es solo por invitación, y el sitio web no se promociona.

Este sitio reúne la documentación pública de ingeniería de Gelpy. Cubre lo que funciona en producción, la arquitectura de alto nivel, el flujo de datos, la calidad, la postura de seguridad y el método de ingeniería. La Fase 1 construyó la base de la aplicación, y la Fase 2 agrega el marketplace.

## Empieza aquí

- [Qué funciona en producción](./product/overview.md): lo que funciona hoy en el entorno de producción, y lo que está previsto.
- [Visión general del marketplace](./marketplace/overview.md): el marketplace de la Fase 2, sus módulos, sus permisos y su interruptor. Está encendido en producción desde el 2026-12-08.
- [Conector de asistentes](./security/assistant-connector.md): acceso delegado de solo lectura para el asistente de una persona, por invitación, y su runbook.
- [Visión general de la arquitectura](./architecture/overview.md): componentes, plataforma, entornos y flujo de release.
- [Flujo de datos](./architecture/data-flow.md): cómo se mueven las peticiones y los datos en el sistema.
- [Base de la app](./architecture/app-shell.md): navegación, onboarding, idiomas y temas de la app.
- [Visión general de seguridad](./security/overview.md): postura de seguridad y reglas de manejo de datos.
- [Identidad e inicio de sesión](./security/identity.md): registro, inicio de sesión, la consola de admins y los datos de identidad.
- [Visión general de la calidad](./quality/overview.md): cómo se prueba y se revisa cada cambio antes de producción.
- [Framework agéntico](./framework/overview.md): el método de trabajo que construye Gelpy, con un dueño humano y un equipo de agentes de IA.
- [Reglas de documentación](./contributing/documentation-rules.md): cómo crecen estos docs y qué se puede publicar.

## Cómo funciona este sitio

- La carpeta `docs/` del repositorio [Gelpy/gelpy](https://github.com/Gelpy/gelpy) es la fuente.
- El inglés es el idioma por defecto. Las páginas en español viven en `i18n/es`.
- Cada merge a `main` construye y publica el sitio, y refleja estas páginas en la wiki del repositorio. El build falla ante cualquier enlace roto.

## ¿Quién está a cargo?

**Edgardo Gutierrez**, Cofundador, CTO y Forward Deployed Engineer (FDE). Lidera la ingeniería de Gelpy.

Sitio web: [edgardo-gutierrez.com](https://edgardo-gutierrez.com)

Gelpy es un producto de Analytic's & Code Associates S.A.C.
