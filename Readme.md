# Receptes

Receptari familiar i personal: una web estàtica (GitHub Pages) amb buscador i filtres per etiquetes, i un backend a Google Apps Script per afegir i editar receptes, també a partir de text o fotos amb Gemini.

🌐 **Web:** https://miquelpairo.github.io/receptes/

## Com funciona

```
┌────────────────────────────┐
│ index.html (GitHub Pages)  │  ← llegeix receptes_index.json
└─────────────┬──────────────┘
              │ POST (acció + contrasenya)
┌─────────────▼──────────────┐
│ Google Apps Script         │  ── Gemini (text / fotos → recepta)
│ apps-script/Code.gs        │
└─────────────┬──────────────┘
              │ GitHub API (commit)
┌─────────────▼──────────────┐      ┌──────────────┐
│ receptes_index.json        │ ───► │ còpia a Drive│
└────────────────────────────┘      └──────────────┘
```

- La web és només lectura: carrega `receptes_index.json` i filtra al navegador.
- Qualsevol canvi (crear, editar, esborrar, etiquetes) passa per l'Apps Script, que valida la contrasenya, fa el commit del JSON a GitHub i en desa una còpia a Drive. Per això l'historial té commits "(admin web)" i "via inbox".
- També hi ha una **inbox a Drive**: els Google Docs amb el nom `RECEPTA…` es processen amb `processInbox()` i s'afegeixen automàticament. Els correctes van a `processats/` i els que fallen a `revisar/`.

## Funcions de la web

- Cerca per text (amb una ✕ per esborrar-la) i filtres per etiquetes, agrupats per eixos.
- Vista compacta (per defecte) o vista de targetes. En clicar una recepta de la compacta se n'obre la targeta.
- **Preguntar a Gemini:** el botó «✦ Gemini ↗», al costat del títol de cada recepta, la copia al porta-retalls dins d'una plantilla de prompt i obre Gemini en una pestanya nova. Només cal enganxar-la i escriure la petició al final, en qualsevol idioma. La plantilla i la recepta es copien en l'idioma de la pàgina. No cal contrasenya ni fa servir la clau de l'API.
- **Idiomes:** el selector de dalt (Català · English · 日本語) mostra la web i les receptes en anglès o en japonès (textos de la pàgina, etiquetes, títol, ingredients i elaboració), amb el nom original a sota. Els noms de les etiquetes són a `TAG_NAMES`, dins d'`index.html`; una etiqueta nova surt sense traduir fins que s'hi afegeix. Si una recepta encara no està traduïda, o s'ha editat des de llavors, se'n mostra el text original.
- **Enllaços directes:** l'adreça recull l'idioma, els filtres, la cerca, la vista i la recepta oberta, i es pot copiar i enviar. Paràmetres: `lang=en` o `lang=ja`, `tags=japones,peix` (sense accents, separades per comes), `q=text`, `vista=targetes` i `recepta=id`.
- **Mode admin** (botó de contrasenya):
  - **admin:** crear, editar, esborrar, canviar etiquetes i afegir etiquetes noves a la taxonomia.
  - **família:** només crear receptes noves.
- **Importar amb Gemini:** enganxar text d'un blog o pujar fins a 4 fotos (també manuscrites) i obtenir la recepta estructurada per revisar-la abans de desar.

## Estructura del repositori

