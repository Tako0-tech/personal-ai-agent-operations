# Failure → Rule Log / 失敗をルールに変える記録

A running log of real failures in daily operation, and the rule each one
produced. Examples are abstracted; no personal data is included.

日常運用で実際に起きた失敗と、そこから作ったルールの記録です。
事例は抽象化してあり、個人情報は含みません。

The pattern is always the same: do not just fix the instance — change the
rule so the class of failure cannot recur silently.

その場しのぎで直すのではなく、同じ種類の失敗が静かに再発しないよう
ルールを変える。それがこの記録の型です。

---

## 1. Search results hid the right train

**Failure:** A route search sorted by speed/arrival only showed the top
results. The slower local train I actually use — the one with a single,
easy transfer — fell out of the list, and the agent presented routes I
never take.

**Rule:** When a specific departure time is named, verify that exact
service directly with a departure-time search, and inspect lower-ranked
candidates. Never judge availability from the top of a ranked list.

乗り換え案内は速い順の上位だけを見ない。指定時刻の便は直接確認し、
下位候補まで見る。

## 2. The same item notified three times in one day

**Failure:** One upcoming item was mentioned in a morning proactive
message, an afternoon reminder, and an evening summary. Each was
individually reasonable; together they were noise.

**Rule:** One topic, one notification per day. Before notifying, check
whether the matter is already decided — decided items are closed and
never re-raised.

同じ件を先回り連絡・定時リマインド・夜のまとめで重ねない。
決定済みの件は蒸し返さない。

## 3. News selection dropped the ongoing major story

**Failure:** A morning briefing included light topics while dropping a
major story that had been running for days, because each day's selection
was made from scratch.

**Rule:** Continuing coverage is a selection criterion, not a reason to
skip. If a major story developed, it goes in; niche topics must not push
out top-level news.

連日報道の継続話題は、進展があれば必ず入れる。
ニッチな話題で主要ニュースを押し出さない。

## 4. Calendar-month totals did not match card billing

**Failure:** A finance snapshot subtracted a card's calendar-month total,
but the actual debit covered late previous month through month-end, with
the tail rolling into the next cycle. The numbers were close, plausible,
and wrong.

**Rule:** Model the billing cycle explicitly. Any correction term gets
an expiry date, so it cannot be subtracted twice after the cycle turns.
Use confirmed figures only; never estimate money.

請求サイクルと暦月集計の違いをモデル化し、補正分には有効期限を付ける。
金額は確定値だけを使う。

## 5. "Done" was claimed before saving was verified

**Failure:** Tasks were reported as added before their persistence was
confirmed, so a later summary wrongly said nothing was outstanding.

**Rule:** Read back the saved state before claiming completion.
Unverified means not done, and is reported as such.

保存を確認してから「できた」と言う。確認できないものは
できていないものとして扱う。

## 6. Approval was recorded, but nothing was applied

**Failure:** In the update-governance board, approving a candidate
recorded the decision but did not apply the change. The pipeline had a
silent gap between decision and effect.

**Rule:** Decision → application → verification is one tracked pipeline.
The status shown to the human must reflect the verified state, not the
intended state.

「承認 → 反映 → 確認済み」を1つの導線として追跡する。
表示する状態は、意図ではなく確認済みの事実にする。

## 7. A stale card was sent as today's

**Failure:** A morning briefing card from an earlier date was delivered
as if it were today's.

**Rule:** Check the date on generated artifacts against today before
sending. If wrong, replace it and correct briefly — do not leave the
stale version standing.

送る前に日付が当日と合っているか確認する。
間違えたら古い内容を残さず、短く訂正する。
