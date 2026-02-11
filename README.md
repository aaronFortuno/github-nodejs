### Publicar un projecte que “utilitza Node.js” a GitHub Pages (compilació amb GitHub Actions)

Aquesta guia serveix per al cas típic en què:

* Tens un projecte fet amb eines tipus **Vite / React / TypeScript / Vue / Svelte / Astro**, etc.

* En local l'executes amb comandes de l'estil `npm run dev`.

* Al repositori hi ha **codi font** (per exemple `src/`, fitxers `.ts`, `.tsx`, etc.).

* En intentar publicar-lo a **GitHub Pages** “tal qual”, el web no carrega i la consola mostra errors (per exemple, 404 buscant `.tsx`, o assets que no apareixen).

La idea clau: **GitHub Pages serveix fitxers estàtics** (HTML/CSS/JS ja “compilats”).\
En aquests projectes, **Node.js s'utilitza per compilar** el projecte, no per executar un servidor backend en producció.

#### Quin problema resol aquesta guia?

Si publiques el repo sense compilar, és habitual veure errors com:

* `GET https://elteuusuari.github.io/index.tsx 404 (Not Found)`

* Rutes d'assets incorrectes perquè el lloc viu a `/NOM-REPO/` i no a `/`

Això passa perquè:

1. El navegador **no pot executar** `.ts`/`.tsx` directament; necessita el `.js` generat pel build.

2. GitHub Pages publica en una subruta: `https://elteuusuari.github.io/NOM-REPO/`. Si el teu build assumeix `/`, es trenquen les rutes.

La solució és:

1. Configurar el **base path** (quan s'apliqui, com a Vite).

2. Utilitzar **GitHub Actions** per executar `npm install` + `npm run build` i publicar la carpeta resultant (normalment `dist/` o `build/`).

### Checklist ràpid (per a novells)

* El teu repositori ha de tenir un `package.json`.

* Ha d'existir un script `build` (per exemple `vite build`).

* Ha d'existir un script `dev` (opcional, per a desenvolupament).

* Has de saber quina és la carpeta de sortida:

  * Vite: `dist/`

  * Create React App: `build/`

  * Altres: depèn del framework

### Pas 1) Assegurar que el build funciona

Al `package.json`, hi hauria d'haver alguna cosa semblant a:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

Si el teu projecte no és Vite, la comanda `build` serà una altra (per exemple, `react-scripts build`, `next build && next export`, etc.).

### Pas 2) Configurar la ruta base (cas Vite)

GitHub Pages serveix el teu web des de:

* `https://ELTEUUSUARI.github.io/NOM-REPO/`

Perquè les rutes de scripts i assets es generin bé, a **Vite** cal configurar `base`.

A `vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/NOM-REPO/',
})
```

Notes:

* Respecta **majúscules/minúscules**: si el repo és `ElMeuProjecte`, posa `base: '/ElMeuProjecte/'`.

* Si canvies el nom del repo, hauràs d'actualitzar aquest valor.

\[Captura: fitxer `vite.config.ts` amb la propietat `base` afegida\]

### Pas 3) Activar GitHub Pages amb GitHub Actions

Al teu repositori, ves a:

* **Settings → Pages**

* A **Build and deployment → Source**, selecciona **GitHub Actions**

\[Captura: Settings → Pages → Source = GitHub Actions\]

Això li diu a GitHub que no publiqui des d'una branca “directament”, sinó des del resultat d'una acció.

### Pas 4) Crear el workflow de desplegament

Crea aquest fitxer al teu repo:

* `.github/workflows/deploy.yml`

Contingut recomanat (robust fins i tot si NO tens `package-lock.json`):

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ "main" ]  # canvia a "master" si la teva branca principal es diu així

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          # Nota: NO activem cache per no dependre de lockfile

      - name: Install dependencies
        run: npm install

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          # Vite genera a dist; si el teu projecte usa una altra carpeta, canvia-la
          path: ./dist

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Punts importants:

* Si la teva branca principal no és `main`, canvia `branches: ["main"]` per la teva branca real.

* Si el teu build surt a una altra carpeta (per exemple `build/`), canvia `path: ./dist`.

\[Captura: arbre de fitxers mostrant `.github/workflows/deploy.yml`\]

### Pas 5) Confirmar que l'acció s'executa bé

1. Fes commit i push del workflow.

2. Ves a la pestanya **Actions** del repo.

3. Entra a l'últim run i comprova que:

* `npm install` acaba OK

* `npm run build` acaba OK

* “Deploy to GitHub Pages” acaba OK

\[Captura: pestanya Actions amb el workflow en verd\]

Quan acabi, el teu web hauria d'estar disponible a:

* `https://ELTEUUSUARI.github.io/NOM-REPO/`

### Errors típics i com identificar-los

#### A) 404 buscant `.tsx` o `.ts`

Exemple:

* `GET https://elteuusuari.github.io/index.tsx 404`

Causa:

* Estàs intentant servir el **codi font** sense compilar.

Solució:

* Assegura't que GitHub Pages està en mode **GitHub Actions** i que el workflow publica `dist/` (o la carpeta correcta).

#### B) La pàgina carrega “en blanc” o falten assets

Causa típica (a Vite):

* Falta `base: '/NOM-REPO/'`.

Solució:

* Configura `base` a `vite.config.ts` i torna a fer push per fer el redeploy.

#### C) Error sobre lockfile (`package-lock.json`)

Missatge típic:

* “Dependencies lock file is not found …”

Què significa:

* Algunes configuracions intenten desar en memòria cau (cache) les dependències i requereixen un lockfile.

Solució (la que hem fet servir aquí):

* Treure el cache a `setup-node` per no dependre de lockfile.

Alternativa (opcional, si treballes amb Node local):

* Executar `npm install` per generar el `package-lock.json` i pujar-lo al repo.

### Bones pràctiques recomanades

* Mantén un `build` reproduïble: si pots, afegeix lockfile (`package-lock.json` o `yarn.lock`) per a més consistència.

* No publiques secrets (API keys) al frontend: si alguna cosa ha de ser privada, necessita backend o funcions serverless.

* Si canvies el nom del repo, revisa `base` (Vite) i torna a desplegar.

### Què NO fa aquesta guia

* No crea un backend Node (Express/Fastify) per a producció.

  * Si la teva app realment necessita backend, GitHub Pages no és el lloc adequat.

  * En aquest cas, considera Render/Railway/Fly.io per al backend i Pages/Netlify/Vercel per al frontend.

### Plantilla ràpida per compartir amb companys

1. Confirmar que el projecte té `npm run build`.

2. Si és Vite: posar `base: '/NOM-REPO/'`.

3. Activar **Settings → Pages → Source: GitHub Actions**.

4. Afegir `.github/workflows/deploy.yml` (workflow a dalt).

5. Push i revisar **Actions**.

6. Obrir `https://ELTEUUSUARI.github.io/NOM-REPO/`.
