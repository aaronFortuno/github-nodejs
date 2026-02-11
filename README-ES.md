### Publicar un proyecto que “usa Node.js” en GitHub Pages (compilación con GitHub Actions)

Esta guía sirve para el caso típico en el que:

* Tienes un proyecto hecho con herramientas tipo **Vite / React / TypeScript / Vue / Svelte / Astro**, etc.

* En local lo ejecutas con comandos del estilo `npm run dev`.

* En el repositorio hay **código fuente** (por ejemplo `src/`, ficheros `.ts`, `.tsx`, etc.).

* Al intentar publicarlo en **GitHub Pages** “tal cual”, la web no carga y la consola muestra errores (por ejemplo, 404 buscando `.tsx`, o assets que no aparecen).

La idea clave: **GitHub Pages sirve archivos estáticos** (HTML/CSS/JS ya “compilados”).\
En estos proyectos, **Node.js se usa para compilar** el proyecto, no para ejecutar un servidor backend en producción.

#### ¿Qué problema resuelve esta guía?

Si publicas el repo sin compilar, es habitual ver errores como:

* `GET https://tuusuario.github.io/index.tsx 404 (Not Found)`

* Rutas de assets incorrectas porque el sitio vive en `/NOMBRE-REPO/` y no en `/`

Esto ocurre porque:

1. El navegador **no puede ejecutar** `.ts`/`.tsx` directamente; necesita `.js` generado por el build.

2. GitHub Pages publica en una subruta: `https://tuusuario.github.io/NOMBRE-REPO/`. Si tu build asume `/`, se rompen las rutas.

La solución es:

1. Configurar el **base path** (cuando aplique, como en Vite).

2. Usar **GitHub Actions** para ejecutar `npm install` + `npm run build` y publicar la carpeta resultante (normalmente `dist/` o `build/`).

### Checklist rápido (para novatos)

* Tu repositorio debe tener un `package.json`.

* Debe existir un script `build` (por ejemplo `vite build`).

* Debe existir un script `dev` (opcional, para desarrollo).

* Debes saber cuál es la carpeta de salida:

  * Vite: `dist/`

  * Create React App: `build/`

  * Otros: depende del framework

### Paso 1) Asegurar que el build funciona

En `package.json`, debería haber algo parecido a:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

Si tu proyecto no es Vite, el comando `build` será otro (por ejemplo, `react-scripts build`, `next build && next export`, etc.).

### Paso 2) Configurar la ruta base (caso Vite)

GitHub Pages sirve tu web desde:

* `https://TUUSUARIO.github.io/NOMBRE-REPO/`

Para que las rutas de scripts y assets se generen bien, en **Vite** hay que configurar `base`.

En `vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/NOMBRE-REPO/',
})
```

Notas:

* Respeta **mayúsculas/minúsculas**: si el repo es `MiProyecto`, pon `base: '/MiProyecto/'`.

* Si cambias el nombre del repo, tendrás que actualizar este valor.

\[Captura: fichero `vite.config.ts` con la propiedad `base` añadida\]

### Paso 3) Activar GitHub Pages con GitHub Actions

En tu repositorio, ve a:

* **Settings → Pages**

* En **Build and deployment → Source**, selecciona **GitHub Actions**

\[Captura: Settings → Pages → Source = GitHub Actions\]

Esto le dice a GitHub que no publique desde una rama “a pelo”, sino desde el resultado de una acción.

### Paso 4) Crear el workflow de despliegue

Crea este archivo en tu repo:

* `.github/workflows/deploy.yml`

Contenido recomendado (robusto incluso si NO tienes `package-lock.json`):

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ "main" ]  # cambia a "master" si tu rama principal se llama así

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
          # Nota: NO activamos cache para no depender de lockfile

      - name: Install dependencies
        run: npm install

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          # Vite genera en dist; si tu proyecto usa otra carpeta, cámbiala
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

Puntos importantes:

* Si tu rama principal no es `main`, cambia `branches: ["main"]` por tu rama real.

* Si tu build sale a otra carpeta (por ejemplo `build/`), cambia `path: ./dist`.

\[Captura: árbol de archivos mostrando `.github/workflows/deploy.yml`\]

### Paso 5) Confirmar que la acción se ejecuta bien

1. Haz commit y push del workflow.

2. Ve a la pestaña **Actions** del repo.

3. Entra en el último run y comprueba que:

* `npm install` termina OK

* `npm run build` termina OK

* “Deploy to GitHub Pages” termina OK

\[Captura: pestaña Actions con el workflow en verde\]

Cuando acabe, tu web debería estar disponible en:

* `https://TUUSUARIO.github.io/NOMBRE-REPO/`

### Errores típicos y cómo identificarlos

#### A) 404 buscando `.tsx` o `.ts`

Ejemplo:

* `GET https://tuusuario.github.io/index.tsx 404`

Causa:

* Estás intentando servir el **código fuente** sin compilar.

Solución:

* Asegúrate de que GitHub Pages está en modo **GitHub Actions** y que el workflow publica `dist/` (o la carpeta correcta).

#### B) La página carga “en blanco” o faltan assets

Causa típica (en Vite):

* Falta `base: '/NOMBRE-REPO/'`.

Solución:

* Configura `base` en `vite.config.ts` y vuelve a hacer push para redeploy.

#### C) Error sobre lockfile (`package-lock.json`)

Mensaje típico:

* “Dependencies lock file is not found …”

Qué significa:

* Algunas configuraciones intentan cachear dependencias y requieren un lockfile.

Solución (la que usamos aquí):

* Quitar el cache en `setup-node` para no depender de lockfile.

Alternativa (opcional, si trabajas con Node local):

* Ejecutar `npm install` para generar `package-lock.json` y subirlo al repo.

### Buenas prácticas recomendadas

* Mantén un `build` reproducible: si puedes, añade lockfile (`package-lock.json` o `yarn.lock`) para mayor consistencia.

* No publiques secretos (API keys) en el frontend: si algo debe ser privado, necesita backend o funciones serverless.

* Si cambias el nombre del repo, revisa `base` (Vite) y vuelve a desplegar.

### Qué NO hace esta guía

* No crea un backend Node (Express/Fastify) para producción.

  * Si tu app realmente necesita backend, GitHub Pages no es el hosting adecuado.

  * En ese caso, considera Render/Railway/Fly.io para el backend y Pages/Netlify/Vercel para el frontend.

### Plantilla rápida para compartir con compañeros

1. Confirmar que el proyecto tiene `npm run build`.

2. Si es Vite: poner `base: '/NOMBRE-REPO/'`.

3. Activar **Settings → Pages → Source: GitHub Actions**.

4. Añadir `.github/workflows/deploy.yml` (workflow arriba).

5. Push y revisar **Actions**.

6. Abrir `https://TUUSUARIO.github.io/NOMBRE-REPO/`.
