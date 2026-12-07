---
layout: post
title: "OrbitScore Webを公開しました"
title_en: "OrbitScore Web is out"
date: 2026-12-08 00:00:00 +0900
categories: blog
bilingual: true
original_lang: ja
---

<div lang="ja" markdown="1">

なんかやってるうちにやりすぎた感は否めないのですが、OrbitScore のWeb版を公開しました。ブラウザで動くライブコーディング環境です。

[https://orbitscore.io](https://orbitscore.io)

まずはこちらのデモ動画で、実際の演奏の様子を見ていただけると嬉しいです。

<iframe width="560" height="315" src="https://www.youtube.com/embed/y1I7WA9UTNg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

OrbitScore は、多層的な時間構造を持つ音楽のためのドメイン固有言語（DSL）として研究・開発してきたライブコーディングツールです。そのWeb版が今回のリリースで、インストール不要で、ブラウザを開けばそのまま演奏できます。

## コードから五線譜が生まれる

ピッチはスケール度数で記述します。コードを書いて演奏すると、その内容が五線譜としてライブに生成されます。パート譜・総譜の表示のほか、LilyPond形式（.ly）やMusicXMLへの書き出しもできます。「コードで書く」と「譜面で読む」が、同じ演奏の中で行き来します。

## 拍子の異なるレイヤーを重ねる

各レイヤー（seq）には個別の拍子を持たせることができ、5/4と4/4のようなポリメーターが自然に書けます。ユークリッドリズムを生成する `euclid(5, 14)` のような関数や、11/8のサイクルも扱えます。各レイヤーの周期はビジュアライザがリングとしてライブに描くので、ずれていく周期の関係が目でも追えます。

## 演奏は止まらない

ループの差し替えは次のサイクルから反映され、残るレイヤーは位相を保ったまま走り続けます。サンプルを n 分割する `chop` によるチョップ、自分の音声ファイルの読み込み（ページへドロップするだけ）も可能です。ミュート中もグリッドは止まりません。

## ミキサーとエフェクトもコードで

ミキサーは send / aux のバス構成を持ち、出力先や送り量をコードで制御します。エフェクトはラックとして組み立てられ、リバーブ、ドライブ、コンプレッサー、フィルター、ディレイなどが標準で用意されています。さらに `def` を使うと、TypeScriptで独自のメソッドや関数を書くこともできます（この機能は experimental とされています）。

## 外の世界とつながる

ブリッジ機能「Orbs Bridge」を使うと、LLM（Claude）がMCP経由でエディタを操作できます。AIがコードを評価し、状態を読み、演奏に介入する、といったことが可能になります。また OSC over UDP で、照明や他のソフトウェアへ信号を送ることもできます。ブラウザの中の演奏環境が、そのまま外のシステムとつながります。

## 実験的なリリースです

すべての機能はまだ開発中で、仕様もこれから変わっていく可能性があります。マニュアルはエディタ右上の「Manual」から読めます（ [https://orbitscore.io/manual/](https://orbitscore.io/manual/) ）。まずは触ってみていただければと思います。

開発の支援先として Buy Me a Coffee を用意しています。 [https://www.buymeacoffee.com/sigcom](https://www.buymeacoffee.com/sigcom)

多彩なリズムが生まれますように！！
全てのビートメイカーに幸あれ！！

</div>

<div lang="en" markdown="1">

It kind of got out of hand while I was building it, I have to admit — but OrbitScore Web is out. A live coding environment that runs in your browser.

[https://orbitscore.io](https://orbitscore.io)

Please start with this demo video to see it in performance.

<iframe width="560" height="315" src="https://www.youtube.com/embed/y1I7WA9UTNg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

OrbitScore is a live coding tool I have been researching and developing as a domain-specific language (DSL) for music with multilayered temporal structures. This release brings it to the web: no installation, just open the browser and play.

## Notation, generated from code

Pitch is written as scale degrees. As you play, the code is rendered live as staff notation. Part scores and full scores can be displayed, and scores can also be exported as LilyPond (.ly) or MusicXML. Writing in code and reading in notation happen within the same performance.

## Layers in different meters

Each layer (seq) can carry its own meter, so polymeters such as 5/4 against 4/4 are written naturally. Euclidean rhythms are available through functions such as `euclid(5, 14)`, and cycles in 11/8 are equally possible. The visualizer draws each layer's period as a ring, live, so you can follow the drifting relationships between cycles with your eyes as well.

## The performance never stops

Replacing a loop takes effect from the next cycle, and the layers that stay keep their phase. Samples can be sliced with `chop`, which divides a sample into n parts, and you can load your own audio files simply by dropping them onto the page. The grid keeps running while muted, too.

## Mixer and effects, in code

The mixer has a send/aux bus structure, and outputs and send levels are controlled in code. Effects are assembled as racks, with reverb, drive, compressor, filter and delay among the standard set. With `def`, you can also write your own methods and functions in TypeScript (this feature is marked experimental).

## Connected to the outside

Through the bridge, Orbs Bridge, an LLM (Claude) can operate the editor via MCP — evaluating code, reading the state, and intervening in the performance. OSC over UDP can also be sent to lighting and other software. The performance environment inside the browser connects directly to systems outside it.

## An experimental release

Every feature is still in development, and the specification may change. The manual is available from "Manual" in the editor ( [https://orbitscore.io/manual/](https://orbitscore.io/manual/) ). Please give it a try.

Support is available via Buy Me a Coffee: [https://www.buymeacoffee.com/sigcom](https://www.buymeacoffee.com/sigcom)

May it give rise to rhythms of every kind!!
And the best of luck to every beatmaker out there!!

</div>
