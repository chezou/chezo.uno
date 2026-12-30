---
title: Switching My Hugo Theme from HugoBlox to Blowfish
summary: ''
date: 2026-12-30 16:00:00-07:00
lastmod: ''
categories: []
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

This site ran on HugoBlox (f.k.a. Wowchemy and Hugo Academic) for years. But its author seems to have gone quiet on GitHub since May, so I finally bit the bullet and switched to another theme, [Blowfish](https://blowfish.page/).

HugoBlox kept renaming its modules, and every year or two it dropped a big breaking change. I'd end up spending every December on upgrades, like my own little [Ise Shrine](https://en.wikipedia.org/wiki/Ise_Shrine), which gets torn down and rebuilt every 20 years. I got tired of it. Blowfish is actively developed and doesn't look too bloated, so I went with that.

I did the whole thing from my iPad and let Claude Code do the work. Apart from a few gotchas, it went pretty smoothly.

- Blowfish doesn't set any Japanese fonts by default, so I added them in CSS: [https://github.com/chezou/chezo.uno/pull/170](https://github.com/chezou/chezo.uno/pull/170)
    - Google Fonts dragged my PageSpeed Insights score down to around 73, so I dropped Noto Sans JP
- Japanese line breaks: [https://github.com/chezou/chezo.uno/pull/177](https://github.com/chezou/chezo.uno/pull/177)
    - Japanese doesn't put spaces between words, so browsers will happily break a line in the middle of one. With `auto-phrase`, they break between phrases instead, so 自宅で ("at home") doesn't get split into 自 / 宅で
    - As of December 2026, only Chrome and Edge support it. Safari has it in Technology Preview on macOS, but not on iOS, and Firefox doesn't have it yet
    - Other browsers just break lines the way they always have, so there's no downside to adding it
    - I also suggested it to Blowfish: [https://github.com/nunocoracao/blowfish/discussions/3251](https://github.com/nunocoracao/blowfish/discussions/3251)
- Blowfish moves fast. It had a major release around the middle of this year, and Claude missed it, so I had to do a second migration (I'm on v3 now)
- A major Sveltia CMS update had broken my config, so I fixed that while I was at it: [https://github.com/chezou/chezo.uno/pull/163](https://github.com/chezou/chezo.uno/pull/163)
    - I used to set a different slug length for each language, and I can't do that anymore, which is annoying
- I added a Japanese home page, kind of on a whim, after noticing that my own site didn't come up when I searched for my name in Japanese
- Cloudflare no longer lets you set environment variables for previews in the dashboard, so I [moved them to wrangler.toml](https://github.com/chezou/chezo.uno/pull/167/changes#diff-b1b9719b6eae4103d520f1e902420f5073b5e18a5a47aa73feed71a037557c98)

I tried to stick with what Blowfish gives you and keep custom partials to a minimum.

The upside: I got a 100 on mobile in PageSpeed Insights for the first time in ages, and builds went from about 1.5 minutes to about 1. A lot of Sveltia CMS users seem to be building static sites in plain JavaScript, but I'm sticking with Hugo for now.

## CSS for Japanese text

Here's all the CSS I added for Japanese. If you're running a Japanese site on Blowfish, you can drop it into `assets/css/custom.css`.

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
