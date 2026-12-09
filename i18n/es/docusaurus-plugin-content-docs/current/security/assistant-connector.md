---
sidebar_position: 4
title: Conector de asistentes
description: El acceso delegado de solo lectura que permite que el asistente de IA de una persona lea lo que la app de Gelpy ya le muestra, por invitación, y cómo se controla, se verifica y se revoca.
---

# Conector de asistentes

El conector de asistentes permite que una persona conecte un asistente de IA de su elección a su cuenta de Gelpy, para que el asistente pueda leer lo que la app de Gelpy ya le muestra a esa persona. El asistente solo lee: nunca solicita, acepta, cancela, califica ni escribe nada. La decisión es el ADR-0023.

:::note Estado

En producción desde la versión 0.9.0 (2026-12-09), y cerrado; «Cuentas admitidas» llegó a la consola de producción con la consola 0.9.1. Solo pueden conectarse las cuentas de la lista de cuentas admitidas, y esa lista está vacía, así que ninguna cuenta puede conectar un asistente todavía. Abrirlo a cuentas invitadas está previsto, y necesita la aprobación del dueño. Esta página no lo anuncia.

:::

## Palabras que se usan aquí

| Palabra | Significado |
|---------|-------------|
| Asistente | Un asistente de IA que la persona elige y conecta a Gelpy. Gelpy no nombra, respalda ni se asocia con ningún asistente |
| Conexión | Un asistente vinculado a una cuenta de Gelpy, con los permisos que la persona dio |
| Cuenta admitida | Una cuenta que el equipo agregó a la lista de cuentas que pueden conectar un asistente |

## Las partes

```mermaid
flowchart LR
  AS[El asistente de la persona] -->|Autorización| AU[Worker de autorización]
  AU -->|Pantalla de consentimiento| APP[App de Gelpy en la web]
  AS -->|Herramientas de solo lectura| MCP[Worker del conector]
  MCP -->|Petición delegada, firmada en cada llamada| API[API de Gelpy]
  API --> DB[(Base de datos)]
```

| Parte | Qué hace |
|-------|----------|
| Worker de autorización | Corre OAuth 2.1: el código de autorización con PKCE y el registro de los clientes asistentes. Sus concesiones se guardan solo como hashes |
| App de Gelpy en la web | Muestra la pantalla de consentimiento a la persona con sesión |
| Worker del conector | Sirve el Model Context Protocol (MCP) por HTTPS con herramientas de solo lectura. Nunca toca la base de datos: llama a la API por un vínculo privado entre Workers, que nunca cruza internet |
| API de Gelpy | Verifica cada petición delegada, lee los datos y devuelve solo los campos permitidos |

Los dos Workers viven en su propio repositorio, `gelpy-mcp`, y salen con el tren de versiones de la plataforma. Su primera versión en producción es la 0.1.0.

## Conectar un asistente

```mermaid
sequenceDiagram
  participant P as Persona
  participant AS as Asistente
  participant AU as Worker de autorización
  participant APP as App de Gelpy
  participant API as API de Gelpy
  P->>AS: Agrega Gelpy al asistente
  AS->>AU: Inicia la autorización (PKCE)
  AU->>APP: Lleva a la persona a la pantalla de consentimiento
  APP->>API: ¿Esta cuenta está admitida?
  API-->>APP: Sí o no
  P->>APP: Marca cada permiso y pulsa Permitir
  APP->>AU: Consentimiento con los permisos elegidos
  AU-->>AS: Código de autorización, solo a la dirección registrada exacta
  AS->>AU: Cambia el código por tokens
```

- **Consentimiento por permiso.** La pantalla muestra el nombre y el dominio del asistente, y una casilla por permiso, ninguna marcada. «Permitir» sigue apagado hasta que se marca una, y «Cancelar» tiene el mismo peso. Solo se ofrecen los permisos de los roles de la propia cuenta.
- **Asistentes no verificados.** Un asistente que se registró solo nunca se muestra como reconocido, y la pantalla advierte «Gelpy no verificó este asistente».
- **Dirección de retorno exacta.** Un código va solo a una dirección de retorno que coincide exactamente con una que el asistente registró. Cualquier otra se rechaza, y no se le envía nada.
- **Un aviso por cada conexión nueva**, en la app y por correo.
- **Una cookie.** El host de autorización fija una cookie necesaria por 10 minutos mientras la persona se conecta. La política de cookies la lista.

## Qué puede leer un asistente

| Permiso | Qué lee el asistente |
|---------|----------------------|
| «Leer como Gelpie» (`gelpie:read`) | El directorio de Gelpers y sus perfiles públicos, sus horarios libres y sus calificaciones publicadas, y los Gelps, favoritos y avisos de la propia persona |
| «Leer como Gelper» (`gelper:read`) | Los Gelps que recibió el Gelper, la agenda de los próximos 14 días, la disponibilidad y el plan |
| Cualquiera de los dos | El catálogo de categorías, el propio perfil de la persona y los avisos |

### Las herramientas

El Worker del conector sirve 15 herramientas, todas marcadas de solo lectura. Un asistente ve solo las herramientas de los permisos que la persona dio: 10 con «Leer como Gelpie», 8 con «Leer como Gelper» y las 15 con ambos.

| Permiso | Herramientas |
|---------|--------------|
| «Leer como Gelpie» | `search_gelpers`, `get_gelper_profile`, `get_gelper_open_slots`, `list_gelper_reviews`, `list_my_gelps`, `get_my_gelp`, `list_my_favorites` |
| «Leer como Gelper» | `list_received_gelps`, `get_received_gelp`, `get_my_agenda`, `get_my_availability`, `get_my_plan` |
| Cualquiera de los dos | `list_service_categories`, `get_my_profile`, `list_my_notices` |

