# build-site

Placeholder for the SheetApp builder, served at https://build.extremedesigners.ca by GitHub Pages.

`CNAME` is `build.extremedesigners.ca`. `.nojekyll` is present so Pages serves the files as-is. `index.html` and `404.html` are the same coming-soon page for now (the 404 fallback will later serve `/app/<id>` deep links, the same way survey-site uses `404.html` for `/<guid>`).

DNS: a DNS-only Cloudflare CNAME `build.extremedesigners.ca` → `kdriedger.github.io`.

## Contents

Static production build of kdriedger/sheetapp `builder/` (branch builder-v1), built with `base: '/'`.
`index.html` is the builder; `404.html` (and `app.html`, `app/index.html`, `app/404.html`) is the published-app runtime, so `/app/<id>` deep links load through GitHub Pages' 404 fallback. `preview/{form,interview}/` are the Flutter web preview bundles.
Only the public Supabase URL + anon key (sheetapp-dev) are compiled in. No service-role or Gemini keys.
