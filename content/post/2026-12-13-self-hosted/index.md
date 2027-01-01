---
title: 'self-hosted元年: 自宅でホストしているアプリケーション'
summary: ''
date: 2026-12-13 17:43:00-07:00
lastmod: ''
categories: []
tags:
  - self-hosted
aliases: []
draft: false
featured: false
featureimage: pexels-maarten-ceulemans-36564990.jpg
featureimagecaption: '[Photo by Maarten Ceulemans on Pexels](https://www.pexels.com/ja-jp/photo/36564990/)'
alt: ''
showHero: true
heroStyle: big
recommendations:
  - /post/2009-11-11-nas-navigator2wowindows7-64bit-dedong-kasufang-fa/
  - /post/2017-08-26_python------------------dc8d8f2fe989/
  - /post/2011-03-03-dropboxgahtmlgong-kai-wojian-dan-nisuru-at-acappella-eventguan-lian-matomesaitozuo-cheng-sitemita/
---

今年、ひょんなことからRaspberry Pi 5を手に入れたこともあり、自宅内のNASに加えて色々とPi 5でhostし始めたのが案外良いので備忘録も兼ねて今入れているものを書き連ねようと思う。

## 前提とハードウェア

- Raspberry Pi 5 （USBで外付けSSDをつけてboot）
- Synology DS720+

基本的にTailscaleを使ってアクセスするか、Cloudflare Accessを使って家族からしか外ではアクセスできないようにしている。SynologyのDSMでは、DDNSとリバースプロキシの設定ができるのでお手軽である。

また、基本的に使っているstackをMuseに教えて毎朝脆弱性情報を届けてもらうようにしている。

## 動画

[Jellyfin](https://jellyfin.org/)をNASに入れて運用している。Jellyfinは例によってファイル名やフォルダ構造に強く依存するタイプのソフトウェアなので、動画のフォルダ構成をClaudeに整理してもらうことで管理しやすくした。

フォルダをちゃんと管理することで、子どもに見せるライブラリと大人向けのライブラリをアカウントごとに選べるようにしている。

クライアントはAndroidTVとiOSの公式アプリを使っているが、そこまで大きな問題を感じてはいない。

### 本

本については[Kavita](https://www.kavitareader.com/)をNASに入れてOPDSサーバーとして配信、クライアントサイドは[Komic](https://pruizlezcano.github.io/komic/)を使っている。

日本からカナダに引っ越す前にBookscanで多くの本をあらかたスキャンしてしまったので、NASにはスキャンされた本や漫画が詰まっている。が、SMBアクセスだと本がどこにあるかわからないので、Bookscanアプリの用に本棚っぽく見られるようにしたいと思っていた。

KavitaはPDFやEPUB、CBZなんかを配信できるのでいれていたが、クライアントがComicShareはダウンロードが出来ないなどなんとも微妙だなとなってあまり活用できていなかった。KavitaもJellyfin同様、フォルダ構造を強いるタイプの癖が強いソフトウェアなので、全面的に導入するハードルが高く悩んでいた。

MuseやClaudeと議論していった中で、Claudeにhard linkを作成するPython scriptを書いてもらいNASにsshしてkavita用のフォルダを作ることに成功した。これでフォルダごとに大人向けのライブラリと子ども用のライブラリを分けることができた。ついでに、オライリーなどで買った技術書も一緒に配信できるようになった。

また、クライアントもKomicを入れることでOPDSからライブラリを一覧することもでき、NASで死蔵しかけていた本が読みやすくなった。なお、有料版のKomic+にはいらないと進捗同期とダウンロードが出来ないのだが、lifetimeプランがCA$30で買えるので買うつもり。無料版もそこそこ使えて、サブスクも$1/moなので試しに有料版をテストもしやすい。

## 音楽

サブスク型のサービスで色々と聞けるようにはなったが、ロスレス配信してるサービスも限られてるしと思ってSynologyのDLNAサーバとJellyfinで音楽を聞けるようにしている。

最近は、[reTone](https://retone.iidapiano.store/)なんかで古いAndroidを音楽プレーヤーにできるので、DLNAで聞くのにはうってつけである。JellyfinのiOSクライアントは[Manet](https://tilosoftware.io/manet/)もたまに使っている。

## 写真

写真はSynology Photosを使っている。もともと、Google Photosが動画を勝手にバックアップして容量をガンガン食っていくスタイルだったのに嫌気がさしてSynology Photosにバックアップするようになったのがきっかけだが、ビューアーとしてもまあまあかなと思っている。

## チャット

ご家庭内チャットとしてLLMを使うのには、[Open WebUI](https://openwebui.com/)をOpenCodeと組み合わせて使っている。Anthropicが18歳未満の子どもが使えないというのを知って、どうしたものかと考えた末たどり着いた。OpenCodeは新し目のモデルが割と早くに対応するのでオープンウェイトの感覚もわかって良い。

Open WebUIにはskillを共有したりMCP toolも設定しておけるので、GoogleのMCPサーバーにも対応した。Google Cloudアカウント必要なのはすごい微妙だけど...。

なお、Tailscaleは子どもの学校WiFiから弾かれると文句を言われたため、急遽Cloudflare Acessを通してアクセスするようにした。Passkeyのみで入れるので悪くない。

## その他細かいもの

- [AdGuard Home](https://adguard.com/en/adguard-home/overview.html): コンプレックス広告がアプリに出てくるのに嫌気がさして導入した
- [Homebridge](https://homebridge.io/): IoT製品のモニタリング。Apple Homeで色々と見たり操作してりできるように
- [Cockpit](https://cockpit-project.org/): Raspberry Pi上のapt管理のパッケージの更新や、Docker image更新なんかに使っている
- [AirConnect](https://github.com/philippe44/AirConnect/): CastしかできないGoogleデバイスにAirplayで飛ばすため
