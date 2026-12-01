# 命の砂時計 LifeHourglass

最終更新日：2026/12/01

![](../../images/LifeHourglass-1796020325734.webp)

## このテンプレートは何？（Features）

### リスナーの視聴時間、結晶化します

- 視聴中のリスナーの滞在時間（秒数）を「砂粒」として数値化する砂時計ジェネレーターです。
- 同時接続数から秒数を計算し、リスナーと一緒に砂粒を積み上げていきます。
- ギフトを受け取ると、金額に応じた砂粒も加算されます。
- 個人情報が流出しないバージョンです。

### 砂粒の加算方法

- 視聴時間：リスナー1人の視聴1秒につき、砂粒を1粒加算します。
- ギフト：金額に応じて砂粒を加算します（10円相当＝60粒、100円相当＝600粒）。

視聴時間とギフトによる加算は、同じカウンターに合算されます。

### 表示内容

- メイン表示：積み上がった砂粒の数
- サブ表示：砂時計の器のアイコン数

## つかいかた（Usage）

配信を開始するとカウントが0から始まり、配信中の同時接続数と経過時間に応じて砂粒が増えていきます。ギフトを受け取った場合も、金額に応じた砂粒が加算されます。

## インストール (Installation)

> **【重要】OBS 33 以降をご利用の場合**
>
> OBS 33 以降では、セキュリティ仕様の変更により、従来の導入方法では OneComme との通信ができない場合があります。
> 以下の導入方法を必ず確認してください（特に2番）

1. [わんコメ カスタムテンプレートの導入](/template/jp/installation/installation_TemplateInstall.md)
2. [OBSにテンプレートを入れる](/core/OmikujiBot/sub/obs33_Installation.md)


## カスタマイズ（Customization）

### 「おみくじBOT エディター」でカラー変更を行う

![](../../images/LifeHourglass-1796019329378.webp)

- 有料版には、**おみくじBOT エディター**（おみくじデータ編集用アプリ）が付属しています。
- アプリと同じフォルダにある **`editor.html`** を開くと起動できます。
- 詳しくは [おみくじBOT エディター README](/core/ConfigEditor/README.md) をご覧ください。

## よくある質問 (FAQ)

> わんコメの機能については [よくある質問](https://onecomme.com/docs/faq) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。

### 発動条件・制限設定

- [Q. ギフト・スパチャされた時にだけ発動させたい](/template/jp/faq/LimitEdit/faq_GiftPage.md)
- [Q. メンバー限定で発動させたい](/template/jp/faq/LimitEdit/faq_MemberPage.md)
- [Q. 1ユーザーにつき、1 日 1 回と、回数を制限したい](/template/jp/faq/LimitEdit/faq_DailyLimitPage.md)
- [Q. 配信者をおみくじから外すには？](/template/jp/faq/LimitEdit/faq_OwnerPage.md)
- [Q. 特定のおみくじを、一時的にオフにしたい](/template/jp/faq/LimitEdit/faq_OffOmikujiPage.md)
- [Q. 特定のユーザーを制限したい](/template/jp/faq/LimitEdit/faq_BlockUsersPage.md)

### フキダシ・キャラクター表示関連

> キャラクターに関する扱いについては、各パッケージごとに異なります。

- [Q. 文字やキャラクターのサイズを調整したい](/template/jp/faq/Character/faq_FontSizePage.md)
- [Q. 自前のキャラクター画像を追加したい](/template/jp/faq/Character/faq_MyCharacterPage.md)
- [Q. おみくじ結果で表示されるキャラクター・アイコンを変更したい](/template/jp/faq/Character/faq_CharacterChangePage.md)
- [Q. ジェネレーターで表示するキャラクターを変更する](/template/jp/faq/Character/faq_AlwaysCharacterPage.md)

### おみくじ内容・確率設定（コンテンツ編集）

- [Q. おみくじの内容を変更したい](/template/jp/faq/OmikujiEdit/faq_OmikujiValuePage.md)
- [Q. おみくじが出てくる確率を変更したい](/template/jp/faq/OmikujiEdit/faq_OmikujiLotteryPage.md)
- [Q. エディターで、おみくじの動作を確認するには](/template/jp/faq/OmikujiEdit/faq_OmikujiConfirmationPage.md)
- [Q. プレースホルダーでおみくじのバリエーションを増やす](/core/ConfigEditor/sub/ContentPlaceholder.md)
- [Q. プレースホルダー チートシート](/core/ConfigEditor/sub/ContentPlaceholderCheatSheet.md)
- [Q. 評価ブロックとは](/core/ConfigEditor/sub/VariablePlaceholder.md)
- [Q. 評価ブロック チートシート](/core/ConfigEditor/sub/VariablePlaceholderCheatSheet.md)
- [Q. おみくじ表示時、好きなサウンドを鳴らすには](/template/jp/faq/OmikujiEdit/faq_OmikujiSoundPage.md)
- [Q. おみくじ表示時にWordPartyを鳴らす](/template/jp/faq/OmikujiEdit/faq_OmikujiWordPartyPage.md)


### Q. 「個人情報が流出するバージョン」はあるんですか？

あってたまるか。

## トラブルシューティング (Troubleshooting)

わんコメの機能については [トラブルシューティング](https://onecomme.com/docs/trouble-shooting) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。

### 設定・表示・音声関連

- [Q. OBS 側で非表示にしていても、BOT のコメントが勝手に動いてしまう](/template/jp/troubleshooting/OmikujiBot/troubleshooting_ObsSoundPage.md)
- [Q. キャラクター画像を追加したい](/template/jp/troubleshooting/OmikujiBot/troubleshooting_CharacterImagePage.md)
- [Q. WordParty の音が配信に出ない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_WordPartyPage.md)

### おみくじ関連

- [Q. コメントでおみくじが反応しない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_CommentOmikujiPage.md)
- [Q. おみくじが YouTube のコメントに反映されていない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_OmikujiPlatformPage.md)


## ライセンス（License）

### JSON データ

- このパッケージに含まれるJSONデータは、アプリ内で利用するために提供されています。
- 内容には、生成AIを利用して作成・推敲したものが含まれます。
- 利用については各自の責任でお願いします。


### 画像・イラスト等について

- パッケージに含まれる画像・イラスト等は、各権利者の許諾に基づき、アプリ内での利用に限り同梱しています。
- 抽出・再配布・単体利用は禁止されています。


![](../../images/LifeHourglass-1796019531059.webp)

個人情報の扱いが大変な時代になってしまったよねぇ…

### アプリ本体（ジェネレーター・エディター・プラグイン）

- Copyright © 2023-2027 Pintocuru(せすじピンとしてます)
- 本ソフトウェア（おみくじBOT）は Apache License 2.0 の下で提供されています。
- ライセンスの条件に従う限り、本ソフトウェアの利用、複製、改変、再配布、および商用利用が可能です。
- 公式の配布場所は、GitHub、または BOOTH で提供される各パッケージです。
- パッケージに含まれるデータ・イラスト・音源は、本ライセンスの対象外です。各パッケージのライセンスをご確認ください。
- 本ソフトウェアは現状のまま（AS IS）提供されており、明示または黙示を問わず、いかなる保証も行いません。


### 効果音

- 効果音には CC0 ライセンスの素材を使用しています。
- 詳細は おみくじBOT 本体のクレジット をご確認ください。


## バージョン情報 (Version)

### ver.261130

- **おみくじBOT のバージョン**: v3.0.0-beta5
- 新規作成

***

作成者：Pintocuru(せすじピンとしてます) @pintocuru

[Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru) | [GitHub](https://github.com/pintocuru)
