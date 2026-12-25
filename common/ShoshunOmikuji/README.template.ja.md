# おみくじBOT 初春おみくじ ShoshunOmikuji README

最終更新日：<% tp.date.now('YYYY/MM/DD') %>

配信者のためのコメントアプリ「わんコメ」で使用できる、おみくじのテンプレートです。

視聴者のコメントでおみくじを引き、大吉から大凶までの運勢と、願事・恋愛・商売などのサブ運勢を告げます。

Pro版にはエディターが付属し、運勢の言葉や表示内容をカスタマイズできます。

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

### エディターでカスタマイズ（Pro版限定）

- Pro版に付属する「おみくじBOT エディター」を使って、運勢やサブ運勢の言葉、表示内容を編集できます。
	- 通常版にはエディターは付属しません。

## インストール（Installation）

このパッケージは、【おみくじBOT プラグイン】の導入を推奨します。

- [わんコメにプラグインをインストールする](../../template/jp/installation/installation_PluginPage.md)

![installation_Package](../../template/jp/installation/installation_Package.md)

## つかいかた（Usage）

### おみくじを引くには

![usage_OmikujiActivation](../../template/jp/usage/usage_OmikujiActivation.md)

- コメントテスターや、視聴者が以下のコメントすると、おみくじの結果が表示されます

> みくじ
> omikuji
> 御神籤
> 運勢
> うんせい

- 「みくじ」「omikuji」はコメントのどこに含まれていても反応します。 「御神籤」「運勢」「うんせい」は、コメントの先頭にある場合のみ反応します。

## カスタマイズ（Customization）

### 「おみくじBOT エディター」で、おみくじをカスタマイズする（Pro版限定）

![customization_ConfigEditor](../../template/jp/customization/customization_ConfigEditor.md)

## よくある質問 (FAQ)

![faq_OneComme](../../template/jp/faq/faq_OneComme.md)

### Q. 運勢の出現確率ってどんな感じ？

おみくじの運勢は、以下の確率で抽選されます。

| 運勢  | 出現確率 |
| --- | ---- |
| 大吉  | 15%  |
| 吉   | 20%  |
| 中吉  | 20%  |
| 小吉  | 15%  |
| 末吉  | 15%  |
| 凶   | 10%  |
| 大凶  | 5%   |

※ Pro版では、エディターから出現確率を確認・変更できます。

### Q. 大凶は出ますか？

- 出ます。ですが、大凶が出たということは、今が底のはずです。これからは上向くでしょう。

### Q. 運勢の言葉を変えられますか？

- Pro版では、付属のエディターを使って変更できます。配信の雰囲気に合わせて、運勢やサブ運勢の言葉をカスタマイズできます。
- 通常版では、エディターによる編集はできません。

![troubleshooting_OmikujiBotSection](../../template/jp/troubleshooting/troubleshooting_OmikujiBotSection.md)

### Q. コメントしてもおみくじが表示されません

- プラグインを導入している場合は、**ON になっていない** 可能性があります。わんコメ側で、プラグインの状態を確認してください。

## クレジット（Credits）

### みくじ箱のイラスト

- Google Gemini [https://gemini.google.com/](https://gemini.google.com/)
- 本アプリ専用に制作された画像です。他の用途での使用・転載・再配布は禁止します。

![224](../../images/ShoshunOmikuji-1798172197842.webp)

## ライセンス（License）

### アプリ本体（ジェネレーター・エディター・プラグイン）

![license_App](../../template/jp/license/license_App.md)

### おみくじデータ

- licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)

### 音源について

#### `koto`

- <https://freesound.org/people/Mondschein90/sounds/175672/>
- licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- 一部加工しています

#### `bingo_spinner`

- <https://freesound.org/people/deltaknightone/sounds/634197/>
- licensed under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
- 一部加工しています

## バージョン情報 (Version)

### ver.261225

- **おみくじBOT のバージョン**: v3.0.0-beta21
- **互換性について**
	- 本パッケージのエディターでは問題なく編集できますが、ベータ版のため、作成・編集したデータが今後のおみくじBOTで利用できることは保証されません。

![version_ReleasesLink](../../template/jp/version/version_ReleasesLink.md)

![contact_Author](../../template/jp/contact/contact_Author.md)

<%* await tp.user.expandEmbeds(tp,'ja') %>
