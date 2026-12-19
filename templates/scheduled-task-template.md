# Scheduled Task Template / 定期タスクの指示テンプレート

A template I require for every scheduled task, reminder, and monitor my
personal AI agent runs. If any of the four fields is missing, the task is
not created yet.

定期タスク・リマインド・監視を作るときに、必ず揃える4点の型です。
1つでも欠けたら、設定前に補います。止められない自動化は作りません。

## The four fields / 4点

### 1. When / いつやる

- Timing and frequency (daily, weekly, on a condition, …)
- Whether the time was specified by the human or chosen as an approximation

実行のタイミングと頻度。時刻が本人の指定か、目安として選んだものかを
区別します。

### 2. What / 何をやる

- What the task does, and where the result is delivered
- Explicit boundaries: what it must *not* do without approval
  (send, apply, purchase, delete, …)

実行内容と成果物の届け先。あわせて「承認なしにやらないこと」の境界を
明記します。

### 3. Notify when / 通知する条件

- Notify only when there is something new, a failure, or a decision needed
- If unchanged days should stay silent, say so explicitly

どんなときにだけ知らせるか。変化がない日に通知しない場合は、その旨を
明記します。通知の多さは、そのまま信頼の減りやすさになります。

### 4. Stop when / 止める条件

- End date, goal reached, event finished, …
- For open-ended tasks, state that explicitly and set a review point

いつ終わるか。終了条件がない継続タスクは、その旨と見直しのタイミングを
決めます。

## After creating / 設定後の確認

- Read the saved schedule back and check time, frequency, and destination
  before saying "it's set"
- Check for duplicates against existing tasks first
- One topic, one notification per day: do not repeat the same item across
  a proactive message, a timed reminder, and an evening summary

保存されたスケジュールを読み直してから「設定した」と言います。
既存タスクとの重複も先に確認します。

## Example (generic) / 汎用例

```markdown
## Task: Weekly price watch for a planned purchase

- When: Every Monday around 09:00
- What: Check the official product page; record price and availability.
  Do not purchase, reserve, or contact the seller.
- Notify when: Price drops below the target, stock runs low, or the check
  fails. Stay silent when nothing changed.
- Stop when: Purchased, decided against, or after 8 weeks — then ask
  whether to continue.
```

## Why this shape / なぜこの型か

Most automation failures I have seen were not execution failures. They were
specification failures: nobody had decided when to notify, or when to stop.
Forcing those two decisions up front is cheaper than cleaning up noise later.

自動化の失敗の多くは、実行の失敗ではなく仕様の失敗でした。
「いつ知らせるか」と「いつ止めるか」を先に決めることが、
あとから通知の山を片付けるよりずっと安く済みます。
