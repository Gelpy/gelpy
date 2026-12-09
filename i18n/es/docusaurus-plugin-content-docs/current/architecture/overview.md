---
sidebar_position: 1
title: Visión general de la arquitectura
description: Vista de alto nivel del sistema Gelpy, sus componentes y cómo se construye y despliega.
---

# Visión general de la arquitectura

Gelpy se está construyendo para conectar a profesionales de servicios generales con personas que necesitan ayuda, con seguridad y confianza. La Fase 1 construye la base de la aplicación: cuentas, inicio de sesión, navegación y notificaciones. La Fase 2, el piloto controlado del marketplace, empezó el 2026-11-08; su marketplace está en producción y encendido desde el 2026-12-08, solo para cuentas invitadas.

:::note Estado

Gelpy está en prelanzamiento y no tiene clientes. «En producción» significa desplegado en el entorno de producción, donde el equipo lo prueba antes del lanzamiento. Estas partes están en producción:

- la base de la app en la web, desde el 2026-11-03;
- las cuentas y el inicio de sesión, desde el 2026-11-07;
- el primer build de producción para Android, las notificaciones push, la consola de administración y las páginas legales del sitio web, desde el 2026-11-08;
- el Libro de Reclamaciones, el registro por invitación y los módulos nuevos de la consola de administración, desde el 2026-11-15;
- el marketplace y sus módulos de la consola, desde la versión 0.6.0 (2026-11-28), encendido desde el 2026-12-08;
- la eliminación de la cuenta de punta a punta, y la app de Android en la pista de prueba interna de Google Play, desde la versión 0.7.0 (2026-12-07 y 2026-12-08);
- el interruptor del marketplace en la consola, desde la versión 0.8.0 (2026-12-08);
- el conector de asistentes, cerrado para toda cuenta, desde la versión 0.9.0 (2026-12-09).

Una capacidad se documenta como disponible solo cuando llega a producción; lo demás figura como previsto. Ver [Qué está en producción](../product/overview.md).

:::

## Contexto del sistema

Dos tipos de personas usarán Gelpy a través de tres superficies. Cada superficie habla con una sola API, y solo la API lee y escribe en la base de datos.

```mermaid
flowchart LR
  user([Gelpie o Gelper])
  admin([Operador de Gelpy])
  assistant([El asistente de la persona])

  subgraph clients[Superficies cliente]
    app[App Gelpy<br/>Android y web]
    web[Sitio web<br/>páginas estáticas]
    console[Consola de administración]
  end

  subgraph platform[Cloudflare]
    edge[Worker<br/>punto de entrada]
    api[API<br/>contenedor]
    assets[Assets estáticos]
    mcp[Conector de asistentes<br/>Workers]
    photos[(Almacenamiento privado de fotos)]
  end

  db[(PostgreSQL gestionado)]
  idp[Inicio de sesión con Google]
  msg[Proveedores de correo y SMS]
  push[Servicio de notificaciones push]

  user --> app
  user --> web
  admin --> console
  app --> edge
  console --> edge
  web --> assets
  app -.-> assets
  console -.-> assets
  edge --> api
  assistant --> mcp
  mcp --> edge
  api --> photos
  api --> db
  app --> idp
  console --> idp
  edge --> msg
  edge --> push
```

## Componentes

| Componente | Función | Tecnología |
|------------|---------|------------|
| App | El producto para Gelpies y Gelpers, en Android y en el navegador | Expo, React Native, TypeScript, Expo Router, TanStack Query |
| Sitio web | Páginas públicas en español e inglés | Nuxt (prerenderizado), Vue, TypeScript, Tailwind CSS |
| Consola de administración | Administración para el equipo de Gelpy | Next.js (exportación estática), React, TypeScript, Tailwind CSS |
| API | Lógica de negocio, autenticación y acceso a datos | Node.js, Express, TypeScript, Zod, cliente de Prisma |
| Base de datos | Fuente de verdad de los datos | PostgreSQL 17 gestionado, con migraciones SQL y un migrador pequeño en Node |
| Sistema de diseño | Tokens y assets de marca | Un paquete versionado de tokens de diseño y assets SVG |
| Conector de asistentes | Acceso delegado de solo lectura para el asistente de una persona: un Worker de autorización y un Worker del conector. Ver [Conector de asistentes](../security/assistant-connector.md) | Cloudflare Workers, TypeScript, OAuth 2.1, Model Context Protocol |
| Docs de ingeniería | Este sitio | Docusaurus en Cloudflare Workers |

## Plataforma de ejecución

- **El Worker** recibe cada petición. Inicia el contenedor de la API cuando hace falta, reenvía la petición y lleva los correos, SMS y notificaciones push de la API a sus proveedores.
- **La API** corre como contenedor en Cloudflare Containers. Valida cada entrada con un esquema, revisa el token y la sesión en las rutas protegidas y revisa el permiso de administrador en las rutas de la consola. Es el único componente que llega a la base de datos.
- **La base de datos** es PostgreSQL gestionado. La API se conecta a ella a través del pooler de conexiones del proveedor (ADR-0016). Tiene dos roles: uno es dueño del esquema y solo lo usan las migraciones, y el rol de ejecución lee y escribe datos pero no puede cambiar el esquema.
- **Las fotos** de los perfiles de Gelper, de las solicitudes y de las calificaciones viven en un almacenamiento de objetos privado en Cloudflare, al que solo llega el Worker de la API, sin acceso público. La app las sube a través de la API.
- **Los Workers del conector de asistentes** nunca llegan a la base de datos. Llaman a la API por un vínculo privado entre Workers, y la API verifica cada petición delegada (ADR-0023).
- La app, el sitio web y la consola de administración se sirven como assets estáticos desde Cloudflare.
- No hay servidores administrados por el equipo.

