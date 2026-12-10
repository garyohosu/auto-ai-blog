# auto-ai-blog

> 運用設定: 記事生成はローカルのChatGPTログイン済みCodex CLIのみを使用します。
> 従量課金API・Claudeへのフォールバック・画像生成APIは使用しません。
> GitHub Actions上の記事生成は停止し、OpenClawの定期ジョブで実行します。

AI副業ブログの完全自動運営システム。
ローカルPCのCLIツール（Codex CLI / Claude Code）から定額で動かせます。

## 公開サイト

- **ブログ**: https://garyohosu.github.io/auto-ai-blog/
- **GitHub**: https://github.com/garyohosu/auto-ai-blog

---

## ローカル実行（メインの使い方）

### 必要なもの

| ツール | 用途 | 入手先 |
|-------|------|--------|
| **Node.js** v18以上 | オーケストレーター実行 | https://nodejs.org |
| **Git** | commit / push | https://git-scm.com |
| **gh CLI** | GitHub操作（Issue作成等） | https://cli.github.com |
| **claude CLI** | 記事テキスト生成（優先） | `npm install -g @anthropic-ai/claude-code` |
| **Codex CLI** | 記事テキスト生成（優先） | `npm install -g @openai/codex` |

> CLIツールはいずれか1つあれば動きます。両方なければテンプレート記事が生成されます。

### 環境変数（オプション）

```bash
# OpenAI Images で画像生成する場合（任意・Codex用キーとは別）
export OPENAI_IMAGES_API_KEY="sk-..."
```

> **テキスト生成**は Codex CLI のログイン済みセッションで実行します。GitHub Actionsでは `OPENAI_API_KEY` Secret が必要です。
> **画像生成**は `OPENAI_IMAGES_API_KEY` がある場合だけOpenAI Imagesを使い、未設定または失敗時はプレースホルダー画像を使います。
> どちらも未設定の場合は 1×1 のプレースホルダー画像が使われます。

### 実行手順

```bash
# リポジトリをクローン済みの場合
cd C:/PROJECT/auto-ai-blog

# 通常実行（記事生成 → git push → Jekyll 自動デプロイ）
bash run-local.sh

# 動作確認用（git push を行わないドライラン）
bash run-local.sh --no-push
```

実行後、GitHub Actions の `jekyll-pages.yml` が push をトリガーに自動でデプロイします。

---

## Codex CLI からのキック

Codex CLI（OpenClaw）から以下のように指示することで自動実行できます。

```
bash run-local.sh
```

または Codex に「ブログ生成スクリプトを実行して」と伝えると `run-local.sh` を呼び出します。

---

## LLM 優先順位

### テキスト生成（記事本文）

```
1. codex exec       ← Codex CLI（ChatGPTログインまたはActions Secret）
2. claude --print   ← Claude Code CLI（月額定額）
3. OpenAI API       ← OPENAI_API_KEY があれば（従量課金・フォールバック）
4. テンプレート記事  ← すべて失敗した場合
```

### 画像生成（ヒーロー画像・記事内画像）

```
1. OpenAI API       ← OPENAI_API_KEY があれば（gpt-image-1）
2. 1×1 PNG モック   ← 未設定またはAPI失敗の場合
```

---

## エージェントパイプライン

```
orchestrator.js
  ├── 1. ceo      戦略決定（どのクラスターに注力するか）
  ├── 2. seo      キーワード選定（KEYWORD_POOL から未投稿を選ぶ）
  ├── 3. writer   記事本文生成（CLI → API → テンプレート）
  ├── 4. designer ヒーロー画像・インライン画像生成
  ├── 5. linker   内部リンク解決・関連記事追加
  ├── 6. editor   品質チェック（文字数・比較表・FAQ等）
  └── 7. analyst  メトリクス記録・ログ保存
```

Editor が却下した場合は writer → designer → linker → editor を最大3回リトライします。

---

## キーワードプールの補充

記事ネタは `ve/run.js` の `KEYWORD_POOL` 配列で管理しています。

```javascript
// ve/run.js
const KEYWORD_POOL = [
  { slug: "your-article-slug", title: "記事タイトル", tags: ["タグ1", "タグ2"] },
  // ...
];
```

残り5件以下になると GitHub Issue が自動作成されます。

---

## ディレクトリ構成

```
auto-ai-blog/
├── run-local.sh          # ローカル実行エントリーポイント ★
├── ve/
│   ├── orchestrator.js   # エージェントパイプライン制御
│   ├── run.js            # レガシー単体実行スクリプト
│   ├── context.json      # エージェント間の共有状態
│   ├── ceo/run.js
│   ├── seo/run.js
│   ├── writer/run.js     # テキスト生成（CLI優先）
│   ├── designer/run.js   # 画像生成（OpenAI → モック）
│   ├── linker/run.js
│   ├── editor/run.js
│   └── analyst/run.js
├── _posts/               # 生成された記事（Jekyll）
├── assets/images/        # 生成された画像
├── .github/workflows/
│   ├── jekyll-pages.yml  # push → 自動デプロイ
│   ├── generate.yml      # Codex CLIで記事生成（schedule / 手動）
│   └── daily.yml         # 既存記事の後処理
└── _config.yml
```

---

## エージェント構成

| ID | 役割 | 担当 |
|----|------|------|
| VE-001 | CEO | 戦略統括 |
| VE-002 | SEO Specialist | キーワード分析 |
| VE-003 | Writer | 記事執筆 |
| VE-004 | Designer | OGP画像作成 |
| VE-005 | Linker | 内部リンク最適化 |
| VE-006 | Editor | 品質管理 |
| VE-007 | Analyst | データ分析 |
| VE-008 | Marketer | SNSマーケティング（将来実装） |

## 技術スタック

- **フレームワーク**: Jekyll (GitHub Pages)
- **記事生成**: Codex CLI（ChatGPTログイン／Actions Secret）
- **画像生成**: OpenAI Images API（任意）
- **デプロイ**: GitHub Actions（push トリガー）
- **分析**: Google Analytics 4

## ライセンス

記事コンテンツ: © 2026 garyohosu (hantani)
システムコード: MIT License

## 作者

- **X (Twitter)**: [@garyohosu](https://x.com/garyohosu)
- **note**: [garyohosu](https://note.com/garyohosu)
- **GitHub**: [garyohosu](https://github.com/garyohosu)
