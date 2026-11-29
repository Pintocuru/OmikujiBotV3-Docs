# おみくじ BOT README 集 (OmikujiBot-Docs)

配信向けコメントアプリ [わんコメ](https://onecomme.com/) で動く BOT「おみくじ BOT」と、その配布パッケージの README をまとめたリポジトリです。
BOOTH で配布しているパッケージの README を、ここから読むことができます。

## はじめに

- [わんコメ](https://onecomme.com/) の機能を前提としたソフトウェアです。
- ご利用は自己責任でお願いいたします。
- 仕様は予告なく変更される場合があります。

## どこから読めばいい？

1. **はじめての方**: まず [おみくじ BOT](core/OmikujiBot/README.ja.md) の README を読んでください。
2. **使いたいパッケージを選ぶ**: 下の [パッケージ一覧](#パッケージ一覧) から、気になるものの README を開いてください。インストール方法・使い方・よくある質問は、各パッケージの README に書いてあります。
3. **導入・バージョンアップ**
   - [おみくじ BOT のアップグレード](template/installation/Installation_52_VersionUp.md)
   - [おみくじ BOT 演出用 WordParty2.0 の導入](core/OmikenWordParty/README.ja.md)
   - [おみくじ BOT コンフィグエディター PRO (有料版) のご案内](template/installation/Installation_51_ProUpgradeTemplate.md)

## アプリ本体・関連ツール (`core/`)

| 名前                                                     | 内容                                              |
| -------------------------------------------------------- | ------------------------------------------------- |
| [おみくじ BOT](core/OmikujiBot/README.ja.md)             | わんコメで動く BOT ソフトウェア                   |
| [おみくじBOT エディター](core/ConfigEditor/README.ja.md) | おみくじ BOT のデータを編集できるアプリケーション |
| [エディタープラグイン](core/EditorPlugin/README.ja.md)   | おみくじ BOT の補助プラグイン                     |
| [演出用 WordParty2.0](core/OmikenWordParty/README.ja.md) | おみくじ BOT 用の WordParty テンプレート          |

## パッケージ一覧

### 基本のパッケージ (`common/`)

- [ストロベリーショコラ](common/StrawberryChocolate/README.ja.md)

### 2026-Q4

- [命の砂時計 (LifeHourglass)](2026-Q4/LifeHourglass/README.ja.md)

## 困ったときは

- 各パッケージの README の「よくある質問 (FAQ)」「トラブルシューティング (Troubleshooting)」に、質問と回答の一覧があります。
- おみくじの内容を自分で編集したいときは、コンフィグエディターの資料が参考になります。
  - [プレースホルダー](core/ConfigEditor/sub/ContentPlaceholder.md) / [チートシート](core/ConfigEditor/sub/ContentPlaceholderCheatSheet.md)
  - [変数プレースホルダー](core/ConfigEditor/sub/VariablePlaceholder.md) / [チートシート](core/ConfigEditor/sub/VariablePlaceholderCheatSheet.md)
- わんコメそのものの使い方は、わんコメの [よくある質問](https://onecomme.com/docs/faq) / [トラブルシューティング](https://onecomme.com/docs/trouble-shooting) / [導入ガイド](https://onecomme.com/docs/guide) を参照してください。

## フォルダ構成

| フォルダ    | 内容                                                         |
| ----------- | ------------------------------------------------------------ |
| `2026-Q4/`  | パッケージごとの README (リリースした四半期ごと)             |
| `common/`   | 基本のパッケージの README                                    |
| `core/`     | アプリ本体・関連ツールの README                              |
| `template/` | 各 README の共通部分 (インストール・FAQ など) の元になる部品 |

## ライセンス

- README・説明資料・テンプレートなどの文章は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) です。
- `src/expandEmbeds.js` などのスクリプトは [MIT License](LICENSE) です。
- 画像ファイルや第三者の素材は、上記ライセンスの対象外です。それぞれの著作権者・出典元が定める利用条件に従ってください。個別のライセンスや出典表示がある場合は、その条件を優先します。
- 各パッケージのライセンスは、各 README の「ライセンス (License)」を参照してください。

---

作者：Pintocuru(せすじピンとしてます) @pintocuru

[BOOTH](https://pintocuru.booth.pm/) | [Twitter](https://twitter.com/pintocuru) | [YouTube](https://www.youtube.com/@pintocuru)
