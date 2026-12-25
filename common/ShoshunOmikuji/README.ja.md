# おみくじBOT 初春おみくじ ShoshunOmikuji README

最終更新日：2026/12/25

配信者のためのコメントアプリ「わんコメ」で使用できる、おみくじのテンプレートです。

視聴者のコメントでおみくじを引き、大吉から大凶までの運勢と、願事・恋愛・商売などのサブ運勢を告げます。

Pro版にはエディターが付属し、運勢の言葉や表示内容をカスタマイズできます。

## はじめに（Intro）

- [わんコメ](https://onecomme.com/) の機能を前提としたソフトウェアです。
- 本ソフトウェアの利用は自己責任でお願いいたします。
- 仕様は予告なく変更される場合があります。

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

> **【重要】OBS 33 以降をご利用の場合**
>
> OBS 33 以降では、セキュリティ仕様の変更により、従来の導入方法では OneComme との通信ができない場合があります。
> 以下の導入方法を必ず確認してください（特に2番）

1. [わんコメ カスタムテンプレートの導入](/template/jp/installation/installation_TemplateInstall.md)
2. [OBSにテンプレートを入れる](/core/OmikujiBot/sub/obs33_Installation.md)

## つかいかた（Usage）

### おみくじを引くには

![「おみくじを発動させるには」の画面](../../images/usage-1792723687413.webp)

- 配信で実際に使う前に、**わんコメのコメントテスターで動作確認**することをおすすめします。
- コメントテスターは、わんコメのメニューから「コメントテスター」を選択してご利用ください。
- OBS 等に、ジェネレーター（index.html）が正しく導入されていれば、コメントに「おみくじ」などのキーワードを送信することで発動します。
- コメントテスターや、視聴者が以下のコメントすると、おみくじの結果が表示されます

> みくじ
> omikuji
> 御神籤
> 運勢
> うんせい

- 「みくじ」「omikuji」はコメントのどこに含まれていても反応します。 「御神籤」「運勢」「うんせい」は、コメントの先頭にある場合のみ反応します。

## カスタマイズ（Customization）

### 「おみくじBOT エディター」で、おみくじをカスタマイズする（Pro版限定）

![](../../images/customization-1795668624968.webp)

- 一部の配布パッケージには、**おみくじBOT エディター**（おみくじデータ編集用アプリ）が付属しています。
- アプリと同じフォルダにある **`editor.html`** を開くと起動できます。
- 詳しくは [おみくじBOT エディター README](/core/ConfigEditor/README.ja.md) をご覧ください。

## よくある質問 (FAQ)

わんコメの機能については [よくある質問](https://onecomme.com/docs/faq) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。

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

## トラブルシューティング (Troubleshooting)

わんコメの機能については [トラブルシューティング](https://onecomme.com/docs/trouble-shooting) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。

### 設定・表示・音声関連

- [Q. OBS 側で非表示にしていても、BOT のコメントが勝手に動いてしまう](/template/jp/troubleshooting/OmikujiBot/troubleshooting_ObsSoundPage.md)
- [Q. キャラクター画像を追加したい](/template/jp/troubleshooting/OmikujiBot/troubleshooting_CharacterImagePage.md)
- [Q. WordParty の音が配信に出ない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_WordPartyPage.md)

### おみくじ関連

- [Q. コメントでおみくじが反応しない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_CommentOmikujiPage.md)
- [Q. おみくじが YouTube のコメントに反映されていない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_OmikujiPlatformPage.md)

### Q. コメントしてもおみくじが表示されません

- プラグインを導入している場合は、**ON になっていない** 可能性があります。わんコメ側で、プラグインの状態を確認してください。

## クレジット（Credits）

### みくじ箱のイラスト

- Google Gemini [https://gemini.google.com/](https://gemini.google.com/)
- 本アプリ専用に制作された画像です。他の用途での使用・転載・再配布は禁止します。

![224](../../images/ShoshunOmikuji-1798172197842.webp)

## ライセンス（License）

### アプリ本体（ジェネレーター・エディター・プラグイン）

- Copyright © 2023-2027 Pintocuru(せすじピンとしてます)
- 本ソフトウェア（おみくじBOT）は Apache License 2.0 の下で提供されています。
- ライセンスの条件に従う限り、本ソフトウェアの利用、複製、改変、再配布、および商用利用が可能です。
- 公式の配布場所は、BOOTH で提供される各パッケージです。
- パッケージに含まれるデータ・イラスト・音源は、本ライセンスの対象外です。各パッケージのライセンスをご確認ください。
- 本ソフトウェアは現状のまま（AS IS）提供されており、明示または黙示を問わず、いかなる保証も行いません。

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

> 詳細な変更履歴は [Releases](https://github.com/Pintocuru/OmikujiBot-Docs/releases) をご覧ください。

***

作成者：Pintocuru(せすじピンとしてます) @pintocuru

[Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru) | [GitHub](https://github.com/pintocuru)
