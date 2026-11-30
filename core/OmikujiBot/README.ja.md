# おみくじBOT OmikujiBot

最終更新日：2026/11/30

OmikujiBot は、配信者向けコメントアプリ「わんコメ」で動作するアプリケーションを構築するソフトウェアです。共通の OmikujiBot エンジンは Generator、Console、Plugin などで構成され、配布パッケージによって搭載される機能や利用方法が異なります。

Generator は Plugin がなくても利用できます。一方、Console はユーザー管理や Generator の情報閲覧などを提供する汎用操作・管理環境で、Plugin とサーバーが必要です。Plugin は OmikujiBot 専用のわんコメプラグインで、エンジンの機能拡張や Console との連携を担います。

このテンプレートは、下記のパッケージの内容を含みます。

- [おみくじBOT ストロベリーショコラ OmikujiBot StrawberryChocolate](https://pintocuru.booth.pm/items/7733810)

## はじめに（Intro）

- [わんコメ](https://onecomme.com/) の機能を前提としたソフトウェアです。
- 本ソフトウェアの利用は自己責任でお願いいたします。
- 仕様は予告なく変更される場合があります。

## このアプリは何？（Features）

![](../../images/OmikujiBot-1792770376331.webp)

### 🎯 OmikujiBot エンジン

OmikujiBot エンジンは、配布パッケージの用途に応じて、次のような機能や仕組みを提供します。

- **Generator**：コメントなどのイベントを処理し、配信画面に表示する内容を生成します。Plugin がなくても利用できます。
- **Console**：ユーザー管理、Generator の情報閲覧、ゲームなどを提供する汎用操作・管理環境です。利用には Plugin とサーバーが必要です。
- **Plugin**：OmikujiBot 専用のわんコメプラグインです。サーバー API を提供し、機能拡張や Console との連携を担います。
- **Editor**：対応するパッケージでは、設定データを編集して機能や表示をカスタマイズできます。

### ✨ パッケージごとの機能

搭載されている機能はパッケージによって異なります。おみくじ、カウンター、ゲーム、ユーザー管理など、各パッケージで実際に利用できる機能や使い方については、それぞれの README をご覧ください。

## インストール (Installation)

> それぞれのパッケージに記載されている「インストール方法」をご覧ください。

### OBS でジェネレーターを表示させる際の「幅」について

![](../../images/OmikujiBot-1792770445579.webp)

- 表示サイズは柔軟に調整可能で、コンパクトにもワイドにも対応できます。
- 幅の最大値は `2xl = 42rem`（672px）、最小値は `10rem`（160px）です。
  - この範囲を外れると、はみ出しなどの表示崩れが起こる可能性があります。

### おみくじBOT のアップグレード / おみくじBOT エディターの新規導入

> 現在のバージョンは **おみくじBOT エディター** から確認できます。
> パッケージに「おみくじBOT エディター」が含まれていない場合でも、**このアップグレード手順を実行すれば新規導入として利用できます。**無料です!

**アップグレード手順**

![](../../images/installation-1792770461531.webp)

1. GitHub から [最新バージョン](https://github.com/Pintocuru/OmikujiBotV3/releases/latest) をダウンロードします。
2. リリースノート下部の **「Assets」** から、 **「OmikujiBot_core\_」** と書かれたファイルをダウンロードします。
3. ダウンロードした ZIP ファイルを **解凍** します。

   ![](../../images/installation-1792770471574.webp)

4. **わんコメを起動** します。
5. 「テンプレート」画面で、アップグレードしたいテンプレートを選び、右側の **「フォルダを開く」** をクリックします。
6. 解凍したファイルを、開いたフォルダへ **上書き保存** します。
7. 念のため、**おみくじBOT エディターを起動し、バージョンが最新になっているか** を確認してください。

- **注意**：アップグレード後、一部設定がデフォルトに戻る場合があります。バックアップは必ず行って下さい。

## つかいかた (Usage)

> パッケージによって、利用シーンは様々です。詳しくは、下記の Readme をご覧ください。

- [おみくじBOT ストロベリーショコラ OmikujiBot StrawberryChocolate README](/common/StrawberryChocolate/README.md)

## カスタマイズ（Customization）

### 「おみくじBOT エディター」で自由におみくじを編集できる

![](../../images/customization-1795668624968.webp)

- 一部の配布パッケージには、**おみくじBOT エディター**（おみくじデータ編集用アプリ）が付属しています。
- アプリと同じフォルダにある **`editor.html`** を開くと起動できます。
- 詳しくは [おみくじBOT エディター README](/core/ConfigEditor/README.md) をご覧ください。

## よくある質問 (FAQ)

わんコメの機能については [よくある質問](https://onecomme.com/docs/faq) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。

> おみくじの内容、エディター関連についての内容は [おみくじBOT エディター README](/core/ConfigEditor/README.ja.md) の [よくある質問](/core/ConfigEditor/README.ja.md#%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F-faq) をご覧ください。

## トラブルシューティング (Troubleshooting)

わんコメの機能については [トラブルシューティング](https://onecomme.com/docs/trouble-shooting) または [導入ガイド](https://onecomme.com/docs/guide) をご参照ください。

### 設定・表示・音声関連

- [Q. OBS 側で非表示にしていても、BOT のコメントが勝手に動いてしまう](/template/jp/troubleshooting/OmikujiBot/troubleshooting_ObsSoundPage.md)
- [Q. キャラクター画像を追加したい](/template/jp/troubleshooting/OmikujiBot/troubleshooting_CharacterImagePage.md)
- [Q. WordParty の音が配信に出ない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_WordPartyPage.md)

### おみくじ関連

- [Q. コメントでおみくじが反応しない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_CommentOmikujiPage.md)
- [Q. おみくじが YouTube のコメントに反映されていない](/template/jp/troubleshooting/OmikujiBot/troubleshooting_OmikujiPlatformPage.md)

## クレジット（Credits）

### ♫ 効果音・ジングル

- [効果音・ジングルに関するライセンス](sub/sounds.md) にまとめています。
  - このアプリに収録されている効果音データは、すべて [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) です。

それぞれのパッケージでは、各種イラスト素材を使用しています。詳しくは、下記の Readme をご覧ください。

- [おみくじBOT ストロベリーショコラ OmikujiBot StrawberryChocolate README](/common/StrawberryChocolate/README.md)

## ライセンス（License）

### アプリ本体（ジェネレーター・エディター・プラグイン）

- Copyright © 2023-2027 Pintocuru(せすじピンとしてます)
- 本ソフトウェア（おみくじBOT）は Apache License 2.0 の下で提供されています。
- ライセンスの条件に従う限り、本ソフトウェアの利用、複製、改変、再配布、および商用利用が可能です。
- 公式の配布場所は、GitHub、または BOOTH で提供される各パッケージです。
- パッケージに含まれるデータ・イラスト・音源は、本ライセンスの対象外です。各パッケージのライセンスをご確認ください。
- 本ソフトウェアは現状のまま（AS IS）提供されており、明示または黙示を問わず、いかなる保証も行いません。

## バージョン情報 (Version)

> 詳細な変更履歴は [Releases](https://github.com/Pintocuru/OmikujiBot-Docs/releases) をご覧ください。

***

作成者：Pintocuru(せすじピンとしてます) @pintocuru

[Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru) | [GitHub](https://github.com/pintocuru)
