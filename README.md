# chezo.uno

Personal site and blog of Aki Ariga, built with [Hugo](https://gohugo.io/) and
the [Blowfish](https://blowfish.page/) theme (imported as a Hugo module).

## Layout

- `content/blog/` — English posts (`/blog/...`)
- `content/post/` — Japanese posts (`/post/...`)
- `content/_index.md` — English landing page `/` (Blowfish stock `profile` home layout; latest posts and books are `list` shortcodes in the body)
- `content/ja/_index.md` — Japanese landing page `/ja/` (the Japanese language's home page, same layout as `/`)
- `content/publication/`, `content/events/` — books, talks; OSS projects are listed in `data/projects.yaml` (shown on /projects/)
- `static/admin/` — Sveltia CMS

The site has two Hugo languages, English and Japanese, but posts are not
translations of each other. `config/_default/module.yaml` assigns
`content/post` and `content/ja` to Japanese and the rest to English, and the
cascade in `config/_default/hugo.yaml` keeps Japanese posts at `/post/…`.

## Build

Requires Hugo **extended** 0.170.0 or newer (Blowfish v3.16.0 needs 0.169.0 or
newer and no longer sets a maximum) and Go (for Hugo modules).

When bumping Hugo, change `mise.toml` and both `HUGO_VERSION` entries in
`wrangler.toml` together. Cloudflare Pages reads its build variables from
`wrangler.toml` (not the dashboard), so a pull request builds its preview with
the version it sets. A retried deployment keeps the variables it was first
built with; push a new commit instead.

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
`showHero`, `heroStyle`, `recommendations` (written by prelims-cli). For a
subtitle, start the body with Blowfish's `{{< lead >}}…{{< /lead >}}` shortcode.
