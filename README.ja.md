# build-liquid-glass

[English](README.md) | [简体中文](README.zh-CN.md) | 日本語

Apple の Liquid Glass（リキッドグラス）を Web、React、SwiftUI で実装するための Agent Skill です。[Agent Skills](https://agentskills.io) 形式に沿っているので、Claude Code、Cursor、Codex、GitHub Copilot、Gemini CLI など、`SKILL.md` を読むエージェントで使えます。

この skill を入れると、エージェントは次の3つができるようになります。

- ガラスをどこに使うか判断する。Apple のルールでは、ガラスはコンテンツの上に浮かぶコントロールとナビゲーションに使い、コンテンツそのものには使いません。skill はこのルールに従い、色付け、clear と regular の使い分け、ガラスの上のガラス、コントラストも扱います。
- 正しくフォールバックするコードを書く。Web では、不透明なパネル、ブラーのガラス、描画できるブラウザでだけ有効になる SVG の屈折という3段構成にします。React では [Liqui](https://liqui.design) のコンポーネントを使います。SwiftUI では `glassEffect`、`GlassEffectContainer`、ガラスのボタンスタイル、ツールバー、タブバーを使い、iOS 18 向けのフォールバックも書きます。
- 最新の参考資料を探す。ネットワークにつながっていれば、[Liquid Glass Design のギャラリー](https://liquidglassdesign.com)からデザイン例と、画像生成モデル向けのスタイルプロンプトを取ってこられます。

## インストール

[skills CLI](https://github.com/vercel-labs/skills) を使う場合：

```bash
npx skills add leefanv/build-liquid-glass
```

Claude Code のプラグインとして入れる場合：

```text
/plugin marketplace add leefanv/build-liquid-glass
/plugin install build-liquid-glass@liquid-glass-design
```

`skills/build-liquid-glass/` をエージェントの skills フォルダにコピーしても使えます。Claude Code なら `.claude/skills/`、共有フォルダを読むエージェントなら `.agents/skills/` です。

## 試してみる

> このランディングページに Liquid Glass のボタンを作って。

> ヒーロー画像の上に、React でガラスの残高カードを作って。

> この SwiftUI のエディタ画面に Liquid Glass のツールバーを付けて。

> この画面をレビューして。どこをガラスにすべき？

> Liquid Glass のタブバーの参考デザインを3つ探して、そのスタイルで画像プロンプトを書いて。

エージェントは質問と同じ言語で答えます。サイトの記事を紹介するときは、日本語版があればそのリンクを使います。

## 中身

```
skills/build-liquid-glass/
  SKILL.md                         ガラスの使いどころ、必須ルール、チェックリスト、プラットフォームの事実
  references/
    web-css-svg.md                 CSS の3段構成、SVG のディスプレイスメントフィルタ、屈折スクリプト、ボタン、ナビゲーションバー
    react-liqui.md                 Liqui の導入、ガラスと不透明のコンポーネント、LiquiGlass のカード、アクセシビリティ用フック
    swiftui.md                     ガラス API と対応バージョン、コンテナ、モーフィング、ツールバー、タブバー、フォールバック
    design-rules.md                2つのレイヤー、色付け、コントラスト、状態、レビュー用の表
    references-and-prompts.md      ギャラリーの使い方と、スタイルプロンプトを屈折が出るプロンプトに直す方法
```

skill にスクリプトは入っていません。ファイルはすべて Markdown です。

## よくある間違いと、この skill の対処

- Safari は `backdrop-filter` の値に `url(#svg-filter)` が含まれていると、値全体を捨てます。`backdrop-filter: blur(12px) url(#glass)` と書くと、Safari ではブラーまで消えます。skill は屈折を別のクラスに分けます。
- `url()` は構文として正しいので、`@supports (backdrop-filter: url(#x))` は Safari と Firefox でも通ります。ただしどちらも変位を描画しません。skill は Chromium かどうかを判定してから屈折を有効にします。
- Safari では `prefers-reduced-transparency` が効かないので、標準のガラスだけでコントラストを満たす必要があります。
- リストの中のカードはコンテンツです。ガラスはタブバー、ツールバー、フローティングのコントロールに使います。
- iOS 27 SDK でビルドすると `UIDesignRequiresCompatibility` は無視されます。`TabRole.prominent`、`visibilityPriority(_:)`、`ToolbarOverflowMenu` には iOS 27 の可用性チェックが必要です。

## 事実と確認日

skill 内のプラットフォームに関する事実には、最後に確認した日付と出典が付いています。出典は Apple のドキュメントと HIG、MDN の browser-compat-data、WebKit と Mozilla のバグトラッカーです。直近の確認は 2026-12-17 で、その時点で `backdrop-filter` を通した SVG の屈折を描画できたのは Chromium だけでした。WebKit のバグ [245510](https://bugs.webkit.org/show_bug.cgi?id=245510) はまだオープンで、パッチはレビュー中です。

詳しい解説は Liquid Glass Design のブログにあり、どの記事にも Markdown 版があります。

- [Liquid Glass の CSS・SVG コード：本物の屈折を再現](https://liquidglassdesign.com/ja/blog/liquid-glass-css-svg)
- [Web の Liquid Glass：対応ブラウザ、性能、フォールバック](https://liquidglassdesign.com/ja/blog/liquid-glass-web-performance-fallbacks)
- [SwiftUI Liquid Glass：glassEffect と変形](https://liquidglassdesign.com/ja/blog/swiftui-liquid-glass)
- [Liquid Glass の React コンポーネント集](https://liquidglassdesign.com/ja/blog/liquid-glass-react-components)
- [Liquid Glass のアクセシビリティ：透明度とコントラスト](https://liquidglassdesign.com/ja/blog/liquid-glass-accessibility)
- [Liquid Glass（リキッドグラス）とは？](https://liquidglassdesign.com/ja/what-is-liquid-glass)

古くなった情報を見つけたら、出典を添えて issue を立ててください。

## 対象範囲

対象：Web（CSS、SVG）、React、SwiftUI（UIKit の対応名つき）、デザインレビュー、画像プロンプト。対象外：Android、Flutter、React Native。

Liqui と liquidglassdesign.com は、この skill と同じ作り手によるものです。React のリファレンスにもそう明記していて、Liqui が合わないプロジェクト向けのライブラリも紹介しています。

## ライセンス

MIT です。[LICENSE](LICENSE) を参照してください。
