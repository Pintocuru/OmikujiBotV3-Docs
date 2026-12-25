# おみくじBOT 初春おみくじ2027 ShoshunOmikuji README

最終更新日：<% tp.date.now('YYYY/MM/DD') %>

配信者のためのコメントアプリ「わんコメ」で使用できる、おみくじのテンプレートです。

視聴者のコメントでおみくじを引き、大吉から大凶までの運勢と、願事・恋愛・商売などのサブ運勢を告げます。ジェネレーターとエディターのパッケージです。

## はじめに（Intro）

![intro_Disclaimer](../../template/jp/intro/intro_Disclaimer.md)

## このパッケージは何？（Features）

![](../../images/ShoshunOmikuji-1798170729756.webp)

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

![installation_Package](../../template/jp/installation/installation_Package.md)

## つかいかた（Usage）

### おみくじを引くには

1. わんコメを起動します（おみくじBOT プラグインを導入している場合は **ON** にします）
2. このテンプレートを配信ソフトに読み込みます
3. 視聴者が以下のコメントすると、おみくじの結果が表示されます

> みくじ
> omikuji
> 御神籤
> 運勢
> うんせい

「みくじ」「omikuji」はコメントのどこに含まれていても反応します。 「御神籤」「運勢」「うんせい」は、コメントの先頭にある場合のみ反応します。

### トリガーを編集する(Pro版)

- パッケージに含まれるエディター（`editor.html`）を開くと、運勢やサブ運勢の言葉を編集できます。

## よくある質問 (FAQ)

![faq_OneComme](../../template/jp/faq/faq_OneComme.md)

### Q. 大凶は出ますか？

- 出ます。ですが、大凶が出たということは、今が底のはずです。これからは上向くでしょう。

### Q. 運勢の言葉を変えられますか？

- エディターで編集できます。配信に合わせた言葉に書き換えられます。

## トラブルシューティング (Troubleshooting)

![troubleshooting_OneComme](../../template/jp/troubleshooting/troubleshooting_OneComme.md)

### Q. コメントしてもおみくじが表示されません

- プラグインを導入している場合は、**ON になっていない** 可能性があります。わんコメ側で、プラグインの状態を確認してください。

## ライセンス（License）

### アプリ本体（ジェネレーター・エディター・プラグイン）

![license_App](../../template/jp/license/license_App.md)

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

![version_ReleasesLink](../../template/jp/version/version_ReleasesLink.md)

![contact_Author](../../template/jp/contact/contact_Author.md)

<%* await tp.user.expandEmbeds(tp,'ja') %>
