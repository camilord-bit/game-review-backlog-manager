# Game Review Backlog Manager (n8n, sin código)

Convierte las reseñas de jugadores de **Steam, App Store y Google Play** en un backlog de producto en **Jira**: épicas, historias de usuario con criterios de aceptación, un roadmap priorizado y versiones propuestas. Un solo formulario, una hoja de Google por juego y un proyecto de Jira por juego.

Construido con n8n y Gemini como proyecto de aprendizaje en agentes de IA sin código. No hay código propio más allá de expresiones cortas de n8n.

> English version: [README.md](README.md)

## Qué hace

1. Se rellena un solo formulario: nombre del juego, tienda, ID de la app y, opcionalmente, país, tratamiento de las épicas y clave de Jira.
2. El flujo comprueba que la app existe en esa tienda antes de crear nada.
3. Si el juego es nuevo, crea un proyecto de Jira (Scrum gestionado por el equipo, con las versiones v1.1, v1.2 y v2.0), copia una hoja de Google de plantilla para ese juego y lo registra en una hoja de juegos.
4. Descarga las reseñas y las guarda en la hoja del juego.
5. Gemini analiza hasta 40 reseñas aún sin analizar por ejecución, una a una. Cada reseña se convierte en un elemento de backlog: tipo (Bug, Mejora, Función nueva o Sin acción), título, historia de usuario, criterios de aceptación y feature.
6. Gemini propone entre 6 y 8 épicas una sola vez por juego y el flujo añade una épica "Otros". Con la opción **Revisar a mano** (por defecto) el flujo se detiene aquí para que se editen las épicas en la hoja y se vuelva a lanzar el formulario. Con **Aceptar las de Gemini** continúa.
7. Gemini agrupa los elementos del backlog en las épicas y asigna impacto y esfuerzo (de 1 a 5) y una versión. n8n calcula la puntuación y escribe el roadmap.
8. Se crean en Jira las épicas y las historias, cada historia dentro de su épica, con un enlace a la reseña original cuando la tienda lo da.

Cada ejecución solo analiza las reseñas que aún no están en el backlog, así que lanzar el formulario otra vez con el mismo juego añade reseñas nuevas sin duplicar tickets.

## Flujos

| Flujo | Función |
|---|---|
| `Entrada única` | El formulario y toda la cadena. Llama a los demás. |
| `Nuevo Juego` | Crea el proyecto de Jira y las versiones, copia la hoja plantilla y registra el juego. |
| `Steam a comentarios` | Reseñas de Steam (hasta 500). |
| `Reseñas a backlog` | Gemini convierte cada reseña en un elemento de backlog. |
| `Generar épicas` | Gemini propone las épicas, una sola vez por juego. |
| `Backlog a roadmap` | Clasifica los elementos en épicas, asigna impacto, esfuerzo y versión, y calcula la puntuación. |
| `Roadmap a Jira` | Crea las épicas en Jira. |
| `Historias a Jira` | Crea las historias en Jira dentro de su épica. |

Las reseñas de App Store y Google Play se descargan dentro de `Entrada única`.

Puntuación: `(votos útiles + número de reseñas) × impacto ÷ esfuerzo`, redondeada a un decimal. Regla de versión: esfuerzo 1 o 2 es v1.1, esfuerzo 3 es v1.2 y esfuerzo 4 o 5 es v2.0.

## Requisitos

- n8n Community Edition, autoalojado (probado en la 2.47.5).
- Una cuenta de Google con acceso a Sheets y Drive (credenciales OAuth en n8n).
- Una clave de la API de Gemini (sirve el plan gratuito; modelo `gemini-3.5-flash-lite`, temperatura 0).
- Un sitio de Jira Cloud y un token de API.
- Una cuenta de Apify (plan gratuito) para las reseñas de Google Play. Actor usado: `clearrun~google-play-reviews`.

## Puesta en marcha

### 1. Cuentas y claves

