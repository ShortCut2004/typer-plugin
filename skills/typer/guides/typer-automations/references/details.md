# Typer automations: details

## Edit shapes

- A quick-setup automation (the read says `editable`): `edit` takes `name`, `keywords`, `match` and `setup`. Inside `setup`, a block you send replaces that block, `false` switches it off, and a block you leave out stays as it is.
- A canvas-built one (`steps_editable`): `edit` takes `name` and `steps`, each `{ref, ...}` with only that step's own fields. In a `buttons` or `parts` list, `{}` leaves that entry as it is. Steps, buttons and connections are never added, removed or rewired from the chat: that is done in Typer.
- An automation marked neither way can only be renamed, switched or trashed.
- On Messenger, a comment's private reply cannot carry the `opening_dm` button, so `opening_dm`, `email`, `follow` and `reminder` are left out there.

## Broadcasts

`propose_list_change` field `automationBroadcast` op `add`; field `automationBroadcastCancel` op `remove` stops one.

- `automation_ref` names one published automation that starts in DMs, switched on or off (it does not need to be on): not paused, stopped or trashed, and not comment-triggered. It sends the version published when it was proposed; a republish before the confirm refuses it, so propose again.
- `audience`: 1 to 10 conditions, each `{kind, operator}` plus what its row below takes; `combine` `all` (default) or `any`.

| `kind` | Operators | Also takes |
|---|---|---|
| `window` | `open`, `closed` (the lead's 24-hour window) | |
| `segment` | `matches`, `not_matches` | `ref` from `segments` |
| `tag` | `present`, `absent` | `ref` from `tags` |
| `source` | `present`, `absent` | `source`: `comment`, `dm`, `story_reply`, `story_mention`, `referral`, `starter`, `menu`, `opt_in`, `keyword`, `intent` |
| `last_interaction` | `within`, `older_than` | `seconds`, 0 to 31,536,000 |
| `subscription` | `subscribed`, `unsubscribed` | |

- Only leads who wrote in the 24 hours before the send receive it. The card shows the number of leads it reaches now, out of how many match ("at least" when there are more than it counted): give the owner that number.
- `send_at`: `now` (it sends when confirmed) or a future time up to a year ahead; give the time with its UTC offset and check it on the card, which shows it in the account's time zone.
- Every broadcast waits for a confirm. After it, `undo_change` stops only what has not been sent yet.
- A stop works on a broadcast in state `draft`, `scheduled` or `dispatching` (sending), always waits for a confirm and cannot be undone; leads who got the message keep it. A `completed` one cannot be stopped; a `cancelled` one does not resume (the owner can clone it in Typer).
