# おみくじBOT 初春おみくじ2027 ShoshunOmikuji README

最終更新日：2026/12/25

配信者のためのコメントアプリ「わんコメ」で使用できる、おみくじのテンプレートです。

視聴者のコメントでおみくじを引き、大吉から大凶までの運勢と、願事・恋愛・商売などのサブ運勢を告げます。ジェネレーターとエディターのパッケージです。

## はじめに（Intro）

- [わんコメ](https://onecomme.com/) の機能を前提としたソフトウェアです。
- 本ソフトウェアの利用は自己責任でお願いいたします。
- 仕様は予告なく変更される場合があります。


## このパッケージは何？（Features）

### コメントで引ける、本格おみくじ

- 視聴者がコメントすると、おみくじを引いて運勢を表示します。
- 運勢は大吉・吉・中吉・小吉・末吉・凶・大凶の7種類です。
- 運勢ごとに、言葉が変わります。

### サブ運勢つき

- 願事・待人・失物・旅行・商売・学問・争事・恋愛・病気の9カテゴリから、サブ運勢も表示されます。
- 同じ運勢でも、引くたびに言葉が変わります。

### エディターで編集できる

- おみくじBOT エディターで、運勢の言葉や表示を編集できます。

## インストール（Installation）

このパッケージは、【おみくじBOT プラグイン】の導入を推奨します。

- [わんコメにプラグインをインストールする](../../template/jp/installation/installation_PluginPage.md)

> **【重要】OBS 33 以降をご利用の場合**
>
> OBS 33 以降では、セキュリティ仕様の変更により、従来の導入方法では OneComme との通信ができない場合があります。
> 以下の導入方法を必ず確認してください（特に2番）

1. [わんコメ カスタムテンプレートの導入](/template/jp/installation/installation_TemplateInstall.md)
2. [OBSにテンプレートを入れる](/core/OmikujiBot/sub/obs33_Installation.md)


## つかいかた（Usage）

### おみくじを引くには

1. わんコメを起動します（おみくじBOT プラグインを導入している場合は **ON** にします）
2. このテンプレートを配信ソフトに読み込みます
3. 視聴者がコメントすると、おみくじの結果が表示されます

### 言葉を編集するには

- パッケージに含まれるエディター（`editor.html`）を開くと、運勢やサブ運勢の言葉を編集できます。

## よくある質問 (FAQ)

わんコメの機能については [よくある質問](https://onecomme.com/docs/faq) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。


### Q. 大凶は出ますか？

- 出ます。ですが、大凶が出たということは、今が底のはずです。これからは上向くでしょう。

### Q. 運勢の言葉を変えられますか？

- エディターで編集できます。配信に合わせた言葉に書き換えられます。

## トラブルシューティング (Troubleshooting)

わんコメの機能については [トラブルシューティング](https://onecomme.com/docs/trouble-shooting) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。


### Q. コメントしてもおみくじが表示されません

- プラグインを導入している場合は、**ON になっていない** 可能性があります。わんコメ側で、プラグインの状態を確認してください。

## ライセンス（License）

### アプリ本体（ジェネレーター・エディター・プラグイン）

- Copyright © 2023-2027 Pintocuru(せすじピンとしてます)
- 本ソフトウェア（おみくじBOT）は Apache License 2.0 の下で提供されています。
- ライセンスの条件に従う限り、本ソフトウェアの利用、複製、改変、再配布、および商用利用が可能です。
- 公式の配布場所は、BOOTH で提供される各パッケージです。
- パッケージに含まれるデータ・イラスト・音源は、本ライセンスの対象外です。各パッケージのライセンスをご確認ください。
- 本ソフトウェアは現状のまま（AS IS）提供されており、明示または黙示を問わず、いかなる保証も行いません。


### 音源について

#### `koto`

- <https://freesound.org/people/Mondschein90/sounds/175672/>
- licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

#### `bingo_spinner`

- <https://freesound.org/people/deltaknightone/sounds/634197/>
- licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

## バージョン情報 (Version)

### ver.261225

- **おみくじBOT のバージョン**: v3.0.0-beta21
- 新規作成

> 詳細な変更履歴は [Releases](https://github.com/Pintocuru/OmikujiBot-Docs/releases) をご覧ください。


***

作成者：Pintocuru(せすじピンとしてます) @pintocuru

[Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru) | [GitHub](https://github.com/pintocuru)
