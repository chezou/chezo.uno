---
title: HugoBloxからBlowfishにテーマを変えた
summary: ''
date: 2026-12-12 20:04:00-07:00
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
  - /post/2025-08-24-pages-cms/
  - /post/2026-03-19-pages-cmsからsveltia-cmsに移行した/
  - /post/2022-12-16-bump-wowchemy-v570/
---

このサイトで使っているHugoのテーマにHugoBlox（旧Wowchemy、Hugo Academic）を長年使っていたのだが、今年の5月から作者がGitHub上で消息が途絶えたように見えるため、一念発起して[Blowfish](https://blowfish.page/)という別のテーマへ移行した。

HugoBloxはモジュール名はコロコロ変わるし、braking changeが1,2年に一回ドンと来て毎年年末に式年遷宮よろしくアップデート祭りをしていたのがしんどかったので、現在でもactiveで余計なものがそこまでゴテゴテ着いてなさそうなBlowfishに移行することにした。

とはいっても、作業はiPadからClaude Codeにおまかせしたので、いくつかの罠を除いて大きな問題はなかった。

- 日本語フォントがデフォルトで指定されていないので、CSSで指定した [https://github.com/chezou/chezo.uno/pull/170](https://github.com/chezou/chezo.uno/pull/170)
    - Google Fontsを使うと、PageSpeed Insightsで73くらいまで落ちたのでNoto Sans JPを辞めた
- 活動がアクティブなため、今年の中頃でメジャーバージョンアップしていたのをClaudeが見逃して、マイグレーションを追加でする羽目になった（今は3系）
- Sveltia CMSのメジャーバージョンアップで設定が非互換になったのをついでに直した [https://github.com/chezou/chezo.uno/pull/163](https://github.com/chezou/chezo.uno/pull/163)
    - 言語ごとのslugの長さを調整していたのだが、それができなくなったのが困った
- なんとなく、日本語トップページを追加した（日本語の名前で自分のサイトが引っかからないのに気づいた）
- Cloudflareのpreview環境の環境変数がwebの管理画面で設定できなくなったので、 [wrangler.toml で指定するようにした](https://github.com/chezou/chezo.uno/pull/167/changes#diff-b1b9719b6eae4103d520f1e902420f5073b5e18a5a47aa73feed71a037557c98) 

基本はBlowfishの仕組みに乗って、出来る限り独自のpartialsなどは減らしたつもり。

良くなったのは、PageSpeed Insightsで久しぶりのmobile 100が出たのと、ビルドが1.5分から1分くらいに短くなったこと。Sveltia CMSのユーザー見てると素のJavascriptで静的サイト作ってる人が多いらしいけど、しばらくはHugoでこのまま行こうと思う。
