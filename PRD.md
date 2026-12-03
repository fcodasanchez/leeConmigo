# PRD — Lee Conmigo

## Ficha rápida

| Campo | Completar |
| --- | --- |
| Nombre de la herramienta | Lee Conmigo |
| Autor/a | Florencia Coda Sánchez, cofundadora de ¿Vale la pena leer...? (club de lectura y podcast literario) |
| Fecha | 2026-12-02 |
| Versión del documento | 0.4 |
| Resumen en una frase | Una plataforma que conecta clubes de lectura con lectores: perfiles de club, un calendario público de eventos con filtros y una agenda personal. |

**Qué es.** Lee Conmigo permite que los clubes creen su perfil, publiquen eventos y gestionen inscripciones. Los lectores crean una cuenta, descubren clubes, siguen a sus favoritos y se inscriben en actividades. Su objetivo es visibilizar tanto a los clubes populares como a los pequeños o especializados, y facilitar el encuentro con propuestas poco convencionales o autores menos conocidos.

## 1. Problema

| Pregunta | Respuesta |
| --- | --- |
| ¿Qué pasa hoy? | Los clubes de lectura, sobre todo los chicos o especializados, son difíciles de encontrar. Cada club define sus propias fechas, modalidad y costos, y no hay un lugar común donde todo eso se vea junto. |
| ¿A quién le pasa? | A lectores que buscan comunidad (incluso con propuestas poco convencionales) y a clubes que quieren sumar gente. |
| ¿Cada cuánto? | Cada club define su propia frecuencia. [PENDIENTE: cantidad aproximada de eventos por mes en el piloto] |
| ¿Cuánto cuesta hoy? | [PENDIENTE] |
| ¿Cómo se resuelve hoy? | Cada club anuncia por Instagram o WhatsApp, y la difusión va de boca en boca para que se enteren personas nuevas. |

**Las tres preguntas antes de construir**

- [x] **¿Se repite?** Sí: cada club publica eventos de forma recurrente y los lectores buscan actividades todo el tiempo.
- [x] **¿Están los datos?** Sí: los carga cada club al crear su perfil y sus eventos.
- [x] **¿Se puede verificar?** Sí: con la cantidad de clubes con perfil, eventos publicados e inscripciones registradas.

## 2. Usuario

Hay tres roles.

| Rol | Quién es | Qué hace | Qué decisión la ayuda a tomar |
| --- | --- | --- | --- |
| Lector/a | Persona interesada en leer en comunidad. | Descubre clubes, filtra el calendario, sigue clubes, se inscribe y consulta su agenda. | A qué club o evento sumarse. |
| Club | Organizador/a de un club de lectura (perfil no técnico). | Crea el perfil del club, publica eventos y ve las inscripciones. | Cuánta gente va a venir y cómo difundir sus encuentros. |
| Moderadora general | La autora del proyecto. | Revisa, edita o da de baja clubes y eventos. | Qué contenido es apropiado y está actualizado. |

Uso previsto: desde el celular o la compu, en cualquier momento del día.

## 3. Objetivo y métrica de éxito

- **Objetivo:** que los clubes de lectura de Buenos Aires, grandes y chicos, sean encontrables y reciban inscripciones.
- **Cómo lo medimos:** cantidad de clubes con perfil publicado e inscripciones registradas a eventos.
- **Hoy:** 0 (la plataforma todavía no existe). Hay al menos 8 clubes interesados en sumarse, además del club de la autora.
- **Meta a 90 días del lanzamiento:** 10 clubes con perfil y 50 inscripciones.

## 4. Qué hace la herramienta

