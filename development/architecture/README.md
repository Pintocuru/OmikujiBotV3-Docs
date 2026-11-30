# 構成資料

このリポジトリ（OmikujiBotV3-Docs）の構成と、README の生成の仕組みをまとめる。
本体アプリの構成は、OmikujiBotV3 本体の資料を参照する。

- 本体リポジトリ: [Pintocuru/OmikujiBotV3](https://github.com/Pintocuru/OmikujiBotV3)
- 本体のアーキテクチャ資料: [development/architecture（本体）](https://github.com/Pintocuru/OmikujiBotV3/tree/main/development/architecture)

## このリポジトリの役割

- OmikujiBotV3 本体と、その配布パッケージの README をまとめたリポジトリである。
- リポジトリのルートが、そのまま Obsidian の vault のルートになる。Obsidian で開いて編集し、生成した README を GitHub 上で読める形で公開する。
- Obsidian の設定フォルダ（`.obsidian/`）は `.gitignore` 対象で、リポジトリには含めない。プラグイン設定は各自の環境にあり、共有される前提にしない。

## フォルダ構成

| フォルダ・ファイル | 内容 |
| ------------------ | ---- |
| `core/` | アプリ本体・関連ツールの README（OmikujiBot、ConfigEditor、LiveConsole、ManagerPlugin、OmikenWordParty） |
| `common/` | 基本のパッケージの README |
| `2026-Q4/` のような四半期フォルダ | パッケージごとの README（リリースした四半期ごと） |
| `template/jp/` | 各 README の共通部分（インストール・FAQ など）の元になる部品。言語ごと（現在は `jp` のみ） |
| `images/` | README で使う画像。生成で使えるのはこのフォルダ直下の画像のみ |
| `src/` | 生成スクリプト `expandEmbeds.js`。Templater のユーザースクリプトフォルダに、この `src/` を指定する |
| `development/` | 開発者向けドキュメント（規約・構成・作業記録）。日本語のみ |
| `index.base` | Obsidian Bases の索引ファイル。部品（`template` ビュー）と製品テンプレート（`products` ビュー）の一覧を表示する |
| `README.ja.md` | ルートの README。テンプレート生成物ではなく、直接編集する |

製品フォルダには、テンプレートと生成物のほか、製品固有の補助資料が置かれる場合がある。

- `sub/`: 製品 README からリンクする単独ページ（プレースホルダーの仕様など）
- `BOOTH.md`: BOOTH の商品ページ向けの紹介文の下書き
- `README.special.md`: 特集ページのように、通常の README とは別に組むページ

## ファイル種別

| 種別 | ファイル | 編集 |
| ---- | -------- | ---- |
| README テンプレート | 製品フォルダの `README.template.<lang>.md` | 編集対象 |
| 部品 | `template/<lang>/` 配下の md | 編集対象（複数製品から参照される） |
| 生成物 | 製品フォルダの `README.md` / `README.<lang>.md` | 直接編集しない（再生成で上書きされる） |
| ルート README | ルートの `README.ja.md` | 直接編集する |

用語（Section / Page など）と編集ルールの詳細は [../conventions/readme-template-rules.md](../conventions/readme-template-rules.md) を参照する。

## 生成の仕組み

生成は Obsidian の Templater と、ユーザースクリプト `expandEmbeds`（`src/expandEmbeds.js`）で行う。

1. 製品フォルダの `README.template.<lang>.md` を Obsidian で開き、テンプレート末尾の呼び出しタグを実行する。
   - `<%* await tp.user.expandEmbeds(tp) %>`: ファイル名から言語を判定する
   - `<%* await tp.user.expandEmbeds(tp, 'ja') %>`: 言語を明示する（こちらが優先）
2. `expandEmbeds` が、本文中の埋め込みを展開する。
   - `![名前](Markdownファイル)`: 部品の埋め込みとして、中身に置き換える。入れ子も展開する（上限は 5 階層、循環参照はエラー）
   - `![](画像パス)`: 画像の埋め込みとして、生成物から見た相対パスに変換する
   - `<% tp.date.now('YYYY/MM/DD') %>`: 実行日の日付に置き換える（最終更新日）
   - 呼び出しタグ自体は生成物から取り除かれる
3. 出力先はテンプレートと同じフォルダで、言語がデフォルト（英語）の場合は `README.md`、それ以外は `README.<lang>.md`（日本語なら `README.ja.md`）になる。

### 生成時のエラー

次のものがあると `expandEmbeds` はエラーを一覧表示して生成を中止し、既存の生成物は書き換わらない。

- ウィキリンク形式の画像（`![[…]]`）
- `images/` 直下以外を指す画像、見つからない画像
- 見つからない部品、Markdown 以外の埋め込み
- 循環参照、深すぎる入れ子、日付タグの書式エラー

未処理の Templater タグが生成物に残った場合は、警告が出る（生成自体は成功扱い）。

### 画像のパス

- 部品やテンプレートに書く画像パスは、書くファイルから `images/` 直下を指す相対パスにする。深さは置き場所で変わる。
- 生成時に、生成物（README）から見た相対パスへ自動で変換される。そのため、部品の段階では GitHub のプレビューでも画像が見える形になっている。
