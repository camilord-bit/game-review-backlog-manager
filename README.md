# Game Review Backlog Manager (n8n, no code)

Turn player reviews from **Steam, the App Store and Google Play** into a product backlog in **Jira**: epics, user stories with acceptance criteria, a prioritised roadmap and proposed versions. One form, one Google Sheet per game, one Jira project per game.

Built with n8n and Gemini as a learning project in no-code AI agents. There is no custom code beyond short n8n expressions.

> Spanish version: [README.es.md](README.es.md)

## What it does

1. You fill in one form: game name, store, app ID, and optionally country, how to handle epics and a Jira key.
2. The workflow checks that the app exists in that store before creating anything.
3. For a new game it creates a Jira project (team-managed Scrum, with versions v1.1, v1.2 and v2.0), copies a template Google Sheet for that game and registers it in a games sheet.
4. It downloads the reviews and saves them in the game's sheet.
5. Gemini analyses up to 40 not-yet-analysed reviews per run, one at a time. Each becomes a backlog item: type (Bug, Mejora, Función nueva or Sin acción), title, user story, acceptance criteria and feature.
6. Gemini proposes 6 to 8 epics once per game and the workflow adds an "Otros" epic. With the option **Revisar a mano** (default) the flow stops here so you can edit the epics in the sheet and run the form again. With **Aceptar las de Gemini** it continues.
7. Gemini groups the backlog items into the epics and assigns impact and effort (1 to 5) and a version. n8n computes the score and writes the roadmap.
8. Epics and stories are created in Jira, each story under its epic, with a link to the original review when the store provides one.

Each run only analyses reviews that are not in the backlog yet, so running the form again with the same game adds new reviews without duplicating tickets.

## Flows

| Flow | Role |
|---|---|
| `Entrada única` | The form and the whole chain. Calls all the others. |
| `Nuevo Juego` | Creates the Jira project and versions, copies the template sheet, registers the game. |
| `Steam a comentarios` | Steam reviews (up to 500). |
| `Reseñas a backlog` | Gemini turns each review into a backlog item. |
| `Generar épicas` | Gemini proposes the epics, once per game. |
| `Backlog a roadmap` | Classifies items into epics, assigns impact, effort and version, computes the score. |
| `Roadmap a Jira` | Creates the epics in Jira. |
| `Historias a Jira` | Creates the stories in Jira under their epic. |

App Store and Google Play reviews are fetched inside `Entrada única`.

Score: `(helpful votes + number of reviews) × impact ÷ effort`, rounded to one decimal. Version rule: effort 1 or 2 is v1.1, effort 3 is v1.2, effort 4 or 5 is v2.0.

## Requirements

- n8n Community Edition, self-hosted (tested on 2.47.5).
- A Google account with Sheets and Drive access (OAuth credentials in n8n).
- A Gemini API key (free tier works; model `gemini-3.5-flash-lite`, temperature 0).
- A Jira Cloud site and an API token.
- An Apify account (free plan) for Google Play reviews. Actor used: `clearrun~google-play-reviews`.

## Setup

### 1. Accounts and keys

1. **Google (Sheets and Drive).** In Google Cloud Console, create a project, enable the Google Sheets API and the Google Drive API, configure the OAuth consent screen and create an OAuth client ID. Use the redirect URL that n8n shows when you create the Google credential. n8n's documentation covers this step by step. While the OAuth app is in Testing mode its tokens expire every 7 days (see Known limits).
2. **Gemini.** Create an API key in Google AI Studio (aistudio.google.com). In n8n, add it as a Google Gemini (PaLM) API credential.
3. **Jira.** Create an API token at id.atlassian.com (Security, API tokens). In n8n, add a Jira Software Cloud API credential with your email, the token and your Jira domain (`your-site.atlassian.net`). The account needs permission to create projects on that site.
4. **Apify** (only needed for Google Play). Create an account, open the Integrations page in Apify Console and create an API token (the Console shows it only once, so copy it). In n8n, add a Query Auth credential with Name `token` and Value your API token. Apify accepts the token as the `token` query parameter.

### 2. Google Sheets

The ID of a sheet is the text between `/d/` and `/edit` in its URL. Both sheets must belong to the Google account used in the n8n credential.

1. **Template sheet.** Create a Google Sheet with four tabs and these headers in row 1:
   - `Hoja 1`: ID, Producto, Tienda, Fecha, Valoración, Idioma, Región aproximada, Horas jugadas, Votos útiles, Comentario, Enlace, Enlace reseña
   - `Backlog`: ID reseña, Tipo, Título, Historia de usuario, Criterios de aceptación, Feature, Tema regional, Idioma, Región aproximada, Votos útiles, Clave Jira
   - `Épicas`: nombre, descripcion
   - `Roadmap`: Épica, Reseñas, Votos útiles, Impacto, Esfuerzo, Puntuación, Versión, Razón, Entrega rápida, IDs, Clave Jira

   The workflow copies this sheet for every new game and names the copy `Backlog - <game name>`.