## Una petición de punta a punta

Una persona con sesión iniciada abre una pantalla de la app que necesita datos.

```mermaid
sequenceDiagram
  participant A as App
  participant W as Worker
  participant C as Contenedor de la API
  participant D as PostgreSQL
  A->>W: Petición HTTPS con el token de acceso
  W->>C: Reenvía la petición
  C->>C: Valida la entrada y el token
  C->>C: Revisa la sesión y el permiso
  C->>D: Consulta por el pooler, filtrada por la cuenta
  D-->>C: Filas
  C-->>W: Respuesta JSON
  W-->>A: Respuesta, nunca en caché
```

## Entornos

Hay dos entornos: **test** y **producción**.

| | Test | Producción |
|---|---|---|
| Rama | `staging` | `main` |
| Android | El build interno de preview | El build de Google Play, en la pista de prueba interna |

Cada entorno tiene sus propios Workers, base de datos, secretos, clientes OAuth y configuración de passkeys. Test nunca guarda datos personales de producción, y una credencial de test nunca es válida en producción.

## Flujo de build y release

```mermaid
flowchart LR
  branch[Rama] --> gate[npm run ci:local<br/>y su evidencia]
  gate --> pr[Pull request]
  pr --> build[Workers Builds<br/>build, escaneo de secretos, vista previa]
  build --> staging[Merge a staging]
  staging --> test[Deploy a test]
  test --> release[Pull request de release<br/>de staging a main]
  release --> prod[Deploy a producción<br/>GitHub Release y tag]
```

- El trabajo empieza en una rama y se fusiona en `staging` cuando pasan el gate local y las revisiones del pull request. `staging` se despliega en test.
- Un pull request de release promueve `staging` a `main`, que se despliega en producción. Requiere la aprobación explícita del dueño.
- Mientras los builds corren en Cloudflare Workers Builds, producción vuelve a construir el mismo árbol de código que se probó en `staging`.
- **Modo MVP (ADR-0018):** las pruebas corren solo en el gate local de cada repositorio, y su evidencia va en el pull request. Cloudflare Workers Builds construye, escanea secretos, publica la vista previa y despliega. Los workflows de GitHub quedan como respaldo manual. Desde el 2026-12-06 el build nativo de Android vuelve a correr en GitHub Actions, mientras la web de la app y su actualización por aire siguen en Workers Builds.
- SonarCloud está en pausa en todos los repositorios desde el 2026-11-19.
- Los releases siguen Semantic Versioning. Cada deploy de producción crea un GitHub Release y un tag, con notas tomadas del changelog (ADR-0004).

Los gates de cada componente están en la [Visión general de la calidad](../quality/overview.md).

## Dueño de los datos

| Datos | Dueño | Regla |
|-------|-------|-------|
| El esquema | El repositorio de la base de datos | Las migraciones SQL son la única fuente. La API genera su cliente a partir de ellas y nunca cambia el esquema. Las migraciones corren antes del deploy de la API y siguen expand and contract, para que la versión anterior y la nueva de la API funcionen durante un release (ADR-0009) |
| Cuentas, sesiones, perfiles | La API, en PostgreSQL | Cada cuenta tiene un UUID, y las consultas sensibles filtran por él. Las contraseñas se guardan solo como hashes con sal; las llaves privadas de las passkeys nunca se guardan |
| Tokens de diseño | El sistema de diseño | Ningún color, familia tipográfica ni logo se escribe fijo fuera de él (ADR-0010) |
| Contenido del sitio web | El repositorio del sitio web | Archivos en el repositorio, en español e inglés |
| Analítica | El sitio web, detrás del consentimiento; la app, prevista | El sitio web carga Google Analytics y Microsoft Clarity solo después de que la persona lo permite, y nunca en las páginas del Libro de Reclamaciones. En la app, los terceros recibirían un ID de analítica seudónimo, nunca el ID de la cuenta (ADR-0020) |

## Decisiones

| ADR | Qué decide |
|-----|------------|
| 0002 | Un repositorio por cada desplegable, más uno de gobierno |
| 0005 | Dos entornos: `staging` es test y `main` es producción |
| 0006 | Cloudflare como plataforma |
| 0009 | Las migraciones SQL son la fuente del esquema |
| 0016 | La API se conecta a través del pooler del proveedor |
| 0017 | Validar una vez, desplegar al fusionar, sin secretos de deploy en los pull requests |
| 0018 | CI/CD en Cloudflare Workers Builds, y el modo MVP |
| 0019 | Fase 2: un piloto controlado del marketplace |
| 0020 | Medición desde el diseño, detrás del consentimiento |
| 0022 | Headquarters: una oficina de producción para los eventos del equipo de agentes |
| 0023 | Acceso delegado de solo lectura para asistentes de IA |

## Páginas relacionadas

- [Flujo de datos](./data-flow.md)
- [Base de la app](./app-shell.md)
- [Notificaciones push](./push.md)
- [Sitio web comercial](./website.md)
- [Visión general de la calidad](../quality/overview.md)
- [Visión general de seguridad](../security/overview.md)
