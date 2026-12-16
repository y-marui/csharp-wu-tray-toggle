---
description: "docs/ の更新案をローカル LLM に作らせるプロンプト集。architecture.md の更新用。"
---

# Docs Maintenance

ローカル LLM で `docs/` ファイルをメンテナンスするためのプロンプト集。

---

## Updating docs/architecture.md

```
src/ 配下のファイルを確認し、docs/architecture.md を最新の状態に更新してください。

手順：
1. src/ 配下の全 .cs ファイルを読む
2. docs/architecture.md を読む
3. 以下のフォーマットで上書き保存する：
   - ## Overview（3行以内）
   - ## Entry Points（エントリーポイントのみ）
   - ## Directory Structure（ディレクトリ一覧）
   - ## Key Dependencies（主要依存のみ・全列挙しない）

注意：ファイルレベルの詳細は記載しない。
```
