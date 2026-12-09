---
sidebar_position: 5
title: Runbook del conector
description: Cómo el equipo revoca el acceso de un asistente, rota las claves de delegación y atiende un incidente de tokens en el conector de asistentes.
---

# Runbook del conector

Este runbook es para el equipo que opera el [conector de asistentes](./assistant-connector.md). Cubre tres tareas: revocar el acceso, rotar las claves de delegación y atender un incidente de tokens. Nombra los secretos, nunca sus valores.

:::note Estado

El conector está desplegado en producción desde la versión 0.9.0 (2026-12-09) y cerrado: la lista de cuentas admitidas está vacía. El procedimiento de incidentes se aplica al conector desde su primera conexión real.

:::

## Reglas para cada tarea

- Decide el dueño. Una sesión o un agente actúa solo sobre la decisión del dueño, y un secreto de un Worker se escribe solo después de que el dueño lo nombra, y quién lo carga, por formulario.
- Los valores de los secretos los ingresa el dueño. Los agentes nunca los leen, los imprimen ni los guardan.
- Cada acción en la consola se audita con quién y cuándo. Nada en un log o un ticket guarda un token, una clave ni un correo.

## Revocar el acceso

Usa el paso más acotado que resuelva el problema.

| Alcance | Paso | Dónde |
|---------|------|-------|
| Una conexión | Revocar la conexión | Consola, con `assistants:revoke` |
| Una cuenta, todas sus conexiones | Sacar la cuenta de «Asistentes › Cuentas admitidas», o desactivar la cuenta | Consola, con `assistants:admit` o el permiso de cuentas de la app |
| La propia persona | Perfil › Seguridad y acceso › «Asistentes conectados» › «Desconectar» | La app |

Para verificar el resultado:

1. La conexión se muestra como revocada en la consola.
2. La siguiente llamada a una herramienta de ese asistente se rechaza, y una renovación de su concesión también.
3. La fila de auditoría nombra quién la revocó y cuándo.

## Rotar las claves de delegación

El Worker del conector firma cada token de delegación con `DELEGATION_PRIVATE_KEY`, bajo el id de clave `DELEGATION_KEY_ID`. La API acepta cualquier clave de su conjunto `DELEGATION_PUBLIC_KEYS`. Como la API guarda un conjunto de claves por id, una rotación no corta el servicio.

```mermaid
flowchart TD
  A[Generar un par de claves Ed25519 nuevo, nunca impreso] --> B[Agregar la clave pública nueva, con un kid nuevo, a DELEGATION_PUBLIC_KEYS]
  B --> C[Pasar el Worker del conector a la clave privada nueva y a DELEGATION_KEY_ID]
  C --> D[Verificar que las lecturas delegadas pasan con el kid nuevo]
  D --> E[Quitar el kid anterior de DELEGATION_PUBLIC_KEYS]
```

1. Generar un par de claves nuevo en memoria. La clave privada nunca se imprime ni se guarda fuera del almacén de secretos.
2. Agregar la clave pública nueva a `DELEGATION_PUBLIC_KEYS` bajo un id de clave nuevo. Ahora se aceptan ambas claves.
3. Cargar la clave privada nueva en `DELEGATION_PRIVATE_KEY`, y poner `DELEGATION_KEY_ID` en el id nuevo.
4. Verificar que las lecturas delegadas pasan, firmadas con el id nuevo.
5. Quitar el id de clave anterior de `DELEGATION_PUBLIC_KEYS`. Desde entonces se rechazan los tokens firmados con la clave anterior.

Producción y test tienen pares de claves separados. Rótalos por separado, y nunca copies una clave entre ellos. Ante una sospecha de exposición, rota de inmediato y sigue los pasos de incidente de abajo.

## Atender un incidente de tokens

### Qué cuenta como incidente

- Un token o una clave de delegación robados o expuestos.
- Una lectura que la cuenta no podría hacer en la app.
- Una lectura después de que se revocó una conexión.
- Una conexión de una cuenta que no estaba admitida.
- Una nota cuyo texto hizo que un asistente sacara datos de otra persona.

### Los pasos

```mermaid
flowchart TD
  D[Detectar] --> R[Avisar al dueño y al Technical Product Manager]
  R --> C[Contener: primero el paso más acotado]
  C --> N[Notificar, cuando la ley lo pide]
  N --> V[Recuperar]
  V --> L[Aprender: registrar, corregir, actualizar]
```

1. **Detectar.** Un incidente puede venir de una persona, del proveedor de un asistente, de actividad inusual en los logs (muchas lecturas en una conexión, pausas repetidas, permisos rechazados) o de una revisión del código. Quien lo detecta avisa de inmediato al dueño y al Technical Product Manager, y se anota en el registro de seguridad.
2. **Contener, primero lo más acotado.**
   1. Revocar la conexión involucrada.
   2. Sacar la cuenta de la lista de cuentas admitidas, o desactivarla.
   3. Si puede haber más de una cuenta afectada, cortar toda llamada delegada: terminar todas las concesiones de los asistentes, para que cada asistente tenga que conectarse de nuevo, y poner `ASSISTANT_CONNECTOR_MODE` en `off`.
   4. Si una clave de delegación puede estar expuesta, rotar las claves como arriba, y quitar el id de clave anterior de inmediato en lugar de después de una verificación.
   5. Pausar los despliegues del conector hasta conocer la causa.
3. **Notificar.** El dueño decide y envía cada aviso. Cuando se cumplen los criterios legales, el dueño notifica a la autoridad de protección de datos dentro de 48 horas. A las personas afectadas se les avisa en lenguaje claro, por ejemplo: «Desconectamos tu asistente por seguridad. Puedes conectarlo de nuevo desde "Asistentes conectados" cuando quieras.» Los agentes nunca contactan a la autoridad ni a las personas afectadas.
4. **Recuperar.** El conector vuelve a encenderse solo con un par de claves nuevo, la causa corregida, los despliegues reanudados y la aprobación del dueño por formulario.
5. **Aprender.** Registrar el incidente, corregir la causa en la siguiente versión y actualizar los documentos de seguridad y este runbook.

## Páginas relacionadas

- [Conector de asistentes](./assistant-connector.md)
- [Visión general de seguridad](./overview.md)
- [Consola de administración](../product/console.md)