Cada herramienta llama a una ruta de lectura declarada de la API, atada a un permiso.

### Lo que nunca sale

- **Solo lo que la app ya le muestra a ese rol.** Una cuenta solo Gelper no recibe el directorio, y ningún permiso existe sin su rol.
- **Nunca:** ninguna acción; los datos de contacto de ninguna de las partes; direcciones; fotos; el teléfono y el correo de la propia persona; contraseñas, passkeys, códigos ni pagos.
- **Las notas salen como se escribieron.** La nota de un Gelp le llega al asistente tal como la persona la escribió, así que todo lo que se escriba en una nota se puede leer.
- **El texto escrito por personas se marca como dato**, en campos separados, para que un asistente lo distinga de la respuesta propia de Gelpy.

## Cómo verifica la API cada petición

El Worker del conector firma un token de delegación de vida corta para cada llamada a la API. La API acepta una petición delegada solo cuando se cumple todo esto:

1. La firma es válida para una clave conocida (`kid`), con el emisor y la audiencia esperados.
2. La conexión está viva, y la cuenta está activa y admitida en el momento de la lectura.
3. Los roles de la cuenta, leídos de la base de datos y nunca del token, permiten el permiso.
4. La ruta es una de las rutas de lectura declaradas, cada una atada a un permiso. Toda otra ruta responde 403: se niega por defecto.
5. La respuesta se recorta a una lista fija de campos antes de salir de la API.

Cada conexión tiene además límites de uso por hora y por día. Pasado un límite, la conexión se pausa y se reanuda sola.

## Quién puede conectarse

La API lee `ASSISTANT_CONNECTOR_MODE`, con tres valores. Un valor ausente o desconocido significa `off`.

| Valor | Quién puede conectarse |
|-------|------------------------|
| `off` | Nadie. Se rechaza una conexión nueva, y no se puede admitir ninguna cuenta. Desconectar, la revocación, el vencimiento y la eliminación de la cuenta siguen funcionando |
| `admitted` | Solo las cuentas de la lista de cuentas admitidas. Producción corre este valor |
| `open` | Todas las cuentas. Producción no lo corre |

- La lista de cuentas admitidas es una tabla de la base de datos de producción, leída en cada petición sin caché. Una cuenta que sale de la lista se rechaza en su siguiente lectura.
- El equipo la gestiona en la consola, en «Asistentes › Cuentas admitidas», con el permiso `assistants:admit`. Ningún rol tiene ese permiso por defecto. Cada admisión y cada retiro se auditan con quién y cuándo, y no necesitan despliegue.
- **Por invitación.** Cuando el conector abra, el equipo admitirá las cuentas invitadas una por una.

## Revocación y vencimiento

| Quién | Cómo | Efecto |
|-------|------|--------|
| La persona | Perfil › Seguridad y acceso › «Asistentes conectados» › «Desconectar», tras una confirmación | El asistente pierde el acceso al instante |
| El equipo | Revoca una conexión en la consola, con `assistants:revoke` | Lo mismo |
| El equipo | Saca la cuenta de la lista de cuentas admitidas, o desactiva la cuenta | Cada conexión de la cuenta se rechaza en su siguiente lectura |
| La eliminación de la cuenta | Revoca cada conexión de la cuenta | Lo mismo |
| El tiempo | Una conexión sin uso por 90 días vence | El asistente tiene que conectarse de nuevo |

Cuando se revoca una conexión, la verificación propia de la API falla en la siguiente llamada, y la API además termina la concesión del asistente en el Worker de autorización, así que el asistente no puede renovarla. Lo que el asistente leyó antes queda con el proveedor del asistente, que la persona eligió.

El token de acceso de un asistente dura 1 hora, y su token de renovación termina después de 90 días sin uso.

## Qué guarda Gelpy

La política de privacidad del 2026-12-08 lo explica completo. En corto: el registro de cada conexión y del consentimiento, y un registro de cada lectura sin su contenido, por 2 años; y el registro de cada admisión, por hasta 2 años, que se borra con la cuenta.

## Claves y secretos

Los valores de los secretos nunca aparecen en el código, los documentos, los logs ni los tickets. Estos son los nombres:

| Nombre | Dónde | Qué es |
|--------|-------|--------|
| `DELEGATION_PRIVATE_KEY` | Worker del conector, secreto | La clave privada que firma los tokens de delegación (Ed25519) |
| `DELEGATION_KEY_ID` | Worker del conector, configuración | El `kid` de la clave en uso |
| `DELEGATION_PUBLIC_KEYS` | Worker de la API, secreto | El conjunto de claves públicas que acepta la API, por `kid` |
| `DELEGATION_ISSUER` | Ambos, configuración | El emisor esperado de los tokens de delegación |
| `ASSISTANT_CONNECTOR_MODE` | Worker de la API, configuración | `off`, `admitted` u `open` |

Producción tiene su propio par de claves, nunca compartido con test. La rotación y los pasos ante un incidente están en el [runbook del conector](./assistant-connector-runbook.md).

## Aún no está

- La apertura a cuentas invitadas, después de que se cumplan sus condiciones legales y el dueño la apruebe.
- La página del sitio web sobre los asistentes, que sigue apagada hasta la apertura.

## Páginas relacionadas

- [Runbook del conector](./assistant-connector-runbook.md)
- [Visión general de seguridad](./overview.md)
- [Identidad e inicio de sesión](./identity.md)
- [Consola de administración](../product/console.md)