| Ruta | Contingut |
|---|---|
| `index.html` | La web (HTML + CSS + JS en un sol fitxer) |
| `receptes_index.json` | Les dades: totes les receptes i la taxonomia d'etiquetes |
| `receptes_en.json`, `receptes_ja.json` | Traduccions a l'anglès i al japonès, per `id` (les manté al dia l'Apps Script) |
| `apps-script/Code.gs` | Codi del backend (Google Apps Script) |
| `apps-script/Traduccio.gs` | Traducció automàtica a l'anglès i al japonès amb Gemini |
| `Docs/Reculls/` | Reculls originals en Word (Curs de RAMEN, Les receptes de l'àvia…) |
| `Docs/Receptes/` | Receptes individuals en Word |
| `Scripts/receptes_indexer.py` | Genera l'índex JSON a partir dels DOCX |
| `Scripts/archive/` | Scripts d'un sol ús i la primera versió de la web |

## Format de `receptes_index.json`

```json
{
  "total": 120,
  "generated": false,
  "taxonomy": { "Cuina": { "select": "one", "required": true, "tags": ["Català", "…"] }, "…": {} },
  "recipes": [
    {
      "id": "pollastre-teriyaki",
      "name": "Pollastre teriyaki",
      "source": "Web",
      "added": "2026-09-07",
      "tags": ["Asiàtic", "Japonès", "Principal", "Carn"],
      "ingredients": ["…"],
      "instructions": "1. …\n2. …",
      "url": "https://…"
    }
  ]
}
```

- `id`: el nom en format *slug*. Ha de ser únic.
- `source`: `Gemini`, `Web`, `DOCX` o `DOCX (recuperada)`.
- `url`: opcional, enllaç `http(s)` a la recepta original quan ve d'una web.
- Les receptes es desen ordenades alfabèticament i `total` s'actualitza sol.

### Taxonomia

Cada eix defineix si s'hi pot triar una o diverses etiquetes (`select`) i si és obligatori (`required`). L'Apps Script rebutja receptes amb etiquetes fora del vocabulari.

| Eix | Selecció | Obligatori |
|---|---|---|
| Cuina | una | sí |
| Estil asiàtic | diverses | no |
| Tipus de plat | una | sí |
| Ingredient | diverses | no |
| Base | diverses | no |
| Família | diverses | no |

Les etiquetes noves s'afegeixen des de la web en mode admin; no cal editar el JSON a mà.

## Backend (Apps Script)

El codi és a `apps-script/Code.gs`. Està desplegat com a aplicació web i la URL és a `ADMIN_ENDPOINT` dins d'`index.html`.

**Script Properties necessàries** (mai al codi ni al repositori):

| Propietat | Ús |
|---|---|
| `GITHUB_TOKEN` | Token amb permís d'escriptura al contingut d'aquest repositori |
| `GEMINI_API_KEY` | Clau de l'API de Gemini |
| `ADMIN_PASSWORD` | Contrasenya del rol admin |
| `FAMILY_PASSWORD` | Contrasenya del rol família |

**Accions (`doPost`)**: `auth`, `saveRecipe`, `parseText`, `parseImages` (admin i família) i `delete`, `updateTags`, `addTag` (només admin).

**Inbox**: `processInbox()` es pot programar amb un activador de temps.

Després de canviar el codi cal fer **Implementa → Gestiona implementacions → Edita → Versió nova** perquè la URL publicada faci servir la versió nova.

### Traducció a l'anglès i al japonès

`apps-script/Traduccio.gs` és un fitxer a part dins del mateix projecte d'Apps Script. Per posar-lo en marxa:

1. A l'editor, **+ → Script**, anomena'l `Traduccio` i enganxa-hi el contingut del fitxer.
2. Executa una vegada `activarTraduccio` i accepta els permisos. No cal fer cap implementació nova.

A partir d'aquí, `translatePending` s'executa cada hora: tradueix les receptes noves o editades, treu les esborrades i desa `receptes_en.json` i `receptes_ja.json` a GitHub i a Drive. Si no hi ha res pendent, no crida Gemini. Si s'acaba la quota, desa el que ha fet i continua a l'hora següent.

## Munta la teva pròpia versió

Pots copiar el projecte i adaptar-lo com vulguis. La teva còpia és independent: té les seves receptes, les seves claus i el seu backend.

**1. Copia el repositori i publica la web**

- Fes un *Fork* d'aquest repositori al teu compte de GitHub.
- A **Settings → Pages**, tria *Deploy from a branch*, branca `main`, carpeta `/ (root)`.
- La web quedarà a `https://EL_TEU_USUARI.github.io/receptes/`, de moment amb les receptes d'aquest repositori.

**2. Buida les receptes** (opcional)

A `receptes_index.json`, deixa `"total": 0` i `"recipes": []`. Mantén `taxonomy` i canvia-hi les etiquetes que vulguis (per exemple, les de l'eix Família).

**3. Crea dues carpetes a Google Drive**

Una per a la inbox i una per a la còpia del JSON. L'ID de cada carpeta és el final de la seva URL: `https://drive.google.com/drive/folders/ID`.

Dona permís d'edició a la inbox només a qui pugui publicar receptes: els documents `RECEPTA…` que s'hi processen es publiquen sense demanar contrasenya.

**4. Crea el backend**

A [script.google.com](https://script.google.com), crea un projecte nou, enganxa-hi `apps-script/Code.gs` i canvia aquests valors de `CONFIG`:

| Valor | Què hi has de posar |
|---|---|
| `GITHUB_OWNER` | El teu usuari de GitHub |
| `GITHUB_REPO` | El nom del teu repositori |
| `INBOX_FOLDER_ID` | ID de la carpeta de la inbox |
| `MIRROR_FOLDER_ID` | ID de la carpeta de la còpia |

**5. Afegeix les teves claus**

A **Configuració del projecte → Propietats de l'script**, crea les quatre propietats de la taula de [Backend](#backend-apps-script):

- `GITHUB_TOKEN`: un token *fine-grained* de GitHub limitat al teu repositori, amb el permís *Contents: Read and write*.
- `GEMINI_API_KEY`: una clau de [Google AI Studio](https://aistudio.google.com/apikey).
- `ADMIN_PASSWORD` i `FAMILY_PASSWORD`: les contrasenyes que tu triïs, diferents entre elles.

No escriguis mai aquests valors al codi. Tampoc comparteixis el projecte d'Apps Script amb permís d'edició, perquè qui el pot editar pot veure les claus.

**6. Autoritza'l i implementa'l**

- Executa un cop `testGeminiApi` des de l'editor i accepta els permisos. Al registre hi ha de sortir el codi `200`.
- Ves a **Implementa → Nova implementació → Aplicació web**, amb *Executa com a: jo* i *Qui hi té accés: qualsevol persona*.
- Copia la URL que acaba en `/exec` a `ADMIN_ENDPOINT`, dins d'`index.html`, i puja el canvi.

Fins que no canviïs `ADMIN_ENDPOINT`, la teva web cridarà el backend d'aquest repositori i el mode admin no et funcionarà.

**7. Comprova-ho**

Entra en mode admin a la teva web i crea una recepta de prova. Ha d'aparèixer un commit "(admin web)" al teu repositori i una còpia del JSON a Drive. La web pot trigar un parell de minuts a mostrar-la.

Si vols que la inbox es processi sola, afegeix un activador de temps per a `processInbox`.

## Scripts Python

Es van fer servir per a la importació inicial des de Word. Requereixen `python-docx`.

- `Scripts/receptes_indexer.py`: genera un índex JSON a partir dels DOCX i Google Docs.
- `Scripts/archive/`: scripts que ja han complert la seva funció (dividir els reculls, ordenar carpetes) i la primera versió del buscador (`receptes_buscador.html` + `receptes_dades.js`). Es guarden com a referència.

`credentials.json` i `token.json` (accés a Google) estan exclosos al `.gitignore` i no s'han de pujar mai.
