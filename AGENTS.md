# AGENTS.md — Lee Conmigo

<!--
Instrucciones para el agente de IA. Reemplazá lo que está entre corchetes.
Podés generarlo a partir del brief con el prompt de prompts/generar-agents.md.
Mantenelo corto: instrucciones, no explicaciones. Nunca pongas claves ni datos personales.
-->

## Qué es este proyecto
Plataforma web que conecta clubes de lectura con lectores de Buenos Aires. Tiene perfiles de club, un calendario público de eventos con filtros y una agenda personal. Hay tres roles: lector, club y moderadora general.

Quien te pide cambios no programa: explicá cada paso en lenguaje simple y en español.

## Antes de empezar cada sesión
1. Leé `PRD.md` (qué hace la herramienta y para quién).
2. Leé `ROADMAP.md` (qué se está haciendo ahora).
3. Leé las últimas entradas de `changelog.md`.

Si `PRD.md` está vacío o incompleto, no construyas nada: ayudame a completarlo primero.
Si algo de lo que te pido contradice estos documentos, avisame antes de hacerlo.

## Stack
- Interfaz: diseño en Figma "Bookclub-Arg" y código en este repositorio (React con Vite), escrito por vos a partir del diseño
- Automatización: ninguna en el MVP
- IA: ninguna en el MVP
- Datos: Supabase, creado en la cuenta de la autora (cuentas, roles y permisos)
- Publicación: Netlify, publicando desde el repositorio de GitHub, con subdominio gratuito

Costo objetivo $0: si algo requiere pagar, avisame antes de usarlo.
No agregues herramientas, librerías ni servicios nuevos sin preguntarme.

## Estructura del proyecto
- `PRD.md` — qué problema resolvemos, para quién y qué tiene que hacer la herramienta
- `docs/` — interfaz, fuentes de datos y prompts
- `prompts/` — prompts recomendados para trabajar con IA
- `workflows/` — flujos de n8n exportados en JSON
- `ejercicios/` — prácticas del taller
- `ROADMAP.md` — qué va ahora, después y más adelante
- `changelog.md` — qué cambió y por qué

## Cómo trabajamos
- Antes de cambiar algo, contame tu plan en pocos pasos y esperá mi OK.
- Un cambio por vez. Después de cada cambio, decime cómo probarlo.
- Si algo falla, explicá la causa probable antes de intentar arreglarlo.
- Al terminar una tarea, actualizá `ROADMAP.md` y sumá una línea a `changelog.md`.
- Si surge una idea fuera de lo que estamos haciendo, anotala en `ROADMAP.md` en "Más adelante" y no la implementes.

## Cómo probar
- Una función está terminada cuando cumple su criterio de aceptación de `PRD.md`.
- Probá con datos de ejemplo antes de usar datos reales.
- Mostrame la evidencia (lo que se ve en pantalla, la fila creada, la respuesta del flujo), no solo "listo".

## Seguridad y datos
- Nunca escribas claves, tokens ni contraseñas en el código, en un prompt ni en un archivo que se suba a GitHub. Van en `.env`.
- `.env` está en `.gitignore` y no se sube nunca. Si necesitás una variable nueva, agregala con un valor vacío a `.env.example`.
- Antes de exportar un flujo de n8n a `workflows/`, verificá que no incluya credenciales.
- No uses datos personales reales en pruebas.
- Pedime confirmación antes de borrar archivos, datos o flujos.

## Qué no hacer
- No cobrar ni procesar pagos: la plataforma solo informa el costo que declara cada club.
- No hacer chat, app móvil nativa, recomendaciones personalizadas, reseñas de libros ni mails automáticos.
- No pedir aprobación previa para publicar eventos: se publican directo y la moderadora revisa después.
- No cambiar permisos ni estructura de tablas en Supabase sin avisarme: cada rol tiene que ver solo lo que le corresponde.
- No conectar la API de Google Calendar hasta que llegue F10. Antes, solo el botón "Agregar a Google Calendar" (F9).
- No usar datos reales de lectores en pruebas.

## Comandos y accesos útiles
- Diseño: https://www.figma.com/design/iVNJfWuUOUOmo80crgBkY5/Bookclub-Arg
- Repositorio: https://github.com/fcodasanchez/leeConmigo
- Netlify: [PENDIENTE: link del sitio, todavía no existe]
- Supabase: [PENDIENTE: link del proyecto, todavía no existe]
