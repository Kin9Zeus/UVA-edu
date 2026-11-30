# Checklist de implementación de los textos legales

**Fase 7. Textos legales**
**Fecha:** 13 de noviembre de 2026
**Código revisado:** rama `master`, commit `11693df`. Solo reporto qué existe y qué falta. La implementación es de Andres y Miguel.
**Actualizado el 30 de noviembre de 2026** contra el commit `814bd2e`. Los textos legales ahora viven en el código (`src/content/legal/<slug>.<version>.ts`) y siguen sin cargarse.

Convención: **Existe**, **Parcial** o **Falta**.

## Resumen

| Elemento | Estado |
| --- | --- |
| Rutas públicas de los cinco textos | Existe |
| Texto cargado y publicado | **Falta** |
| Casillas separadas y sin marcar en el registro | **Existe** (tres: términos, datos personales y mayoría de edad) |
| Tabla de consentimientos | **Existe** (`supabase/sql/140_consentimientos.sql`) |
| Aceptación para quien entra con Google | **Existe** (aviso bajo el botón y registro en `/auth/callback`) |
| Banner de cookies | **Existe** para la analítica (apagada) |
| Canal de solicitudes de los titulares | **Parcial** |

## Detalle

### 1. Rutas públicas

| Ruta | Estado | Evidencia |
| --- | --- | --- |
| `/legal/terminos` | Existe | `src/app/(public)/legal/[slug]/page.tsx`; `src/lib/legal/slugs.ts:23` |
| `/legal/datos-personales` | Existe | `slugs.ts:24` |
| `/legal/privacidad` | Existe | `slugs.ts:25` |
| `/legal/cookies` | Existe | `slugs.ts:26` |
| `/legal/comunidad` | Existe | `slugs.ts:27` |

Las rutas aparecen en el pie y en el sitemap apenas un texto tiene una versión vigente (`src/lib/legal/textos.ts`).

### 2. Texto cargado y publicado

**Falta.** `TEXTOS_LEGALES_FUENTE` está vacío (`src/content/legal/index.ts`). Los textos viven en el código (2026-11-24): cada versión es un archivo `src/content/legal/<slug>.<version>.ts` que se revisa en un pull request; una versión que ya rigió no se edita, se agrega otra. `textos.test.ts` falla si queda un dato entre corchetes.

### 3. Casillas del registro

| Casilla | Estado | Evidencia |
| --- | --- | --- |
| Aceptación de los términos | **Existe.** Casilla `terminos`, sin marcar. | `src/lib/legal/consentimiento.ts:6`, `RegistroForm.tsx` |
| Autorización de tratamiento de datos, separada de los términos | **Existe.** Casilla `datos-personales`. | Ídem |
| Mayoría de edad | **Existe.** Casilla `mayoria-de-edad`. | Ídem |
| Comunicaciones (opcional) | **Falta.** No se envían comunicaciones de mercadeo hoy, así que solo hace falta si se van a enviar. | |

Además, los enlaces de la casilla llevan al centro de soporte (`/soporte?tema=terminos` y `?tema=privacidad`) y no a las rutas legales. Ver H01 en `docs/textos/01-hallazgos.md`.

### 4. Tabla de consentimientos

**Existe** desde el 24 de noviembre de 2026. Guarda una fila por cosa aceptada (`terminos`, `datos-personales` y `mayoria-de-edad`), con la versión vigente del texto y la fecha. La pone el servidor, no el navegador, y se escribe en la misma transacción que crea la cuenta (`supabase/sql/140_consentimientos.sql`). El límite que documenta la propia migración: quien llame a `signUp` directo con la llave pública puede escribir en sus metadatos la versión que quiera.

### 5. Aceptación para quien entra con Google

**Existe.** El aviso va debajo del botón de Google y `/auth/callback` llama a `registrar_consentimientos_google(...)` para la cuenta nueva (`src/app/auth/callback/route.ts`). No lo probé entrando con una cuenta real.

### 6. Banner de cookies

**Existe para la analítica** (17-nov-2026, `src/components/analitica/Analitica.tsx`). Sale solo si GA4 o Clarity están encendidos: «Aceptar» o «Rechazar» con el mismo peso, nada se carga sin aceptar, y «Configurar cookies» en el pie permite cambiar la decisión. Hoy los dos están apagados. Falta que el abogado revise el texto del aviso y la política de cookies, y que diga si las cookies técnicas y de preferencia también necesitan aviso (`docs/legal/00-texto-vs-codigo.md`, sección 2).

### 7. Canal de solicitudes de los titulares

| Elemento | Estado | Evidencia |
| --- | --- | --- |
| Correo de contacto para datos personales | Existe | `src/lib/contacto.ts` (`soporte@uvarq.com`) |
| Descarga de los propios datos | Existe | `src/actions/perfil/exportar-datos.ts`, botón en `PerfilForm.tsx:419-423` |
| Eliminación de la cuenta por la propia persona | Existe | `src/actions/perfil/eliminar-cuenta.ts` |
| Supresión por un administrador (Habeas Data) | Existe | `private.anonimizar_usuario` (ver `docs/ops/inventario-de-datos.md`) |
| Registro de cada solicitud, con fecha y plazo | **Falta** | Ninguna tabla de solicitudes en `prisma/schema.prisma` |

El registro de solicitudes puede ser, al comienzo, una hoja de cálculo interna. No hace falta código para eso. Lo dejo como decisión mía.

## Qué pasar a Andres y Miguel

Quedó en `docs/pendientes-equipo.md`: tabla de consentimientos, aceptación para Google, separación de las casillas, enlaces a las rutas legales y banner de cookies (si el abogado lo pide).
