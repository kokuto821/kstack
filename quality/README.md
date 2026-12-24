# quality
lint・レビュー・汎用規約の領域。入口は `kokuto-mode` のみで、振り分け先として使う。単体呼び出しも可。

## 構成

| パス | 内容 |
|------|------|
| `../skills/lint/SKILL.md` | lint 実行。既存 linter 実行＋機械判定項目の確認 |
| `../skills/review/SKILL.md` | 独立レビュー。観点は `rules/` を参照 |
| `../skills/preferences/SKILL.md` | 好み記法設定。雛形は kstack、実行・適用はプロジェクト側 |
| `rules/coding.md` | 実装規約（原則＋レビュー観点） |
| `rules/test.md` | テスト規約と哲学 |
| `rules/lint.md` | 機械判定項目のみ |
| `rules/domain.md` | 領域判定と委譲 |

## 優先順位

1. プロジェクト側の好み記法設定（`preferences` で配置したもの）
2. `quality/rules/` の汎用原則
3. 言語・フレームワークの慣用

- 機械判定できる規則は linter 設定で強制し、レビュー観点に入れない
- レビュー観点は文脈判断が要る項目だけに絞る
- 好み設定と汎用原則が食い違う場合は好み設定を採り、食い違いを報告に明記する