| # | Historia de usuario | Criterio de aceptación | Prioridad |
| --- | --- | --- | --- |
| F1 | Como club, quiero crear el perfil de mi club, para que me encuentren. | El perfil se publica con nombre, descripción, géneros, modalidad habitual y ubicación. | MVP |
| F2 | Como club, quiero publicar eventos con mi propia frecuencia y mi propio costo, para convocar lectores. | El evento aparece en el calendario con fecha, horario, tipo de evento (por ejemplo, debate), libro y autor, modalidad, lugar (o enlace, como Google Meet), género, acceso (con inscripción o libre), cupo opcional y costo (gratis, pago o mixto, más un texto libre). El club puede crear un evento único o repetirlo con la frecuencia que elija. | MVP |
| F3 | Como lector, quiero ver un calendario público con filtros, para encontrar actividades. | Se filtra por fecha, ubicación, modalidad, género literario y autor, y se muestran solo los eventos que coinciden. | MVP |
| F4 | Como lector, quiero crear una cuenta y seguir clubes, para no perderme sus actividades. | Tras registrarme puedo seguir y dejar de seguir un club. | MVP |
| F5 | Como lector, quiero inscribirme a un evento, para asegurar mi lugar. | La inscripción queda registrada y el club la ve en su lista de inscriptos. | MVP |
| F6 | Como moderadora general, quiero poder editar o dar de baja clubes y eventos, para cuidar la calidad de lo publicado. | Desde un panel, la moderadora edita o da de baja un club o un evento y deja de verse en el sitio público. | MVP |
| F7 | Como lector, quiero una agenda personal, para ver mis actividades. | Muestra los eventos de los clubes que sigo y aquellos a los que me inscribí. | Después |
| F8 | Como lector, quiero descubrir clubes pequeños o especializados, para encontrar propuestas poco convencionales. | [PENDIENTE: criterio de descubrimiento] | Después |
| F9 | Como lector, quiero llevar un evento a mi Google Calendar, para no olvidarme. | Un botón "Agregar a Google Calendar" en cada evento abre el evento ya cargado en mi calendario. | Después |
| F10 | Como plataforma, quiero conectarme con Google Calendar mediante su API, para sincronizar eventos. | [PENDIENTE: dirección de la conexión y criterio de aceptación] | Más adelante |
| F11 | Como lector, quiero que me avise cuando dos eventos de mi agenda se superponen o son compatibles (por ejemplo, uno virtual y otro presencial el mismo día), para organizarme. | [PENDIENTE: el diseño ya lo muestra ("Se superpone con..." y "Doble jornada compatible con..."); falta definir la regla exacta] | Más adelante |

**Sobre costos.** La plataforma no cobra ni procesa pagos: solo informa lo que declara cada club. Cada club decide si el evento es gratis, pago o mixto, y lo aclara en un texto libre.

## 5. Recorrido del usuario

**Lector/a**

1. Entra al calendario público.
2. Filtra por fecha, ubicación, modalidad, género o autor.
3. Abre un evento y ve el detalle, el costo y el club.
4. Crea una cuenta o inicia sesión.
5. Se inscribe al evento.
6. Sigue al club para enterarse de sus próximos eventos.
7. Más adelante: consulta su agenda personal.

**Club**

1. Crea una cuenta de club.
2. Completa el perfil del club.
3. Publica un evento (único o repetido) con modalidad, lugar y costo.
4. Ve quién se inscribió.

**Moderadora general**

1. Entra al panel de moderación.
2. Revisa clubes y eventos publicados.
3. Edita o da de baja lo que corresponda.

## 6. Cómo se ve

**Pantallas:** Calendario (principal), Detalle de evento, Perfil de club, Mi agenda (después), Panel del club y Panel de moderación.

| Estado | Qué se ve |
| --- | --- |
| Vacío | Calendario: "No hay eventos con estos filtros", con botón para limpiarlos. Agenda: invitación a seguir un club o inscribirse, con enlace a la lista de clubes. Panel del club: "Publicá tu primer evento". |
| Cargando | Tarjetas de evento en forma de esqueleto. El botón de inscripción queda deshabilitado mientras se procesa. |
| Con resultados | Eventos ordenados por fecha, en tarjetas con título, club, fecha, modalidad, lugar, género, autor y costo. Los filtros están siempre visibles. [PENDIENTE: criterio para que los clubes chicos no queden relegados] |
| Con error | Mensaje "No pudimos cargar los eventos. Probá de nuevo", con botón de reintento. Si falla una inscripción, se explica el motivo (sesión vencida, cupo completo, sin conexión) y se conservan los datos ingresados. |

