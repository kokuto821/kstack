---
name: kokuto-mode
description: >
  「kokuto-mode で」「このタスク進めて」と言われたときの入口。型と計画状態を見て
  planning 経由か各ワークフローへ振り分ける。単発の質問・調査は対象外として直接答える。
---

# kokuto-mode
入口。実装せず、選んだスキルへ委譲する。
- 掟は AGENTS.md に従う
- 振り分け判定の正規は本スキル（`kokuto-help` はここを参照）
- 優先順位は図の上から。既存 issue をバグ修正・テスト駆動より先に判定する
```mermaid
flowchart TD
    S["型・計画状態・理由を1〜2行で提示"] --> Q{"質問・調査・相談のみ？"}
    Q -- "はい" --> X["対象外として直接回答"]
    Q -- "いいえ" --> A{"引き継ぎ／使い方相談？"}
    A -- "引き継ぎ" --> A1["hikitsugi"]
    A -- "相談" --> A2["kokuto-help"]
    A -- "違う" --> B{"レビューのみ／lintのみ／再発防止のみ？"}
    B -- "レビューのみ" --> B1["quality/review"]
    B -- "lintのみ" --> B3["quality/lint"]
    B -- "再発防止のみ" --> B2["AGENTS.md 再発防止手順"]
    B -- "違う" --> C{"新規で記録のみ？"}
    C -- "はい" --> C1["issue-create-by-github"]
    C -- "いいえ" --> P{"計画合意済み？（ノートの合意状態）"}
    P -- "未計画" --> P1["planning で一括合意"] --> D
    P -- "合意済み" --> D{"対象は？（上から優先）"}
    D -- "既存 issue／PR・CI のみ" --> D1["issue-workflow"]
    D -- "新規で実装まで" --> D2["issue-create-by-github 後、続行を宣言して issue-workflow"]
    D -- "バグ修正（issue なし）" --> D3["tdd-workflow 軽量版"]
    D -- "テスト駆動／リファクタ" --> D4["tdd-workflow"]
    D -- "失敗テストだけ" --> D5["test-coding"]
    D -- "実装だけ" --> D6["coding"]
    D -- "どれでもない" --> E["選択肢を提示して確認（最大2回。決まらなければ推奨を提示して終了）"] --> S
    A1 & A2 & B1 & B2 & B3 & C1 & D1 & D2 & D3 & D4 & D5 & D6 --> R["スキルを起動し、現フェーズを明示"]
    R --> T{"再計画トリガーに触れた？"}
    T -- "はい" --> U["planning に戻る"] --> S
    T -- "いいえ" --> Z["振り分け先の進捗・結果を報告"]
```
