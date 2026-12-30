---
title: Switching My Hugo Theme from HugoBlox to Blowfish
summary: ''
date: 2026-12-30 15:00:00-08:00
lastmod: ''
categories:
  - blog
tags:
  - blog
aliases: []
draft: false
featured: false
featureimage: pexels-magda-ehlers-12788237.jpg
featureimagecaption: '[Photo by Magda Ehlers on Pexels](https://www.pexels.com/ja-jp/photo/12788237/)'
alt: Blowfish
showHero: true
heroStyle: background
recommendations:
  - /blog/2025-08-24-configured-pages-cms/
  - /blog/2024-02-02-migrated-from-netlify-to-cloudflare-pages/
  - /blog/2026-03-19-migrated-from-pages-cms-to-sveltia-cms/
---

_This is an English version of [my Japanese post](https://chezo.uno/post/2026-12-12-migrate-from-hugoblox-to-blowfish/)._

This site had been running on HugoBlox (formerly Wowchemy, and Hugo Academic before that) for years. But its author seems to have gone quiet on GitHub since this May, so I finally took the plunge and moved to another theme, [Blowfish](https://blowfish.page/).

HugoBlox kept changing its module name, and a big breaking change landed every year or two. Every year-end turned into an upgrade festival, a bit like [Ise Shrine being rebuilt every 20 years](https://en.wikipedia.org/wiki/Ise_Shrine), only far more often. I was tired of it. Blowfish is actively developed and doesn't seem to come with too many extras, so I went with it.

That said, I left the actual work to Claude Code, from my iPad, and apart from a few traps there were no major problems.

- Blowfish doesn't specify any Japanese fonts by default, so I set them in CSS: [https://github.com/chezou/chezo.uno/pull/170](https://github.com/chezou/chezo.uno/pull/170)
    - With Google Fonts, the PageSpeed Insights score dropped to around 73, so I gave up on Noto Sans JP
- Japanese line breaks: [https://github.com/chezou/chezo.uno/pull/177](https://github.com/chezou/chezo.uno/pull/177)
    - Japanese has no spaces between words, so by default a browser can break a line in the middle of one. With `auto-phrase`, lines break between phrases instead: 自宅で ("at home") stays together rather than being split into 自 / 宅で
    - As of December 2026, only Chrome and Edge support it. Safari on macOS has it in Technology Preview, while Safari on iOS and Firefox don't support it yet
    - Unsupported browsers just break lines as they always have, so there's no harm in adding it
    - I also proposed it to Blowfish itself: [https://github.com/nunocoracao/blowfish/discussions/3251](https://github.com/nunocoracao/blowfish/discussions/3251)
- Blowfish is so active that it had a major version bump around the middle of this year. Claude missed it, so I had to do another migration on top (the site is on v3 now)
- A major version upgrade of Sveltia CMS had made my config incompatible, so I fixed that along the way: [https://github.com/chezou/chezo.uno/pull/163](https://github.com/chezou/chezo.uno/pull/163)
    - I had been using a different slug length for each language, and losing that was a pain
- I added a Japanese landing page, more or less on a whim, after noticing that searching for my name in Japanese didn't bring up my own site
- Environment variables for Cloudflare's preview environment can no longer be set from the web dashboard, so I [moved them to wrangler.toml](https://github.com/chezou/chezo.uno/pull/167/changes#diff-b1b9719b6eae4103d520f1e902420f5073b5e18a5a47aa73feed71a037557c98)

I tried to stick to what Blowfish provides and keep custom partials to a minimum.

On the plus side, I got a mobile score of 100 on PageSpeed Insights for the first time in a long while, and the build went from about 1.5 minutes to about 1. Judging from Sveltia CMS users, a lot of people seem to build static sites with plain JavaScript these days, but I plan to stay with Hugo for a while.

## CSS for Japanese text

Here is all the CSS I added for displaying Japanese. If you're building a site with Japanese content on Blowfish, it should be a good starting point for `assets/css/custom.css`.

```css
/* Keep punctuation, closing brackets and small kana off the start of a line */
body {
  line-break: strict;
}

/* Break lines between phrases, not in the middle of a word */
:lang(ja) {
  word-break: auto-phrase;
}

/* Blowfish only specifies Latin fonts, so add Japanese ones after them */
:root:lang(ja) {
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, "Hiragino Sans",
    "Hiragino Kaku Gothic ProN", "BIZ UDPGothic", "Yu Gothic Medium",
    "Yu Gothic", Meiryo, "Noto Sans CJK JP", sans-serif, "Apple Color Emoji",
    "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
}

/* Tighten the space around brackets and punctuation in headings */
:lang(ja) :is(h1, h2, h3, h4, h5, h6) {
  font-feature-settings: "palt" 1;
}
```
