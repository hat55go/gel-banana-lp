# CLAUDE.md — gel-banana-lp (合同会社 Gel-banana コーポレート/LP)

このリポジトリは **Gel-banana の会社HP（ランディングページ群）** です。
全社共通の前提は `~/.claude/CLAUDE.md` を参照。ここには **このリポジトリ固有のルール**だけを書く（こちらが優先）。

---

## このサイトは何か

- 合同会社 Gel-banana の DX 支援系ランディングページ集
- 静的サイト（HTML + インライン CSS 中心、ビルド工程なし）

## 公開の仕組み（重要）

- **GitHub Pages** が配信。ソースは **`main` ブランチの直下（`/`）**
- 公開URL: https://hat55go.github.io/gel-banana-lp/
- カスタムドメイン（CNAME）は未設定
- **`main` に入った内容＝即本番公開**。staging 環境は無い

## ワークフロー（このリポジトリの決めごと）

`main` への直 push は禁止。必ず PR を挟む:

1. `git switch -c feature/<変更内容>` でブランチを切る
2. 編集 → commit（メッセージは英語・Conventional Commits 風: `feat:` `fix:` `docs:` 等）
3. `git push -u origin feature/<...>`
4. `gh pr create` で PR 作成 → 自分でレビュー
5. マージした瞬間に Pages が再ビルドして公開される

> 理由: main 直下が即公開のため、確認のワンクッションを必ず置く。

## ディレクトリ構成

| パス | 内容 |
|---|---|
| `index.html` | トップページ |
| `subsidy-simulator/` | 補助金シミュレーター LP（`index.html` + 事例写真・assets） |
| `saas-development/` | SaaS 開発 LP |
| `tools/` | 各ツールのまとまり（`paper-digitize` / `saas-development` / `subsidy-simulator`） |

## 編集時の注意

- 静的HTMLなので、編集後はブラウザでローカルファイルを開けば即確認できる（サーバー不要）
- 画像は `.jpg` と `.png` が併存しているものがある。差し替え時はどちらが参照されているか HTML を確認
- 公開サイトなので、秘密情報（APIキー・個人情報）を絶対に書き込まない
