# Pendientes para Andres y Miguel

**Fecha:** 13 de noviembre de 2026
**Origen:** las tareas de Aleck de la Fase 8 (textos), la Fase 7 (textos legales) y la Fase 14 (SEO y GEO).
**Regla:** son cambios de código que no me corresponde hacer. La sección «Actualización del 30 de noviembre» dice qué ya se hizo. Son cambios de código que no me corresponde hacer. Cada fila dice archivo, línea, qué cambiar y si depende de una decisión mía.

## Actualización del 30 de noviembre de 2026

Comprobé cada fila contra `master` (commit `814bd2e`). Las tablas de abajo conservan el texto del 13 de noviembre.

### Hecho

| # | Qué | Evidencia |
| ---: | --- | --- |
| 6 | Año del pie calculado | `Footer.tsx` (PR 51) |
| 7 | `href="#"` quitado | PR 51 |
| 8 | Error de correo en español | `src/lib/resend.ts:22` (PR 51) |
| 10 | La IA usa el vocabulario del glosario y «en línea» | `src/lib/descripciones-ia/prompt.ts:92` |
| 11 | El mensaje de invitación ya no tiene «U.V.A,» | Sin coincidencias en `src/` |
| 12 | `Proximamente.tsx` eliminado | El archivo ya no existe |
| 14 | Tabla de consentimientos | `supabase/sql/140_consentimientos.sql` |
| 15 | Tres casillas separadas: términos, datos personales y mayoría de edad | `src/lib/legal/consentimiento.ts:6`, `RegistroForm.tsx` |
| 16 | Aceptación para quien entra con Google | Aviso bajo el botón y registro en `src/app/auth/callback/route.ts` |
| 17 | Aviso de cookies, apagado mientras no haya ID de analítica | `src/components/analitica/` (PR 54) |
| 22 | Nodo `Organization` con `sameAs` (YouTube, Instagram y TikTok). Falta Spotify, que depende de mí. | `src/lib/seo/organizacion.ts` (PR 47 y 50) |
| 23 | Imagen social y logo, provisionales | `public/og-uva.png`, `public/logo-uva.png` |
| 24 | `noindex` en login, clase y examen | PR 47 |
| 25 | Escuelas como páginas propias. «Sobre nosotros» sin comprobar. | PR 58 |
| 26 | GA4 y Clarity instalados y apagados | PR 54, `docs/seo/09-analitica.md` |
| 27 | Plan del dominio y de Cloudflare | `docs/ops/etapas-dominio-uvarq.md` y `migracion-dns-cloudflare.md`. No comprobé si se reescribió `cloudflare.md`. |

### Sigue abierto

| # | Qué | Estado |
| ---: | --- | --- |
| 1 | Enlaces del registro a `/legal/...` | Parcial: los nombres cambiaron, los enlaces siguen yendo a `/soporte?tema=...` |
| 2, 3, 4, 5 | Correcciones de texto de severidad alta (H03, H02 y H15, H11 y H14, H39) | Sin aplicar. Esperan mi aprobación. Detalle en `docs/textos/01-hallazgos.md`. |
| 9, 18, 19, 28 | Vocabulario del panel admin, métricas de Mux, plazos de retención y comentarios viejos de `src/lib/seo/` | Sin comprobar |
| 13 | Correos de pago | Sin cambio: no se envían mientras el cobro esté apagado |
| 20 | Registro de solicitudes de los titulares | Es mío |
| 21 | Redirecciones de la web actual | **No toca todavía.** `www.uvarq.com` sigue sirviendo la web actual: `/login`, `/catalogo` y `/api/health` responden 404. |
| 29, 30 | Pruebas de usabilidad | Las fechas (16 al 18 de noviembre) ya pasaron. Ver `docs/informe-avance-aleck.md`. |

## 1. Textos de la interfaz (Fase 8)

Detalle y propuesta de texto en [`textos/01-hallazgos.md`](textos/01-hallazgos.md). **Solo se aplican las filas con «sí» en la columna Aprobado.** Son cambios de cadenas de texto: no tocan lógica.

| # | Archivo y línea | Qué cambiar | Quién | Depende de mí |
| ---: | --- | --- | --- | --- |
| 1 | `src/components/auth/RegistroForm.tsx:193-232` | Enlazar «Términos y condiciones» y «Aviso de privacidad» a `/legal/terminos` y `/legal/privacidad` cuando los textos estén publicados. Hoy llevan al centro de soporte (H01). | Andres o Miguel | Sí: textos legales aprobados y publicados |
| 2 | `BottomTabBar.tsx:19`, `dashboard/Sidebar.tsx:61`, `EstadoAccesoCard.tsx:63`, `lib/soporte.tsx:66` | Cambiar la etiqueta «Suscripción» por «Mi acceso» (H03). La ruta puede seguir siendo `/dashboard/suscripcion`. | Andres o Miguel | Aprobar H03 |
| 3 | `actions/codigos-invitacion/canjear.ts:43`, `actions/comunidad/crear.ts:123,215` | Quitar «suscripción» de esos mensajes (H02, H15) | Andres o Miguel | Aprobar H02 y H15 |
| 4 | `ReportarComunidadDialog.tsx:83,100`; `EliminarCuentaCard.tsx:80` | Corregir el voseo (H14, H11) | Andres o Miguel | Aprobar H11 y H14 |
| 5 | `src/components/examen/ExamenCta.tsx:37` | Quitar el requisito de terminar las clases, que ya no existe (H39) | Andres o Miguel | Aprobar H39 |
| 6 | `src/components/home/Footer.tsx:182` | Que el año del «© 2026» lo calcule el código | Andres o Miguel | No |
| 7 | `Footer.tsx:134` | Quitar el `href="#"` de la columna oculta, o darle destino antes de reactivarla (H25) | Andres o Miguel | No |
| 8 | `src/lib/resend.ts:41,87,120,158,201` | Devolver un texto propio en vez de `error.message` del proveedor, que viene en inglés (H28) | Andres o Miguel | No |
| 9 | 30 archivos del panel admin | Alinear el vocabulario del panel con el de los estudiantes: lección a clase, categoría a escuela, profesor a instructor (ver `textos/02-glosario.md`) | Andres o Miguel | Aprobar el glosario |
| 10 | `src/lib/descripciones-ia/prompt.ts:16,66` | «escuela online» a «escuela en línea», y el nombre de la marca cuando esté decidido | Andres o Miguel | Sí: nombre oficial |
| 11 | `src/components/admin/codigos/CodigoFormDialog.tsx:40` | El mensaje que se copia para invitar usa «U.V.A» sin el punto final (H22) | Andres o Miguel | Sí: nombre oficial |
| 12 | `src/components/dashboard/Proximamente.tsx` | Es un componente que no se usa en ninguna pantalla. Quitarlo o dejarlo anotado. Su texto dice «Este módulo todavía no está disponible». | Andres o Miguel | No |
| 13 | `src/emails/vencimiento-proximo.tsx`, `recibo-pago.tsx` | No se envían hoy. Revisar su texto (planes, pagos, «Renovar») antes de activarlos con el modelo de invitación (H37). | Andres o Miguel | Sí, cuando se decida el cobro |