2. **Games sheet.** Create another Google Sheet whose first tab has: Juego, Tienda, AppID, ID Sheet, Clave Jira, Estado. The workflow uses it as the register of games (it looks games up by AppID and store, and adds a row for each new game).

### 3. Import the workflows

In n8n, create a new workflow for each of the 8 files in `workflows/` and import it (menu with the three dots, Import from file). Import them all before the next steps.

### 4. Replace the placeholders

Search each flow for these texts and replace them:

| Placeholder | Replace with | Where |
|---|---|---|
| `ID_DE_TU_HOJA_REGISTRO_JUEGOS` | ID of the games sheet | `Entrada única`, node `Buscar juego`; `Nuevo Juego`, node `Append row in sheet` |
| `ID_DE_TU_HOJA_PLANTILLA` | ID of the template sheet | `Nuevo Juego`, node `Copy file` |
| `TU_ACCOUNT_ID_DE_JIRA` | Your Jira account ID. While logged in to Jira, open `https://your-site.atlassian.net/rest/api/3/myself` in the browser and copy the value of `accountId`. | `Nuevo Juego`, node `Crear proyecto` |
| `TU-SITIO.atlassian.net` | Your Jira site | HTTP Request nodes in `Nuevo Juego` (`Crear proyecto`, `Crear versión`), `Roadmap a Jira` and `Historias a Jira` |

### 5. Credentials and sub-workflows

Credential IDs were replaced with `REEMPLAZAR`. Open each node that shows a credential warning and select your own:

- **Google Sheets:** nodes that read or write sheets, in almost every flow.
- **Google Drive:** `Nuevo Juego`, node `Copy file`.
- **Gemini:** the Google Gemini Chat Model nodes in `Reseñas a backlog`, `Generar épicas` and `Backlog a roadmap`.
- **Jira Software Cloud:** the HTTP Request nodes in `Nuevo Juego`, `Roadmap a Jira` and `Historias a Jira`.
- **Query Auth (Apify):** `Entrada única`, node `Reseñas Google Play`.

Then, in `Entrada única`, open each Execute Workflow node (`Crear juego nuevo`, `Reseñas Steam`, `Analizar reseñas`, `Épicas`, `Roadmap`, `Épicas a Jira`, `Historias`) and select the matching flow from the list again, because workflow IDs are specific to each n8n instance.

### 6. First test

1. Open `Entrada única` and run it from the `Nuevo juego` form trigger. While testing you use the test URL; activate the workflow to get the production URL.
2. Use a game you know, for example `Celeste`, store `Steam`, app ID `504230`, and leave `Tratamiento de épicas` as `Revisar a mano`.
3. Check that a row appeared in the games sheet, that a Jira project was created and that a `Backlog - Celeste` sheet exists with the reviews and the analysed backlog.
4. Review the epics in the `Épicas` tab of that sheet and run the form again with the same values. The flow now continues to the roadmap and creates the epics and stories in Jira.

Where to find each app ID:

- **Steam:** the number in the store URL, `store.steampowered.com/app/504230`.
- **App Store:** the number after `id` in the URL, `apps.apple.com/.../id512939461`.
- **Google Play:** the text after `id=` in the URL, `play.google.com/store/apps/details?id=com.innersloth.spacemafia`.

## Using it

Open the form from the `Nuevo juego` trigger. Fields:

- `juego`: game name.
- `tienda`: Steam, App Store or Google Play.
- `appid`: Steam app ID, App Store numeric ID, or Google Play package name (for example `com.innersloth.spacemafia`).
- `pais`: optional, only used by App Store and Google Play, default `es`.
- `Tratamiento de épicas`: Revisar a mano (default) or Aceptar las de Gemini.
- `Clave de Jira (opcional)`: 2 to 10 letters and numbers, starting with a letter. If empty, it is built from the game name.

## Known limits

- 40 reviews are analysed per run. Run the form again to analyse more.
- Epics are generated once per game. Edit them in the `Épicas` tab before the second run if the proposal is poor (this happens with games that have mostly positive reviews).
- Steam brings up to 500 reviews (100 per page, 5 pages). The App Store feed is unofficial and returns 5 pages. Google Play brings 20 reviews per run through Apify and the free plan has its own limits.
- Impact and effort come from Gemini and can be equal for every epic. The score does not correct that.
- If a game has no reviews, the flow ends without error and without epics or stories.
- The app check uses the public page or API of each store. A game removed from Steam may be reported as not found.
- Jira keeps the keys of deleted projects reserved, so a deleted test project does not free its key.
- If your Google OAuth app is in Testing mode, its tokens expire every 7 days and the credential must be renewed in n8n.
- Steam review links contain the author's Steam ID. Do not publish screenshots or exports that show them.

## Tested with

Real games from the three stores: Celeste (Steam), Subway Surfers (App Store) and Among Us (Google Play), among others. Not tested: importing the flows on a clean n8n instance, and a game without reviews.

## Author

Juan Camilo Rodríguez Romero, product manager.