**Tono y estilo:** se parte de un diseño ya armado en Figma ("Bookclub-Arg"), pensado primero para celular (402 px de ancho), que se adapta durante la maqueta.

- **Pantallas existentes en el diseño:** Agenda en vista de lista y en vista de calendario, Clubes de lectura (con buscador por temática, zona o libro), y Mis eventos (con pestañas).
- **Navegación:** barra inferior con Agenda, Clubes, Mis eventos y Perfil, y un botón flotante "Nuevo evento".
- **Estilo:** tema oscuro con fondo gris carbón y acento turquesa. Cada evento y cada club es una tarjeta grande de color propio (rosa, violeta, verde, naranja), con etiquetas de horario y modalidad, ícono de tipo de evento, lugar y club.
- **Colores del diseño:** fondo `#2b2b2b`, fondo secundario `#414141`, acento `#7ff2f2`, títulos `#fcfcfc`, subtítulos `#e8e8e8` y texto `#d4d0d0`. Las tarjetas usan paletas de rosa, violeta, verde, naranja, azul y amarillo.
- **Tono de los textos:** cercano, en voseo ("Descubrí clubes de lectura", "Explorá las comunidades literarias").
- [PENDIENTE: tipografía; no pude leerla del diseño.]

## 7. Fuera de alcance (primera versión)

- Cobros y venta de entradas: la plataforma solo informa el costo.
- Chat o mensajería entre usuarios.
- Aplicación móvil nativa: la web se adapta al celular.
- Recomendaciones personalizadas.
- Reseñas de libros.
- Mails o avisos automáticos.
- Cobertura fuera de Buenos Aires: se amplía al resto del país más adelante.
- Cualquier función que no esté en la tabla del punto 4.

## 8. Datos

| Pregunta | Respuesta |
| --- | --- |
| ¿Qué entra? | Datos de clubes (nombre, descripción, géneros, modalidad, ubicación), eventos (fecha, frecuencia, lugar, género, autor, costo, cupo opcional) y cuentas de lectores (nombre y mail). |
| ¿De dónde sale? | De los propios clubes y lectores, cargados en la plataforma. |
| ¿En qué formato? | Formularios de la aplicación; se guardan en tablas de la base de datos. |
| ¿Qué sale? | Calendario filtrable, perfiles públicos, listas de inscriptos para cada club y agenda personal. |
| ¿Dónde se guarda? | Supabase (base de datos con cuentas y permisos por rol). |
| ¿Hay datos personales o sensibles? | Sí: nombre y mail de lectores, e inscripciones. Cada rol ve solo lo que le corresponde. No se usan datos reales en pruebas. |

## 9. El paso con IA

Sin IA en el MVP: la idea no la necesita. Si más adelante se suma (por ejemplo, para sugerir clubes afines), se documenta en `docs/prompts.md` y se pone un límite de gasto.

## 10. Stack y herramientas

| Parte | Qué resuelve | Herramienta elegida | Notas |
| --- | --- | --- | --- |
| Interfaz | Lo que ven y usan lectores, clubes y moderadora | Diseño en Figma ("Bookclub-Arg") y código en este repositorio, escrito con Claude (React con Vite) | Primero se completa el diseño en Figma; después se construye de a una función por vez. |
| Automatización | Pasos que corren solos | Ninguna en el MVP | Los mails de confirmación quedan para después. |
| IA | Leer, clasificar, escribir | Ninguna en el MVP | |
| Datos | Dónde se guarda la información | Supabase, creado directamente en la cuenta de la autora | Cuentas, roles y permisos. La app se conecta con las claves del proyecto, guardadas en `.env` y en las variables de entorno de Netlify. |
| Publicación | Dónde vive y cómo se comparte | Netlify, publicando desde el repositorio de GitHub | Subdominio gratuito de Netlify; el dominio propio queda para más adelante. |
| Calendario externo | Llevar eventos a Google Calendar | Primero un botón "Agregar a Google Calendar" (F9); la API completa después (F10) | El botón es un enlace y no requiere credenciales. La API sí requiere configurar un proyecto de Google y credenciales. |