## 2. Textos legales (Fase 7)

Detalle en [`legal/00-texto-vs-codigo.md`](legal/00-texto-vs-codigo.md) y [`legal/01-checklist-implementacion.md`](legal/01-checklist-implementacion.md).

| # | Archivo | Qué hace falta | Quién | Depende de mí |
| ---: | --- | --- | --- | --- |
| 14 | `prisma/schema.prisma` y `supabase/sql/` | **Tabla de consentimientos:** usuario, tipo, versión del texto, fecha y hora, IP y origen. Hoy no existe. | Andres o Miguel | Sí: qué debe quedar registrado, con el abogado |
| 15 | `RegistroForm.tsx:186-207` | **Casillas separadas** y sin marcar: términos, autorización de tratamiento de datos y mayoría de edad. La de comunicaciones solo si se van a enviar. Que cada una se guarde en la tabla de consentimientos. | Andres o Miguel | Sí: el abogado define las casillas |
| 16 | `src/components/auth/GoogleAuthButton.tsx:35` y `/auth/callback` | **Aceptación para quien entra con Google:** un paso que muestre los textos y registre la aceptación de una cuenta nueva. | Andres o Miguel | Sí |
| 17 | `src/components/analitica/Analitica.tsx` | **Banner de cookies: hecho** para la analítica (Aceptar o Rechazar, sin cargar nada antes de aceptar), apagado mientras no haya ID de GA4 o Clarity. Falta que el abogado apruebe su texto y la política de cookies (`docs/seo/09-analitica.md`). | Andres o Miguel | Sí: el texto |
| 18 | `src/components/features/VideoPlayer.tsx` | Decidir si se apagan las métricas de Mux Data. Si se decide decirlo en el texto, no hay cambio de código. | Andres o Miguel | Sí |
| 19 | `private.anonimizar_usuario` y crones | Fijar plazos para lo que hoy se conserva indefinidamente: bitácora, reportes, notificaciones y copias de moderación (inventario de datos, hallazgos 4 y 5). | Andres o Miguel | Sí: plazos, con el abogado |
| 20 | Hoja interna o tabla | Registro de solicitudes de los titulares, con fecha y plazo de respuesta | Yo | Es mío |

## 3. SEO y GEO (Fase 14)

Detalle en [`seo/08-informe.md`](seo/08-informe.md), sección «Lo que recomiendo a Andres y Miguel». Resumen:

| # | Qué | Archivo |
| ---: | --- | --- |
| 21 | Redirecciones 301 de las 22 URLs de la web actual, **cuando** la plataforma pase a `uvarq.com` (no antes) | Cloudflare o servidor |
| 22 | Nodo `Organization` completo con `sameAs`, logo y contacto | `src/lib/seo/organizacion.ts`, ver `marca/03-sameas.md` |
| 23 | Imagen social de 1200×630 e imagen cuadrada de logo | `public/` |
| 24 | `noindex` en clase, examen y login, y sacar `/login` del sitemap | `src/app/(public)/` y `src/app/sitemap.ts` |
| 25 | Descripción propia por escuela y página «Sobre nosotros» | `src/app/(public)/catalogo/[categoriaSlug]/page.tsx` |
| 26 | Instalar GA4 con el ajuste de la política CSP | `src/lib/csp.ts` |
| 27 | Reescribir `docs/ops/cloudflare.md`, que asume la plataforma en un subdominio | `docs/ops/cloudflare.md` |
| 28 | Actualizar los comentarios desactualizados sobre el resultado enriquecido de cursos y sobre el logo | `src/lib/seo/curso-jsonld.ts`, `organizacion.ts`, `metadata.ts` |

## 4. Pruebas de usabilidad (Fase 13, 16 al 18 de noviembre)

| # | Qué | Quién |
| ---: | --- | --- |
| 29 | Observar al menos 2 de las 5 sesiones, en silencio | Andres o Miguel |
| 30 | Si es posible, aplicar antes del lunes 16 las correcciones de texto de severidad alta (H01, H02, H03, H11, H14, H15 y H39), para que los participantes no tropiecen con ellas | Andres o Miguel |
