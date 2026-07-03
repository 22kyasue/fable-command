# fable-command — ファブル司令塔

Claude Code 用のスキル。メインセッションを「司令塔」に固定し、実装の手はモデルを使い分けたサブエージェントに委任して、証拠ベースで検収しながら数時間規模の作業計画を回すための運転プロトコルです。

## 何をするものか

- **司令塔 (メインセッション) の役割を 4 つに限定** — 判定・設計・検収・不可逆操作。それ以外は委任
- **モデルルーティング表** — `coder` / `bulk` / `check` / `longContext` のティアでサブエージェントのモデルを使い分け。モデル名は表 1 箇所にだけ書くので、モデル改廃時も表 1 行の修正で済む
- **指示書テンプレート** — 派遣のたびに「読むべきファイル / 完了条件 / 検収物 / 中断条件」の 4 点セットを省略せず書く
- **証拠ベース検収** — 「コンパイルが通った」は不合格。テスト実出力・スクショ・実 URL で検収する
- **DISPATCH-LOG** — 派遣記録簿。セッションが切れても続きから運転再開できる

モデルルーティングの設計は [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router) の Router 設定 (シナリオキー → モデルの集約 + フォールバック連鎖) を参考にしています。

## インストール

このリポジトリを `~/.claude/skills/fable-command/` に配置するだけです:

```bash
git clone https://github.com/22kyasue/fable-command.git ~/.claude/skills/fable-command
```

Claude Code で「司令塔で回して」「モデルを使い分けて回して」と言うか、`/fable-command` で起動します。

## 前提条件

- Claude Code で Agent ツールの background 実行が使えること
- サブエージェントへの `model` 指定が使えるプラン (使えるモデルが違う場合は SKILL.md 本文 1.5 のルーティング表を自分の環境に合わせて書き換えるか、プロジェクトの状態ディレクトリに `ROUTING.md` を置いて上書き)

## ファイル構成

```
fable-command/
├── SKILL.md                      # 運転プロトコル本体 (振り分け・派遣・検収・記録)
└── references/
    └── BRIEF-TEMPLATE.md         # サブエージェントへの指示書テンプレート
```

## 補足

- 指示書テンプレートの最終報告は日本語指定になっています。別言語で運用する場合は BRIEF-TEMPLATE.md の該当行を書き換えてください
- 「ファブル」はメインセッションの呼び名にすぎません。メインセッションのモデルは何でも動きます

## License

MIT
