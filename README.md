# instaladores-app-builder

Builder **público** del iOS de la app **inBuilt** (`indawsodoo/instaladores_app`, Flutter).

Este repo **no contiene el código**. Existe solo para aprovechar los **runners macOS gratis de GitHub**
(disponibles únicamente en repos públicos). El workflow se trae el commit del repo privado, compila en un
runner macOS y lo sube a **TestFlight**. Mismo modelo que el builder público de `dynwork-desktop`.

## Cómo se dispara

- **A mano:** Actions → *iOS TestFlight (builder)* → *Run workflow*, indicando `ref` (rama/tag del privado) y,
  opcionalmente, `sha` y `build_number`.
- **Automático:** el repo privado hace `repository_dispatch` (tipo `ios-testflight`) **al crear un tag de release**,
  nunca en cada commit/PR.

El código se trae con `git init` + `git fetch` del sha/ref, mandando el token como cabecera
`Authorization: Basic` **enmascarada** (nunca en la URL ni en `.git/config`).

## Configuración necesaria (una vez)

Crear el environment **`release`** y cargar en él estos secrets:

| Secret | Qué es |
|---|---|
| `SOURCE_READ_TOKEN` | PAT de **solo lectura** (`contents:read`) sobre `indawsodoo/instaladores_app` |
| `ASC_KEY_P8_BASE64` | API key `.p8` de App Store Connect (dynwork-testflight, RG46D4AWND) en base64 |
| `ASC_KEY_ID` | `RG46D4AWND` |
| `ASC_ISSUER_ID` | Issuer ID del equipo |
| `ASC_APP_ID` | Apple ID numérico de la app inBuilt (`6479605354`) |
| `IOS_DIST_CERT_P12_BASE64` | `.p12` "Apple Distribution identity INDAWS (9U2YABY5RU)" en base64 |
| `IOS_DIST_CERT_PASSWORD` | password del `.p12` |
| `DOTENV_BASE64` | el `.env` de la app (ODOO_URL/DB/USER/PASS) en base64 |

Se recomienda proteger el environment `release` (revisores obligatorios) por ser repo público.
