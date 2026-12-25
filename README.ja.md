# free-alternatives

[English](README.md) | 日本語 | [繁體中文](README.zh-Hant.md)

ツール名やアプリの種類を渡すと、GitHub から無料の代替を探して比較表で返すエージェントスキルです。気になったツールは、コードと既知の脆弱性の確認や、インストールも任せられます。

## 使い方

| 目的 | 入力 |
|---|---|
| 無料の代替を探す | `/free-alternatives Notion` |
| 条件を言葉で加える | `/free-alternatives Notion Win11 オフライン` |
| 商用利用も無料のものだけ | `/free-alternatives Notion -b` |
| 件数を変える（既定は最大 5 件） | `/free-alternatives Notion 8` |
| 一つのツールのコード、追跡、既知の脆弱性を確認 | `/free-alternatives BleachBit -d` |
| アプリ、エージェントスキル、MCP（Model Context Protocol）サーバー、プラグインをインストール | `/free-alternatives BleachBit -install` |
| ヘルプ | `/free-alternatives -h` |

同じチャットで一度使ったあとは、オプションを付ければ `BleachBit -d` のようにコマンドを省略できます。直近の比較表の番号を使って、`1 -d` や `2 -install` と入力することもできます。新しいチャットでは、もう一度 `/free-alternatives` から始めてください。

### `-install` でインストールする

エージェントは、ツールがすでに入っているかを確認し、GitHub の README にある手順を読んでインストールし、結果を検証します。ツール名の代わりに GitHub の URL も使えます。

選択肢があるとき、先に別のツールが必要なとき、管理者権限や設定の上書きなど承認が必要なときは、選択肢を示して回答を待ちます。API キーやパスワードは、チャットではなくご自身で設定ファイルなどに入力してください。

## 選ぶ基準

- 個人利用が無料で、主要機能に期間制限がない
- スター 1,000 以上、または公開 12 か月以内で急上昇中
- マルウェアの報告、既定で有効な第三者への追跡、未修正の重大な脆弱性があるものは除外

比較表ではコードを確認しません。インストール前に `-d` で確認してください。

## インストール

### Claude Code

```bash
git clone https://github.com/KEI-KWAN/free-alternatives.git
mkdir -p ~/.claude/skills
cp -r free-alternatives/skills/free-alternatives ~/.claude/skills/
```

### Claude アプリ

`skills/free-alternatives` フォルダーを ZIP にして、スキルの設定画面からアップロードします。

### その他の AI エージェント

共通の `SKILL.md` 形式を使っているため、Codex、Cursor、Gemini CLI、GitHub Copilot などにもインストールできます。Node.js を入れた環境で次を実行します。

```bash
npx skills add KEI-KWAN/free-alternatives
```

`skills/free-alternatives` フォルダーを、お使いのエージェントのスキル用フォルダーにコピーする方法もあります。

| エージェント | 最初の入力 |
|---|---|
| Claude Code、Cursor | `/free-alternatives Notion` |
| Codex | `$free-alternatives Notion` |
| その他 | 「free-alternatives を使って Notion の代替を探して」と言葉で頼む |

## 必要なもの

- ターミナルのコマンド実行と Web 検索ができる AI エージェント
- Bash シェル。Windows では Git Bash または WSL（Windows Subsystem for Linux、Windows 上の Linux 環境）を使います
- `gh`：GitHub CLI（Command Line Interface、コマンドラインインターフェース）、ログイン済み。ない場合は Web 検索で代用します
- `curl`
- `-d` を使う場合：`git` と `rg`（ripgrep）
- `-install` を使う場合：対象のツールが必要とするもの。足りないものは、インストール前に表示します

## 注意

- `-d` はソースコードを読むだけの静的な確認で、完全な監査ではありません。配布されているインストーラーや依存ライブラリは対象外です。
- `-install` は `-d` の確認をすべて行うわけではありません。よく知らないツールは、先に `-d` で確認してください。
- 結果は AI（Artificial Intelligence、人工知能）が作成します。導入前に公式情報も確認してください。

## ライセンス

[MIT](LICENSE)
