# MemoKit

Claude に作ってもらった図解つきの解説ページ（HTML）を、GitHub Pages で公開・蓄積するためのキットです。
**テンプレートリポジトリ** なので、「Use this template」から自分のリポジトリを作って使います。

> [!NOTE]
> **日本語のサイト向けです。** ページの `lang="ja"`・画面の文言・`memo.py` のメッセージ・スキルの規約・フォント（Noto Sans JP）は日本語前提です。

> [!WARNING]
> **公開したメモはインターネット上の誰でも読めます。**
> - メモ・一覧・クイズのほか、AI 向けの Markdown 版（`md/`・`llms.txt`）と Atom フィード（`feed.xml`）も公開され、検索エンジンや AI に読まれることがあります。
> - GitHub の無料プランでは Pages は公開リポジトリでしか使えないため、リポジトリ（原本・コミット履歴・設定）も公開になります。
> - 「さっきの説明をメモにして」（`memo-from-chat`）は会話の内容をそのままページにします。社外秘・個人情報・認証情報を含む会話はメモにしないでください。
> - 一度公開した内容は、消してもコミット履歴やキャッシュ、第三者の保存に残ることがあります。

## 目次

- [できること](#できること)
- [はじめかた](#はじめかた)
- [Claude に頼むとき](#claude-に頼むとき)
- [全文検索（Pagefind）](#全文検索pagefind)
- [アクセント色を変える](#アクセント色を変える)
- [必要なもの](#必要なもの)
- [仕組みと memo.py](#仕組みと-memopy)
- [ライセンス](#ライセンス)

## できること

| 機能 | ページ・ファイル | 概要 |
| --- | --- | --- |
| メモ一覧 | `src/index.html` | 一覧・**全文検索**・タグ絞り込み・ランダムクイズ |
| 全文検索 | `dist/pagefind/` | [Pagefind](https://pagefind.app/) の索引でメモの本文まで検索。抜粋つき・関連度順（[詳しく](#全文検索pagefind)） |
| クイズ | `src/quiz.html` | ランダム／カテゴリ別（複数可）の 10 問、制限時間つきのタイムアタック |
| 設定 | `src/settings.html` | アクセント色を試して、GitHub Actions でサイト全体に固定（[詳しく](#アクセント色を変える)） |
| ロードマップ（任意） | `src/roadmap.html` | 書いたメモ・これから書くテーマのチェックリスト。`roadmap: true` で有効 |
| Atom フィード | `feed.xml` | 新しいメモをフィードリーダーで追える |
| AI 向け Markdown 版 | `md/`・`llms.txt` | 公開 URL を渡せば、リポジトリを繋いでいない会話でも Claude が過去のメモを読める |

### 基本の考え方

- **原本と公開物を分ける**: `src/` には手で書く原本だけを置きます。`python3 scripts/memo.py build` が公開用のサイト一式を `dist/` に書き出し、GitHub Actions がそれを GitHub Pages に公開します。`dist/` はコミットしません。
- **設定は 1 か所**: サイト名・リポジトリ・色などは `memo.config.json` に書きます（コードやスキルには直接書かない）。
- **公開 URL**: `src/CNAME` があればその独自ドメイン、なければ `https://<owner>.github.io/<name>/`。`python3 scripts/memo.py url` で確認できます（OGP の URL もここから決まります）。

テンプレートのままだと、サイト名 `MemoKit`・サンプルのメモ 2 本（`src/sample*.html`）・プレースホルダの画像が入っています。

## はじめかた

### 1. テンプレートからリポジトリを作る

「Use this template」→「Create a new repository」で作り、手元に clone します。

### 2. サンプルを消す

```bash
# サンプルのメモ
find src -maxdepth 1 -name '*.html' \
  ! -name index.html ! -name quiz.html ! -name settings.html ! -name roadmap.html -delete
# 生成物（build で作り直す）
rm -rf dist
```

### 3. `memo.config.json` を書き換える

```json
{
  "site_name": "MyNotes",
  "description": "Claude に作ってもらった解説ページの置き場",
  "llms_description": "Claude に作ってもらった解説ページの集まり。各リンク先は本文を Markdown にしたもので、元のページへの URL も含む。",
  "repository": "alice/my-notes",
  "branch": "main",
  "utc_offset_hours": 9,
  "quiz": true,
  "roadmap": false,
  "strict_parts": false,
  "branding": { "accent": "#00d4ff", "accent_light": "#0077b6", "theme": "dark" }
}
```

| 項目 | 既定 | 説明 |
| --- | --- | --- |
| `repository` | — | 自分の `owner/name`。テンプレートの値（`repo/sample`）のままだと `build` が警告します |
| `branch` | — | デフォルトブランチ（原本を置く場所・スキルの push 先） |
| `quiz` | `true` | `false` にすると、クイズのページ・問題データ・各メモのクイズ表示・ランダムクイズを作らず、スキルもクイズを書きません |
| `roadmap` | `false` | `true` にするとロードマップのページとナビのリンクを出します。項目は `src/roadmap.html` の `ROADMAP` に書き、メモを公開すると自動でチェックが付きます（[詳しく](memo-detail.md#ロードマップオプション)） |
| `strict_parts` | `false` | 共通部品（関連メモ・参考・補足・凡例・表の箱）の形を lint で強制するか |
| `branding.accent` / `accent_light` | — | ダーク／ライトモードのアクセント色。全ページと画像に反映。`accent_light` を省くと `accent` から自動で作ります |
| `branding` のそのほか | — | `title`・`tagline`・`url`・`mark`・`icon`・`theme` は画像用。空欄はサイト名などから埋まります（[詳しく](memo-detail.md#サイトごとの設定memoconfigjson)） |

書き間違い（JSON の書式・型・範囲）があると、`memo.py` の実行時にどこをどう直すかを示して止まります。

### 4. 作り直して確かめる

```bash
python3 branding/render.py                 # アイコン・OGP 画像を設定から作り直す（要: 必要なもの）
python3 scripts/memo.py build              # dist/ に公開用のサイト一式を生成（src/ は書き換えない）
python3 -m http.server -d dist             # http://localhost:8000/ で表示を確かめる
python3 -B -m unittest discover -s tests   # テスト
```

原本の変更（と作り直した画像）をコミットして push します。

### 5. GitHub の設定

1. **Pages**: Settings → Pages → Source を「GitHub Actions」にする。
2. **最初のデプロイ**: そのあと push する（または Actions の `Deploy MEMO` を「Run workflow」で実行する）と公開されます。

- **Actions の権限**: Workflow permissions は既定の「Read repository contents」のままで OK。書き込みが要るジョブには、ワークフローの中でそのジョブにだけ権限を付けています。
- **独自ドメイン**: Settings → Pages → Custom domain に入れて DNS を設定し、同じドメインを `src/CNAME` に 1 行書いて push します。
- **dist ブランチから移る場合**: Source を「GitHub Actions」に切り替え、`memo.config.json` の `deploy_branch` と dist ブランチを消してかまいません。

## Claude に頼むとき

「〜の図解ページを作って」「この HTML をメモに入れて」「さっきの説明をメモにして」のように頼めば、`.claude/skills/` から Claude が合うスキルを選んで、作成・登録・ファクトチェック・参照・ロードマップ・仕組みの修正をします（対応表: [`.claude/skills/ROUTING.md`](.claude/skills/ROUTING.md)）。

| 使う場所 | 準備 |
| --- | --- |
| Claude Code／リポジトリを繋いだ claude.ai の会話 | 新しい会話の最初に「`<owner>/<name>` リポジトリで作業して」と伝える |
| claude.ai のアプリ | `build` が作る入口スキル `dist/entry-skill/SKILL.md`（公開サイトの `/entry-skill/SKILL.md`）をアプリのスキルとして登録する。設定を変えたら貼り直す |

入口スキルは「このリポジトリを取ってきて、ここのスキルに従う」だけのもので、手順やデザイン規約はアプリ側に書きません。

## 全文検索（Pagefind）

トップページの検索欄は、タイトルや説明だけでなく **メモの本文まで** 全文検索できます。

- [Pagefind](https://pagefind.app/) で作った静的な索引（`dist/pagefind/`）を使うので、サーバーや外部の検索サービスは要りません。
- 結果は関連度の順に、一致した箇所の抜粋（ハイライトつき）と一緒に並びます。
- 全角・半角や大文字・小文字の違いはそろえ、空白で区切った語はすべてを含むものを探します。タグ絞り込みとも組み合わせられます。
- `?q=検索語&tag=タグ` を付けて開くと、その検索の状態で開きます（例: `https://alice.github.io/notes/?q=docker セキュリティ&tag=インフラ`）。ブラウザのサイト内検索に `公開URL/?q=%s` を登録すれば、アドレスバーから引けます。

**索引はデプロイのときに GitHub Actions（`Deploy MEMO`）が自動で作る** ので、ふだんは何もしなくてかまいません。`memo.py` を標準ライブラリだけで動かすため、`build` 自体は索引を作りません。

手元で全文検索を試すときは、Node.js を入れて次のように作ります。

```bash
npm ci
python3 scripts/memo.py build && npm run search-index
python3 -m http.server -d dist
```

索引が無いとき（`build` だけしたときや `memo.py preview` の 1 枚版）は、タイトル・説明・タグからの検索に自動で切り替わります。

## アクセント色を変える

見出し・強調・リンクの色は、公開したサイトの設定ページ（トップページのいちばん下の「設定」）から変えられます。

1. 設定ページで候補から選ぶか、自分で色を決める（ダーク・ライトでの見え方とコントラスト比が出ます）。
2. 「GitHub で固定する」で Actions の `Set accent color` を開き、表示された `accent`・`accent_light` を貼って「Run workflow」。
3. Actions が `memo.config.json` と画像を書き換えてコミットし、サイトを作り直して公開します（3〜5 分。画像を作り直さなければ 1〜2 分）。

- 実行できるのはリポジトリに書き込み権限がある人だけです（閲覧者は色を試せるだけ）。
- 手元なら `python3 scripts/memo.py accent '#3ddc97' '#0f7a50'` で設定を書き換えて push しても同じです。画像も揃えるなら `python3 branding/render.py` も実行してコミットします。

## 必要なもの

| 用途 | 必要なもの |
| --- | --- |
| `scripts/memo.py`（登録・点検・生成）とテスト | Python 3.8 以上（標準ライブラリのみ）、git |
| 公開 | GitHub Pages（Source は GitHub Actions）、GitHub Actions |
| 全文検索の索引を手元で作る（`npm run search-index`）・JS のテスト（`npm test`） | Node.js 22.12 以上（22・24・26 などの偶数の版）。公開用の索引は Actions が作るので、手元で試すときだけ |
| アイコン・OGP 画像の生成（`branding/render.py`。設定を変えたときだけ） | `pip install -r branding/requirements.txt`、`python3 -m playwright install chromium`、フォント Noto Sans CJK JP・DejaVu Sans Mono（Ubuntu: `apt install fonts-noto-cjk fonts-dejavu-core`） |
| ページの表示（閲覧者側） | Google Fonts（Noto Sans JP・JetBrains Mono）を読み込みます。読めなければシステムのフォント。メモによっては cdnjs のライブラリを使います（[memo-style](.claude/skills/memo-style/SKILL.md)） |

## 仕組みと memo.py

ファイル構成、`memo.py` のコマンド、`build` が作るもの、設定の全項目、プレビュー、GitHub Actions は、図つきで [memo-detail.md](memo-detail.md) にまとめています。Claude が仕組みを直すときの説明は [`.claude/skills/mechanism/`](.claude/skills/mechanism/INDEX.md) にあります。

メモ（中身）と仕組みは分けてあり、仕組みは本物のメモがなくても動きます（テストは `tests/fixtures/` のサンプルで動く）。残すもの・消すものは [memo-detail.md の「このキットから始める」](memo-detail.md#このキットから始める) を見てください。

## ライセンス

[MIT License](LICENSE)。テンプレートから作ったリポジトリにもそのまま入ります。

仕組み（スクリプト・スキル・テンプレートなど）は、著作権表示を残せば自由に改変・再配布できます。自分のメモ（`src/` の中身）を MIT にしたくない場合は、README などに別に書いてください（例: 「`src/` のメモは CC BY 4.0」「メモの著作権は作者に帰属」）。
