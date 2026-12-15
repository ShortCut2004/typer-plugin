# Typer changes: details

## Lead actions, one by one

The tool description lists each action's arguments. What it leaves out:

- **Afterwards.** None of the click-like actions sends anything itself. Typer reacts to the lead's new state on its next turn: replies, comment replies, follow-ups, and on some accounts an email offer when a lead is filed as closed.
- **status.** `clear_status` hands the choice back to Typer, which derives the status from the chat again.
- **gender.** Locking stops Typer's own guess, yet the lead saying something about themselves can still change it.
- **follow_allow.** Works only on a lead Typer knows the account follows, and only where the account holds such people back. It lifts that single hold and nothing else.
- **pause.** Never overwrites an existing pause or mute; a muted-list match is a different thing and does not block it.
- **resume.** Lifts a pause or mute whoever set it (the owner by hand, the mute word, a rule). The bot answers the next message only if no other hold applies.
- **clear_needs_owner.** A message that came in outside the reply hours can still be answered once the hours open.
- **return_to_typer.** Refused on an account where the immediate answer after a hand-back is switched off: use `clear_needs_owner` there.
- **activate_now.** Needs the account's activation switch on; whether Typer then answers at once depends on the account's immediate-answer setting. Activation is permanent.
- **take_over.** ManyChat can take the lead back; switching `handoverEnabled` off and on again returns every lead to ManyChat.
- **message.** Plain words only: no hidden or direction characters, no `<` or `>`, no voice or media marker. In Chats it shows as the owner's own message, and sending it does not clear the lead's flag for the owner. The card marks in red every link and phone number the account never used before: point them out.
- **Automations.** On an account using Typer automations, a pause or a resume also stops an automation running for that lead, which does not pick up again, and either can be refused while the automation holds the conversation (the refusal says so).

## Changes from an earlier chat

`list_changes` needs edit access. Open a waiting change with its `confirm_url` to get its card, show that card, then confirm. An `expired` one never applied: propose it again. An applied one comes back as a line: its title and field, never the values; an action on a comment adds `action_result`, what Typer really did. A setting's title (the bot's switch too) does not say which way it went; a list item's, a Comment AI platform's or an automation's often does. Before undoing a change not made in this chat, name it to the user by its title. After listing several, a bare yes names none: ask which. After `undone`, read the setting again before saying what it is now. Drop a waiting change with `cancel_change`.

