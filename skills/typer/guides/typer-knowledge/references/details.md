# Typer knowledge: details

## What the bot learned (section `learned`)

| Item | What it is |
|---|---|
| `learnedRules` | Corrections the owner taught; the bot follows them on every reply. Listed only where the owner may edit corrections: absent is not none, and section `settings` field `activeCorrectionsCount` gives how many are active |
| `learnedPrinciplesList` | Rules the bot learned, `learned_from` `correction` or `automatic`, `status` `active`, `pending`, `universal` or `off`. A `pending` rule does not reach the bot yet |
| `pendingReview` | Corrections the AI was unsure about, waiting for review: `customer_said`, `bot_said`, `proposed`, `added` |
| `ruleRequests`, `ruleRequestsLeftToday` | The "teach the bot a rule" requests sent to the Typer team (`text`, `status`, `added`), and whether one more may be sent now |

The last two rows appear only where the learning actions are available. Neither learned list takes an `add`: a new correction comes from `trainingFeedback` or a rule request.

| Change | How | AI cost | Waits for a confirm | Undo |
|---|---|---|---|---|
| Edit a correction | `propose_list_change` `learnedRules` `edit` with `text`, up to 2000 characters | — | No | Yes |
| Remove a correction | `learnedRules` `remove` | — | Yes | Yes, it comes back |
| Edit a learned rule | `learnedPrinciplesList` `edit` with `requirement` and / or `hazard` | — | No | Yes |
| Turn a learned rule off | `learnedPrinciplesList` `set_enabled` false | — | Yes | Yes |
| Turn it back on | `set_enabled` true: it returns as `active` or `pending`, by how well it proved itself, never `universal` | — | No | Yes |
| Approve or skip a correction under review | `propose_change` `pendingReview`; on a conflict `keep_old` or `replace` | — | Yes | No |
| Ask the Typer team for a rule | `propose_change` `ruleRequest`, the owner's text, up to 2000 characters | One AI call | Yes | No |
| One AI training run | `propose_change` `trainingRun`, `category` below | Two AI calls | Yes | No |
| Rate or correct one reply | `propose_change` `trainingFeedback` (`category`, `customerMessage`, `botReply`, `action` `confirm`, or `edit` with `finalReply`), each text up to 4000 | An AI reads it | Yes | No |

- Correcting a real reply: `trainingFeedback`, its bot line (`from` `bot`) as `botReply`, the lead's message before it as `customerMessage`, `action` `edit`. Write a correction as a short instruction: a text holding a message break (|||) is refused.
- An approved correction is followed by the bot and can later be removed. An item with `proposed_rule` saves exactly that rule. With `approve_on` `learning_page`, the owner writes it in Typer.
- A rule request changes nothing about the bot until the Typer team approves it. An account sends at most 10 in 24 hours.
- A training run changes nothing on the account: `confirm_change` returns, in `run_result`, a customer message the AI invented and what the bot answered it. To see the answer to a message the owner chooses, use `test_bot` instead.
- `trainingFeedback`: an AI decides where it belongs (FAQ, objections, the bot's voice, a correction) or puts it under Pending review.
- From the chat, `trainingRun` and `trainingFeedback` together are confirmed at most 20 times in 24 hours.
- `category` is one of the ten the `propose_change` description lists (`openers`, `closing`, `followups` and the rest).

`pauseLearning` (section `silencing`, true / false) stops the bot learning new rules; what it already learned stays. It applies at once. Typer also switches it on by itself when a learning update made replies worse: say so before proposing to switch it off.

## The values the learning actions take

All through `propose_change`, `value_json` as below.

- `ruleRequest`: the owner's request text.
- `pendingReview`: `{"ref": "<the item's ref>", "choice": ...}`, where `keep_both` approves, `dismissed` skips, and on a conflict `keep_old` keeps the old rule or `replace` takes the new one.
- `trainingRun`: `{"category": ...}`, one of `openers`, `budget`, `hesitation`, `competitors`, `qualifying`, `closing`, `post_booking`, `conversion`, `followups`, `compliments`.
- `trainingFeedback`: `{"category", "customerMessage", "botReply", "action": "edit", "finalReply"}`, or `action` `confirm` without `finalReply`. When the bot wrote first, `customerMessage` is "" and `category` is `freestyle`.

