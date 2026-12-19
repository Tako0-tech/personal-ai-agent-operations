# Update Governance / アップデート管理室

How I let my personal AI agent improve itself without letting it drift:
proposals are automatic, adoption is human.

AIエージェントの活用方法そのものを改善していくための仕組みです。
提案は自動で集めますが、採用は必ず人間が決めます。

## Problem / 課題

New ways to use an AI agent appear every day. Adopting all of them bloats
the system; adopting none of them wastes the tool. Reading everything
myself costs the time the agent was supposed to save.

活用アイデアは毎日出てきます。全部入れると仕組みが膨らみ、
何も入れないと道具を持ち腐れます。全部自分で読むのは、
エージェントで浮かせたはずの時間を食います。

## Design / 設計

1. **Collect automatically** — A scheduled research task scans public
   sources for new usage patterns on a daily cadence.
2. **Filter hard** — Only candidates that fit my actual life and current
   setup survive, at most **3 per day**, each with a fit score and a
   one-line reason.
3. **Decide on cards** — Each candidate is a card: approve / hold /
   reject, with the reason recorded.
4. **Adopt only approved items** — Approved candidates are reflected into
   memory, skills, scheduled tasks, or dashboards. Nothing else changes.
5. **Verify after adoption** — After reflecting, check that the change
   actually took effect (searchable, scheduled, visible) before marking
   it done.
6. **Never re-propose rejects** — A rejected candidate stays rejected.
   Silence is also an answer: no new candidates means no notification.

## Guardrails / 安全弁

- High-impact changes (billing, new external integrations, deletions)
  are never adopted automatically, even if approved on a card —
  they come back for a separate confirmation.
- The number of scheduled tasks must not grow without bound; a new
  recurring task should justify itself against the existing ones.
- Weekly review: look back at what was adopted, what was rejected,
  and whether the adopted changes actually helped.

課金・外部連携・削除のような影響の大きい変更は、カードで承認されても
自動反映せず、別途確認に戻します。

## What this proved / 分かったこと

- The approval button alone was not enough: an early version recorded
  approval but did not actually apply the change. The fix was to make
  "approved → applied → verified" one tracked pipeline, and to surface
  the application status on the same board.
- Capping proposals at 3 per day changed the quality of decisions.
  Fewer, better-filtered candidates get real consideration; a long list
  gets rubber-stamped or ignored.

承認ボタンだけでは反映されない、という穴が実際にありました。
「承認 → 反映 → 確認済み」を1つの導線として追跡できるようにしてから、
この仕組みは信頼できるものになりました。