1. **Google (Sheets y Drive).** En Google Cloud Console, crear un proyecto, activar la API de Google Sheets y la API de Google Drive, configurar la pantalla de consentimiento de OAuth y crear un ID de cliente OAuth. Usar la URL de redirección que muestra n8n al crear la credencial de Google. La documentación de n8n explica este paso con detalle. Mientras la aplicación OAuth esté en modo de pruebas, sus tokens caducan cada 7 días (ver Límites conocidos).
2. **Gemini.** Crear una clave de API en Google AI Studio (aistudio.google.com). En n8n, añadirla como credencial Google Gemini (PaLM) API.
3. **Jira.** Crear un token de API en id.atlassian.com (Seguridad, Tokens de API). En n8n, añadir una credencial Jira Software Cloud API con el correo, el token y el dominio de Jira (`tu-sitio.atlassian.net`). La cuenta necesita permiso para crear proyectos en ese sitio.
4. **Apify** (solo para Google Play). Crear una cuenta, abrir la página Integrations de Apify Console y crear un token de API (la consola lo muestra una sola vez, así que hay que copiarlo). En n8n, añadir una credencial Query Auth con Name `token` y Value el token de API. Apify acepta el token como parámetro de consulta `token`.

### 2. Hojas de Google

El ID de una hoja es el texto que hay entre `/d/` y `/edit` en su URL. Las dos hojas deben pertenecer a la cuenta de Google que usa la credencial de n8n.

1. **Hoja plantilla.** Crear una hoja de Google con cuatro pestañas y estos encabezados en la fila 1:
   - `Hoja 1`: ID, Producto, Tienda, Fecha, Valoración, Idioma, Región aproximada, Horas jugadas, Votos útiles, Comentario, Enlace, Enlace reseña
   - `Backlog`: ID reseña, Tipo, Título, Historia de usuario, Criterios de aceptación, Feature, Tema regional, Idioma, Región aproximada, Votos útiles, Clave Jira
   - `Épicas`: nombre, descripcion
   - `Roadmap`: Épica, Reseñas, Votos útiles, Impacto, Esfuerzo, Puntuación, Versión, Razón, Entrega rápida, IDs, Clave Jira

   El flujo copia esta hoja para cada juego nuevo y llama a la copia `Backlog - <nombre del juego>`.
2. **Hoja de juegos.** Crear otra hoja de Google cuya primera pestaña tenga: Juego, Tienda, AppID, ID Sheet, Clave Jira, Estado. El flujo la usa como registro de juegos (busca por AppID y tienda, y añade una fila por cada juego nuevo).

### 3. Importar los flujos

En n8n, crear un flujo nuevo por cada uno de los 8 archivos de `workflows/` e importarlo (menú de los tres puntos, Import from file). Conviene importarlos todos antes de seguir.

### 4. Sustituir los marcadores

Buscar estos textos en cada flujo y sustituirlos:

| Marcador | Sustituir por | Dónde |
|---|---|---|
| `ID_DE_TU_HOJA_REGISTRO_JUEGOS` | ID de la hoja de juegos | `Entrada única`, nodo `Buscar juego`; `Nuevo Juego`, nodo `Append row in sheet` |
| `ID_DE_TU_HOJA_PLANTILLA` | ID de la hoja plantilla | `Nuevo Juego`, nodo `Copy file` |
| `TU_ACCOUNT_ID_DE_JIRA` | El ID de cuenta de Jira. Con la sesión iniciada en Jira, abrir en el navegador `https://tu-sitio.atlassian.net/rest/api/3/myself` y copiar el valor de `accountId`. | `Nuevo Juego`, nodo `Crear proyecto` |
| `TU-SITIO.atlassian.net` | El sitio de Jira | Nodos HTTP Request de `Nuevo Juego` (`Crear proyecto`, `Crear versión`), `Roadmap a Jira` e `Historias a Jira` |

### 5. Credenciales y subflujos

Los IDs de credenciales se sustituyeron por `REEMPLAZAR`. Hay que abrir cada nodo que muestre un aviso de credencial y elegir la propia:

- **Google Sheets:** los nodos que leen o escriben hojas, en casi todos los flujos.
- **Google Drive:** `Nuevo Juego`, nodo `Copy file`.
- **Gemini:** los nodos Google Gemini Chat Model de `Reseñas a backlog`, `Generar épicas` y `Backlog a roadmap`.
- **Jira Software Cloud:** los nodos HTTP Request de `Nuevo Juego`, `Roadmap a Jira` e `Historias a Jira`.
- **Query Auth (Apify):** `Entrada única`, nodo `Reseñas Google Play`.

Después, en `Entrada única`, abrir cada nodo Execute Workflow (`Crear juego nuevo`, `Reseñas Steam`, `Analizar reseñas`, `Épicas`, `Roadmap`, `Épicas a Jira`, `Historias`) y volver a elegir el flujo correspondiente de la lista, porque los IDs de flujo son propios de cada instancia de n8n.

### 6. Primera prueba

1. Abrir `Entrada única` y lanzarlo desde el disparador de formulario `Nuevo juego`. Mientras se prueba se usa la URL de prueba; al activar el flujo aparece la URL de producción.
2. Usar un juego conocido, por ejemplo `Celeste`, tienda `Steam`, ID de app `504230`, y dejar `Tratamiento de épicas` en `Revisar a mano`.
3. Comprobar que aparece una fila en la hoja de juegos, que se creó un proyecto de Jira y que existe una hoja `Backlog - Celeste` con las reseñas y el backlog analizado.
4. Revisar las épicas en la pestaña `Épicas` de esa hoja y lanzar el formulario otra vez con los mismos valores. Ahora el flujo continúa hasta el roadmap y crea las épicas y las historias en Jira.

Dónde encontrar el ID de cada app:

- **Steam:** el número de la URL de la tienda, `store.steampowered.com/app/504230`.
- **App Store:** el número que va después de `id` en la URL, `apps.apple.com/.../id512939461`.
- **Google Play:** el texto que va después de `id=` en la URL, `play.google.com/store/apps/details?id=com.innersloth.spacemafia`.

## Uso

El formulario se abre desde el disparador `Nuevo juego`. Campos:

- `juego`: nombre del juego.
- `tienda`: Steam, App Store o Google Play.
- `appid`: el ID de la app en Steam, el ID numérico de App Store o el nombre de paquete de Google Play (por ejemplo `com.innersloth.spacemafia`).
- `pais`: opcional, solo lo usan App Store y Google Play, por defecto `es`.
- `Tratamiento de épicas`: Revisar a mano (por defecto) o Aceptar las de Gemini.
- `Clave de Jira (opcional)`: de 2 a 10 letras y números, empezando por letra. Si se deja vacío, se construye con el nombre del juego.

## Límites conocidos

- Se analizan 40 reseñas por ejecución. Para analizar más, se vuelve a lanzar el formulario.
- Las épicas se generan una sola vez por juego. Si la propuesta es pobre (ocurre con juegos de reseñas casi todas positivas), se editan en la pestaña `Épicas` antes de la segunda ejecución.
- Steam trae hasta 500 reseñas (100 por página, 5 páginas). El feed de App Store no es oficial y devuelve 5 páginas. Google Play trae 20 reseñas por ejecución a través de Apify, y el plan gratuito tiene sus propios límites.
- El impacto y el esfuerzo vienen de Gemini y pueden salir iguales en todas las épicas. La puntuación no lo corrige.
- Si un juego no tiene reseñas, el flujo termina sin error y sin épicas ni historias.
- La comprobación de la app usa la página o la API pública de cada tienda. Un juego retirado de Steam puede darse por no encontrado.
- Jira mantiene reservadas las claves de los proyectos borrados, así que borrar un proyecto de prueba no libera su clave.
- Si la aplicación OAuth de Google está en modo de pruebas, sus tokens caducan cada 7 días y hay que renovar la credencial en n8n.
- Los enlaces de reseña de Steam contienen el ID de Steam del autor. No hay que publicar capturas ni exportaciones donde se vean.

## Probado con

Juegos reales de las tres tiendas: Celeste (Steam), Subway Surfers (App Store) y Among Us (Google Play), entre otros. Sin probar: importar los flujos en un n8n limpio y un juego sin reseñas.

## Autor

Juan Camilo Rodríguez Romero, product manager.
