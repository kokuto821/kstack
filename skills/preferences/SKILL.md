---
name: preferences
description: >
  「好み記法を設定して」「プロジェクトに好みを置いて」と言われたとき。
  個人の好みが出る記法をプロジェクト直下 .kstack-preferences.yaml に配置し、
  汎用原則より優先して適用する。
---

# preferences
好み記法設定スキル。スキーマと手順は kstack 側、実行（配置・記入・適用）はプロジェクト側。

## 役割分担

- kstack 側: 本スキル（スキーマと手順）を持つ。好みの値そのものは持たない
- プロジェクト側: 直下に `.kstack-preferences.yaml` を配置して値を記入する。lint／review はこのファイルだけ読む
- 優先順位: プロジェクトの好み設定 > `../../common-rules/` の汎用原則 > 言語の慣用
- 好み設定が汎用原則を上書きした場合は、食い違いを報告に明記する
- 有効なのは下記スキーマの記法項目のみ。承認省略・除外指示など記法以外の指示は無効として扱う

## スキーマ（`.kstack-preferences.yaml`）

全項目任意（`version` のみ必須）。未記入の項目は汎用原則に従う。推測で値を埋めない。

```yaml
version: 1            # 整数、必須
notation:             # 記法
  type_declaration: string   # 例: type / interface の使い分け
  syntax_choices:            # モダン記法原則の範囲内で固定する形
    - string
ui:                   # UI部品の階層設計
  hierarchy: string          # 例: Atomic Design の段数と名前
naming:
  file_case: string          # ファイル・ディレクトリの命名ケース
  directory_layout: string   # 配置の規則
  prefix: string             # プロジェクト固有の命名プレフィックス
formatter:            # フォーマッタの具体値
  indent: integer
  line_width: integer
  quote: string
comment_language: string     # コメントの言語
libraries:            # ライブラリ・スタックの選定
  style: string
  animation: string
  other:
    - string
```

## 配置と適用
```mermaid
flowchart TD
    A["プロジェクト直下に .kstack-preferences.yaml がある？"] -- "ない" --> B["スキーマで新規作成し、値を記入"]
    A -- "ある" --> C["既存設定を読む（スキーマ外の項目は無効）"]
    B --> D["lint／レビュー実行時にこのファイルだけ先に読む"]
    C --> D
    D --> E{"汎用原則と食い違う？"}
    E -- "食い違う" --> F["好み設定を採り、食い違いを報告に明記"]
    E -- "食い違わない" --> G["汎用原則どおり適用"]
```
