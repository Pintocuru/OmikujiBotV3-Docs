# おみくじBOT サンタの審判（2026年版） SantaHands README

最終更新日：<% tp.date.now('YYYY/MM/DD') %>

配信者のためのコメントアプリ「わんコメ」で使用できる、クリスマス用のテンプレートです。

リスナーはいい子？悪い子？ コメントしたリスナーをサンタが審判し、「いい子」と「悪い子」のリストに振り分けて表示します。ジェネレーター、エディター、コンソールのパッケージです。

2026年の世相・ネットミーム・物価高・AI狂騒をまとめて裁く、ブラックな「いい子／悪い子」判定データパックです。景品・オチは2026年文脈に振り切っています。年を越すと鮮度が落ちる「2026年限定在庫」としてお楽しみください。

## はじめに（Intro）

![intro_Disclaimer](../../template/jp/intro/intro_Disclaimer.md)

## このパッケージは何？（Features）

![](../../images/SantaHands-1797729463000.webp)

### サンタの審判

- リスナーがコメントすると、サンタの審判が下ります。
- 審判の結果は「いい子」と「悪い子」のリストに分かれて表示されます。
- もらえるアイテムも一緒に表示されます。
- いい子枠の例：museのトークン10億、GPU1枚、DDR5メモリ32GB、DAZNの解約ボタン、SuicaのB案 ほか
- 悪い子枠の例：ナフサ、クマ（・(ｪ)・）、Switch2の空箱、2025年の備蓄米、ビーリアルに載った機密文書、PHP入りの自作サーバー ほか
- ギフトをすると、「いい子」になる可能性が高くなります(50%)。
	- ギフトの場合は、何度でも引き直せます

### コンソールで管理できる

- パッケージに含まれるコンソール（`console.html`）で、リスナーの名簿と審判結果を確認・修正できます。

### エディターで編集できる

- おみくじBOT エディターで、審判の言葉やアイテム、表示を編集できます。

## インストール（Installation）

このパッケージは、前提として **おみくじBOT プラグイン** が必要です。審判結果の記録に使います。

- [わんコメにプラグインをインストールする](../../template/jp/installation/installation_PluginPage.md)

![installation_Package](../../template/jp/installation/installation_Package.md)

## つかいかた（Usage）

### 審判するには

1. わんコメを起動し、おみくじBOT プラグインを **ON** にします
	1. プラグインを使わなくても使用できますが、結果のみになります
2. このテンプレートを配信ソフトに読み込みます
3. リスナーがコメントすると、審判の結果がリストに表示されます

### 言葉や表示を編集するには

- パッケージに含まれるエディター（`editor.html`）を開くと、審判の言葉やアイテムを編集できます。

## よくある質問 (FAQ)

![faq_OneComme](../../template/jp/faq/faq_OneComme.md)

### Q. プラグインがないと使えませんか？

- 審判結果のリスト表示にはプラグインが必要です。プラグインが起動していない間は、リストは表示されません。

### Q. いい子になる確率は変えられますか？

- エディターで編集できます。

### Q. アイテムの文言は変えられますか？

- エディターで編集できます。文言の差し替えは自己責任の範囲でお願いします。

## トラブルシューティング (Troubleshooting)

![troubleshooting_OneComme](../../template/jp/troubleshooting/troubleshooting_OneComme.md)

### Q. コメントしてもリストに追加されません

- プラグインが **ON になっていない** 可能性があります。わんコメ側で、プラグインの状態を確認してください。

![](../../images/SantaHands-1797729805544.webp)

悪い子の靴下には、石炭が入れられるんだってさ。

## ライセンス（License）

### JSON データ

![license_PackageJson](../../template/jp/license/license_PackageJson.md)

- 本データは風刺・ジョーク・フィクションを目的としたものであり、現実の物品の入手・所持・使用や特定の行為・人物・団体を推奨・批判するものではありません。
- エンジン仕様を超える個別カスタマイズや改修には対応していません。

### アプリ本体（ジェネレーター・エディター・コンソール・プラグイン）

![license_App](../../template/jp/license/license_App.md)

## バージョン情報 (Version)

### ver.261220

- 新規作成

![version_ReleasesLink](../../template/jp/version/version_ReleasesLink.md)

![contact_Author](../../template/jp/contact/contact_Author.md)

<%* await tp.user.expandEmbeds(tp,'ja') %>
