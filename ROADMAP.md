# ROADMAP — Lee Conmigo

<!--
El plan vivo del proyecto. Lo leen vos y el agente al empezar cada sesión.
Reglas:
- "Ahora" tiene pocas cosas: lo que se está construyendo en este momento.
- Cada ítem usa el ID de la función del PRD (F1, F2...) cuando corresponde.
- Al terminar algo, se mueve a "Completado" con la fecha.
- Las ideas nuevas entran en "Más adelante", no se construyen en el momento.
-->

Última actualización: 2026-12-02 (cambio de Lovable a código propio y Netlify)

## Ahora
- [ ] Completar en Figma ("Bookclub-Arg") las pantallas que faltan: filtros (fecha, ubicación, modalidad, género y autor), detalle de evento, perfil de club, panel del club, panel de moderación, ingreso y registro, y los estados vacío, cargando y error.
- [ ] Crear el proyecto de Supabase en la cuenta de la autora y guardar sus claves en `.env` (nunca en GitHub).
- [ ] Conectar Netlify con el repositorio de GitHub y cargar las variables de entorno.

## Después
- [ ] Base de la app (React con Vite) con la pantalla principal y datos de ejemplo, publicada en Netlify.
- [ ] F4 (base) — Cuentas y roles en Supabase: lector, club y moderadora general, con permisos por rol probados.
- [ ] F1 — Perfil del club: crearlo y publicarlo con nombre, descripción, géneros, modalidad y ubicación.
- [ ] F2 — Eventos del club: primero evento único con costo (gratis, pago o mixto, más texto libre); después repetición con la frecuencia que elija cada club.
- [ ] F3 — Calendario público conectado a los eventos reales, con todos los filtros.
- [ ] F4 — Seguir y dejar de seguir clubes.
- [ ] F5 — Inscripción a eventos y lista de inscriptos para cada club.
- [ ] F6 — Panel de la moderadora general para editar o dar de baja clubes y eventos (los eventos se publican sin aprobación previa).
- [ ] F9 — Botón "Agregar a Google Calendar" en cada evento.
- [ ] Cargar los primeros clubes del piloto (al menos 8 más el de la autora) antes de abrir al público.

## Más adelante
- [ ] F7 — Agenda personal.
- [ ] F8 — Descubrimiento de clubes pequeños o especializados.
- [ ] F10 — Conexión con la API de Google Calendar.
- [ ] F11 — Avisos de superposición y compatibilidad entre eventos de la agenda.
- [ ] Mails de confirmación de inscripción.
- [ ] Ampliar la cobertura de Buenos Aires a todo el país.
- [ ] Dominio propio.
- [ ] Paso con IA (por ejemplo, sugerir clubes afines), con límite de gasto.

## Mantenimiento
- [ ] Una vez por mes, revisar el consumo de los planes gratuitos de Netlify y Supabase.
- [ ] Verificar los límites vigentes de los planes gratuitos (Netlify, Supabase y Google Calendar) antes de empezar a construir.
- [ ] Antes de abrir al público, probar que cada rol ve solo los datos que le corresponden.
- [ ] Borrar los datos de prueba antes del lanzamiento.

## Completado
- 2026-12-02 — F0 — PRD y roadmap iniciales completados