**Costo objetivo: $0 por ahora.** Se trabaja con los planes gratuitos de cada herramienta. Tienen límites y pueden cambiar. [PENDIENTE: verificar los límites vigentes de Netlify, Supabase y la API de Google Calendar antes de construir.]

## 11. Riesgos y supuestos

| Riesgo o supuesto | Qué pasa si ocurre | Cómo lo cuidamos |
| --- | --- | --- |
| Pocos clubes publican eventos. | El calendario se ve vacío y no atrae lectores. | Arrancar con los clubes que ya quieren sumarse (al menos 8, más el de la autora) y cargar sus primeros eventos antes de abrir al público. |
| Datos personales de lectores expuestos. | Pérdida de confianza y problemas legales. | Permisos por rol en Supabase: cada lector ve solo lo suyo y cada club ve solo sus inscriptos. Probar los permisos antes de publicar. |
| Eventos falsos o desactualizados. | Lectores que van a un encuentro que no existe. | Los eventos se publican directo, sin aprobación previa. La moderadora general revisa después y puede editar o dar de baja eventos y clubes. Si el volumen crece, se reevalúa. |
| Costos mal informados. | Lectores que se sorprenden con un cobro inesperado. | Campo de costo obligatorio en cada evento (gratis, pago o mixto) más un texto libre. La plataforma aclara que el costo lo declara cada club. |
| Se agotan los límites de los planes gratuitos. | La plataforma se frena o hay que pasar a un plan pago. | Revisar el consumo una vez por mes. |
| Se filtran las claves del proyecto. | Alguien accede a la base de datos. | Las claves viven en `.env` y en las variables de entorno de Netlify, nunca en el código ni en GitHub (el repositorio es público). |
| El código lo escribe Claude y la autora no programa. | Un error pasa inadvertido o los cambios se vuelven difíciles de revisar. | Un cambio por vez, con un plan previo y una prueba en la vista previa de Netlify antes de dar cada función por terminada. |

## 12. Roadmap inicial

| Ahora (MVP) | Después | Más adelante |
| --- | --- | --- |
| Diseño de las pantallas que faltan en Figma; proyecto de Supabase; conexión de Netlify con el repositorio | Base de la app con datos de ejemplo, cuentas y roles, perfil del club, eventos, calendario con filtros, inscripciones, moderación | Agenda personal, descubrimiento de clubes chicos, mails de confirmación, ampliar a todo el país |

El detalle está en `ROADMAP.md`.

## 13. Preguntas abiertas

- [ ] [PENDIENTE] Cantidad aproximada de eventos por mes en el piloto.
- [ ] [PENDIENTE] Costo actual de la situación (tiempo o inscriptos que se pierden).
- [ ] [PENDIENTE] Criterio de orden para que los clubes chicos no queden relegados.
- [ ] [PENDIENTE] Criterio de descubrimiento de clubes especializados (F8).
- [ ] [PENDIENTE] Dirección de la conexión con Google Calendar (F10).
- [ ] [PENDIENTE] Tipografía del diseño de Figma.
- [ ] [PENDIENTE] Regla de superposición y compatibilidad entre eventos (F11).
- [ ] [PENDIENTE] En el diseño, "Libre" aparece junto a "Con inscripción": confirmar que se refiere al acceso (sin inscripción previa) y no al costo.
- [ ] [PENDIENTE] Verificar límites vigentes de los planes gratuitos de Netlify, Supabase y Google Calendar.
