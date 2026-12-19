# Personal AI Agent Operations

Design patterns for operating a personal AI agent in daily life: governance,
verification, and automation that stays under human control.

This is not a prompt collection. It documents how I design, run, and improve
a personal AI agent that works across my calendar, messages, notes, and the
web — and, more importantly, how I keep it accurate, bounded, and useful
over months of daily use.

> すべての事例は個人情報を除いて抽象化しています。実データ・実名・金額・
> 予定の詳細は公開していません。

## これは何か

個人用AIエージェントを「便利なチャット」で終わらせず、毎日回る仕組みとして
運用するための設計記録です。主役はAIそのものではなく、

- どこまで自動でやってよいか（承認ゲート）
- 結果をどう検証するか（確認してから「できた」と言う）
- 失敗をどうルールに変えるか（改善ループ）

という運用設計のほうです。

## Design principles / 設計原則

1. **Human approval gates** — 送信・申込・購入・削除のような外向きの行動は、
   必ず人間が承認してから実行する。提案と実行を分ける。
2. **Verify before claiming** — 「追加した」「送った」と言う前に、保存・送信
   結果を読み戻して確認する。確認できないものは、できていないものとして扱う。
3. **Every automation has a stop condition** — 定期タスクには「いつやる /
   何をやる / 通知する条件 / 止める条件」の4点を必ず揃える。止められない
   自動化は作らない。
4. **Memory with correction** — 長期メモリは事実・好み・決定だけを残し、
   訂正が入ったら古い記述を上書きする。推測を事実として保存しない。
5. **Privacy by abstraction** — 公開・共有する記録は、仕組みと判断基準だけを
   残し、個人データそのものは持ち出さない。

## Systems in daily use / 毎日動いている仕組み

| System | What it does | Design point |
| --- | --- | --- |
| Morning briefing card | 天気・主要ニュース・その日の予定・朝の行動順序を1枚にまとめて毎朝届ける | ニュースは「継続報道中の主要話題」を優先し、ニッチな話題で押し出さない選別ルールを持つ |
| Departure reminder | 予定に合わせて出発時刻と乗る電車を調べ、出発前に通知する | 出発地を自宅と決めつけず、その日どこにいるかから計算する |
| Update governance board | AI活用の新しいアイデアを調査し、合うものだけ最大3件提案。承認したものだけ仕組みに反映する | 提案は自動、反映は人間の承認後。却下した候補は再提案しない |
| Scheduled-task template | すべての定期タスク・監視・リマインドの共通フォーマット | 「いつ / 何を / 通知条件 / 止める条件」が揃わないタスクは作らない |
| Verification skills | 乗り換え・海外サービスの利用可否・請求サイクルの照合などを手順化した確認スキル | 検索結果の上位だけを見ず、指定条件で直接確認して下位候補まで見る |
| Finance snapshot | 読み取り専用連携から、引き落とし予定を差し引いた「手元に残る額」を毎朝自動計算する | 金額は推測せず確定値だけを使い、計算式と補正の有効期限を明示する |

## Failure → rule loop / 失敗をルールに変える

運用で一番価値があるのは、失敗したときにその場しのぎで直すのではなく、
再発しないルールに変えることだと考えています。実際に起きた例です。

- **検索上位だけ見て便を見落とした**
  → 指定された時刻の便は出発時刻指定で直接確認し、下位候補まで見る。
- **同じ件を1日に3回通知してしまった**
  → 先回り連絡・定時リマインド・夜のカードで重ねない。送る前に
  「すでに決定済みか」を確認し、決定済みの件は蒸し返さない。
- **ニュース選別で継続報道中の主要話題を落とした**
  → 連日報道されている話題は進展があれば必ず入れ、軽い話題で
  主要ニュースを押し出さない。
- **家計簿の月合計とカード引き落とし額がずれた**
  → 請求サイクル（前月下旬〜当月末）と暦月集計の違いをモデル化し、
  補正分には有効期限を付けて二重引きを防ぐ。

## Privacy boundary / 公開しないもの

このリポジトリには以下を一切含めません。

- メモリ本体、カレンダー、メール・メッセージの内容
- 金額、口座、勤務先・研究内容の未公開情報
- 選考・申込の結果や提出書類の中身
- 認証情報、住所、シフトなどの生活詳細

公開するのは「仕組みの設計」と「判断の基準」だけです。

## Documents

- [Scheduled Task Template](templates/scheduled-task-template.md) —
  定期タスクの4点テンプレートと汎用例
- [Update Governance](docs/update-governance.md) —
  提案は自動、採用は人間。改善を統制する仕組み
- [Failure → Rule Log](docs/failure-to-rule-log.md) —
  失敗をルールに変える記録

## Roadmap

- [x] 各システムの詳細ドキュメント（`docs/`、順次追加中）
- [x] 定期タスク・テンプレートの汎用版
- [ ] 検証スキルの手順書（個人情報を除いた版）
- [x] 失敗→ルールの記録を時系列で追加

## Status

Living document. Updated as the systems evolve, with every example
sanitized before publication.
