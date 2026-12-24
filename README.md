# kstack
Kokuto の開発ワークフロー集。
- 範囲: 計画（`planning` の grilling で一括合意）→ 実行 → 検証を kstack 内で完結させる
- 形式: `AGENTS.md` + `skills/` + `quality/`。詳細は `AGENTS.md`。優先順位は kstack > pstack、承認は不可逆・外部公開のみ

## 使い方

- **入口**: `kokuto-mode` が、未計画なら `planning` 経由で、計画済みなら各ワークフローへ振り分ける
- **単体呼び出し**: 使いたいスキルを直接指定する（例: 「planning で方針決めて」「tdd-workflow で進めて」）
- **相談**: どれを使えばいいか分からなければ `kokuto-help` に聞く

## スキル一覧

| スキル | 内容 |
|--------|------|
| `kokuto-mode` | 入口。タスク→ワークフロー振り分け（判定の正規） |
| `kokuto-help` | どのスキルを使うか相談、次に送るプロンプト案 |
| `planning` | grilling で計画を一括合意 |
| `issue-create-by-github` | issue 化すべきかの判断から issue 本文作成まで |
| `issue-workflow` | 既存 issue 1件をブランチから PR まで進める統括 |
| `tdd-workflow` | List→Red→Green→Refactor→Commit の統括（バグ修正の軽量版含む） |
| `test-coding` | テスト観点洗い出しから失敗するテスト（Red）の実装まで |
| `coding` | 実装委譲先の単一入口 |
| `hikitsugi` | 新チャットで再開できる引き継ぎメモを作成 |
| `quality/lint` | lint 実行と機械判定項目の確認 |
| `quality/review` | 独立レビュー（観点は `quality/rules/`） |
| `quality/preferences` | 好み記法設定の雛形。実行・適用はプロジェクト側 |
