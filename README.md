# 書譜

孫過庭　唐　草書（中国）

この作品の、パブリックドメインの画像を集めたものです。書のお手本として見たり、臨書や研究に使ったりできます。

## 画像

| ファイル | 説明 | 作者・所蔵 | 権利 | 出典 |
|---|---|---|---|---|
| [images/01.jpg](images/01.jpg) |  | Sun Guoting | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Calligraphy_by_Sun_Guoting_-_Img3_large.jpg) |
| [images/02.jpg](images/02.jpg) | Chinese characters - draft script Draft script is a style more freely and quickly to write but not easy to understand. I | Sun Guoting | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:CaoshuShupu.jpg) |
| [images/03.jpg](images/03.jpg) | Detail of The Treatise on Calligraphy | Sun Guoting | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Treatise_On_Calligraphy.jpg) |
| [images/04.jpg](images/04.jpg) | ​孫過庭（西元七世紀），字虔禮，浙江富陽人（書譜中自稱吳郡人）。〈書譜序〉在短短三千字的文內，品評古代書法家的優劣，討論書法的技巧與經驗，並總結從六朝到唐代以來的書法理論。 本文不僅是寶貴的早期書法理論史料，本身更是一件優美的書法作品。孫過 | 國立故宮博物院 | CC0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E5%94%90%E5%AD%AB%E9%81%8E%E5%BA%AD%E6%9B%B8%E8%AD%9C_%E5%8D%B7.jpg) |
| [images/05.jpg](images/05.jpg) | ​唐孫過庭書譜 卷 | Chojacky895 | CC0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E5%94%90%E5%AD%AB%E9%81%8E%E5%BA%AD%E6%9B%B8%E8%AD%9C_%E5%8D%B7.png) |
| [images/06.jpg](images/06.jpg) | ​明宋克抄录孙过庭《书谱》。 | Ke Song | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E6%98%8E_%E5%AE%8B%E5%85%8B_%E7%AB%A0%E8%8D%89%E3%80%8A%E5%AD%99%E8%BF%87%E5%BA%AD%E4%B9%A6%E8%B0%B1%E5%86%8C%E3%80%8B.jpg) |

- `images/` は元の画像の解像度のままです。台・色見本・定規の写った撮影は作品の部分を切り抜き、meta.json の rect に元の画像のどこかを書いています。`thumbs/` は幅 500px のサムネイルです。

## 複製本 (国立国会図書館デジタルコレクション)

戦前などに出た複製本のうち、この作品の面です (表紙・奥付・解説や、同じ本に入っているほかの作品の面は入れていません)。画像は、コマから作品の部分を切り抜いて、向きを立てたものです。meta.json の rect は、元のコマ (原寸) のどこを切り抜いたか、rotate は切り抜いたあとに回した向き (時計回りの度数) です。

| フォルダ | 本 | 刊行年 | コマ数 | 出典 |
|---|---|---|---|---|
| [ndl/852617/](ndl/852617/) | 書譜 | 1909 | 59 | [国立国会図書館デジタルコレクション](https://dl.ndl.go.jp/pid/852617) |
| [ndl/1101862/](ndl/1101862/) | 孫過庭・書譜 | 1941 | 90 | [国立国会図書館デジタルコレクション](https://dl.ndl.go.jp/pid/1101862) |
| [ndl/1140955/](ndl/1140955/) | 孫過庭書譜 | 1944 | 59 | [国立国会図書館デジタルコレクション](https://dl.ndl.go.jp/pid/1140955) |
| [ndl/1140961/](ndl/1140961/) | 孫虔礼書譜序真跡 : 御府珍秘 | 1941 | 45 | [国立国会図書館デジタルコレクション](https://dl.ndl.go.jp/pid/1140961) |

- `ndl/<番号>/images/` は、コマの原寸から作品の部分を切り抜いたもの (縮めていません)、`thumbs/` は幅 500px のサムネイルです。切り抜く前のコマは、出典のページから取れます。

## 字の切り抜き (glyphs/)

本の頁から、字を一字ずつ切り抜いたものです (3012 字)。`glyphs/glyphs.json` に、字ごとの字・書体・元の頁・切り抜いた範囲・元の画像 (IIIF) の URL をまとめています。

**字はすべて候補です。** 本文を頁の字の並びに順に当て、字の枠は自動で割り出したもので、一字ずつは確かめていません。ずれ・読みの誤りがあれば issue で知らせてください。

| 元の本 | 書体 | 字数 | 所蔵 | 出典 |
|---|---|---|---|---|
| 書譜 (1941 年の複製) | 草書 3012 | 3012 | 国立国会図書館 | [元の本](https://dl.ndl.go.jp/pid/1101862) |

- 切り抜きは、元の頁の原寸のままです (縮めていません)。横倒しに撮られた頁の字は、立てて置いています。

## 書誌 (catalog.json)

作品の題・読み・別名 (aliases: 表記ゆれや通称。墨海の作品検索はこれでも探せます)・書家と書家の読み・書体・時代・国と、伝本や拓本の公開されているページへのリンク (witnesses) です。墨海の作品ページは、ここから書誌情報を出しています。誤りがあれば issue か pull request で知らせてください。

## 釈文 (shakumon/)

本の字を、句読点なしで本のとおりに書き起こしたものです ([shakumon/w035.txt](shakumon/w035.txt))。# で始まる行は、底本や書き起こし方の説明です。読み違いがあれば issue か pull request で知らせてください。

## 書き下しと現代語訳 (kundoku.json)

本文を段落ごとに分け、原文 (gen)・書き下し (kaki)・現代語訳 (yaku) を並べたものです。墨海で書いたもので、CC0 1.0 です。状態は「校正済み」です。誤りがあれば issue で知らせてください。

- `meta.json` に、画像ごとの出典・作者・権利・元の画像の URL をまとめています。

## 権利

画像は、出典のページでパブリックドメイン (または CC0) とされているものだけです。
国立国会図書館の本は、国立国会図書館デジタルコレクションで「インターネット公開 (保護期間満了)」とされているものです。
このリポジトリは [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) です (LICENSE)。
使うときに「墨海」と、画像の所蔵先・出典を書いていただけると助かります。

## 誤りを見つけたら

別の作品の画像が入っている、字の読みや枠がずれている、権利の表示が違う、などに気づいたら、issue で知らせてください。

ほかの作品の画像は [github.com/boku-kai](https://github.com/boku-kai) にあります。
