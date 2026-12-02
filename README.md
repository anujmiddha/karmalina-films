# karmaLINA Films

karmaLINA Films is a boutique production, film finance, and strategic marketing house working across narrative film, documentary, and emerging formats. The studio champions underrepresented voices and stories of human impact, resilience, and transformation.

The website introduces the studio and the people behind its films. Visitors can explore featured productions, read project synopses and team biographies, discover festival recognition, and get in touch with the studio.

Cinematic imagery and video bring the film slate to life, with responsive layouts for desktop, tablet, and mobile, plus light and dark viewing themes.

[Visit karmaLINA Films](https://karmalinafilms.com/)

## Local development

Requirements: Node.js with npm and Python 3. The project has no npm dependencies to install.

```sh
npm run dev
```

Open http://127.0.0.1:4173/ to preview the site. Refresh the browser after editing files; the preview server does not provide automatic reloads.

## Build

```sh
npm run build
```

The build validates JavaScript syntax and referenced image, font, and video files, then copies the static site into `dist/`. This includes `index.html`, `app.js`, `images/`, `fonts/`, `media/`, `.nojekyll`, and `CNAME`. The generated `dist/` directory is ignored by Git.

## Deployment

Production is hosted on GitHub Pages at https://karmalinafilms.com/.

The repository's **Settings → Pages** configuration uses **Deploy from a branch**, with **main** and **/ (root)** as the publishing source. GitHub Pages serves the committed static files directly; it does not run `npm run build` or deploy `dist/`. The `.nojekyll` file disables Jekyll processing, and `CNAME` preserves the custom domain.

To publish an update:

1. Sync the latest `main` branch and make the changes.
2. Run `npm run dev` to preview and `npm run build` to validate the site.
3. Commit the changed source files and assets, then push to `main`.
4. Wait for the Pages deployment to complete in GitHub's **Actions** tab, then verify the production site.

Preserve `CNAME` and `.nojekyll` when publishing. HTTPS is managed through the repository's **Settings → Pages → Enforce HTTPS** setting.
