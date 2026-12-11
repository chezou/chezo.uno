# chezo.uno

Personal site and blog of Aki Ariga, built with [Hugo](https://gohugo.io/) and
the [Blowfish](https://blowfish.page/) theme (imported as a Hugo module).

## Layout

- `content/blog/` — English posts (`/blog/...`)
- `content/post/` — Japanese posts (`/post/...`)
- `content/_index.md` — English landing page `/`, rendered by `layouts/index.html`
- `content/ja/_index.md` — Japanese landing page `/ja/`, rendered by `layouts/ja/list.html`
- `content/publication/`, `content/events/`, `content/project/` — books, talks, OSS
- `static/admin/` — Sveltia CMS

The site is a single Hugo language on purpose: English and Japanese posts are
not translations of each other. `<html lang>` comes from the `content_lang`
cascade in `config/_default/hugo.yaml`.

## Build

Requires Hugo **extended** within Blowfish's supported range (0.158.0–0.165.0
for Blowfish v2.106.0) and Go (for Hugo modules).

```sh
hugo server            # local preview
hugo --gc --minify     # production build into public/
```

Search is Blowfish's built-in Fuse.js search over `public/index.json`; no
Pagefind step is needed. `_redirects` and `_headers` for Cloudflare Pages are
generated from `layouts/index.redirects` and `layouts/index.headers`.

## Front matter

Feature images are page-bundle files named `feature.*`, or set with
`featureimage`. Other keys used by this site: `featureimagecaption`, `alt`,
`showHero`, `heroStyle`, `subtitle`, `recommendations` (written by prelims-cli).
