# Change it everywhere

The bot reads the same fact from many places at once: the flow of every channel, the rules Typer follows, the example chats, the FAQ, objections, corrections it learned, follow-ups, booking texts and more. One old copy can be enough for it to keep saying the old thing, so changing one place is not the job. A short ask ("the price is now 300", "we take calls again", "drop the waiting list") gets the full sweep below. Reads change nothing: do them without asking.

Not for: how the bot sounds (tone, emoji, length: `typer-voice`), one lead, or muting.

## The job, in order

1. **Old and new.** Say back in one line what changes. Ask only what no read answers (is the old offer gone, or does it stay beside the new one? for hours: opening hours, booking hours, or the hours the bot replies?).
2. **Search terms.** Write down every way the old version is put: the old link (its domain is enough), the old price, product and offer names, and the words of the old step, in the account's language and in English (in Hebrew also each spelling and gender form: «סגור», «רשימת המתנה», «אין שיחות», «יומן»).
3. **Read every place in the table below.** All of them, even for a small ask. Page each read to its end (`next_page`, chunks), and for each item ask whether it says, assumes or leads toward the old version. Match by meaning, not only by your terms: a closing that books a call contradicts "no calls" with neither word in it.
4. **One list.** Number every place that must change: where it is (as Typer names it), what it says now in a few words, what it will say. Add what cannot change from here (below). Get one yes for the list; with that yes every item on it is the owner's own request. It is not a confirm: a change that comes back waiting still needs its own card and yes (`typer-changes`).
5. **Propose them all**, one call per item. Report each result as the `typer` skill says, and count them at the end (done, waiting, refused).
6. **Read the changed sections again** and confirm no old copy is left. Say plainly what you could not check, always including the knowledge-base files and the example replies the bot learned from, which no read shows.

## Every place the bot takes text from

| Place (as Typer names it) | Read | Change with |
|---|---|---|
| Conversation flow: each stage's goal and questions, in every flow | `flows` | `propose_list_change` on `sopConversationFlows`, `edit_stage` |
| A separate flow per channel (a channel split off on the canvas) | `booking`: a process with `channel_read_only` runs the flow named in `conversationFlow_name` | the same edit in that flow too |
| Example chats of each flow | `flows`: `examples` | `set_examples` (the whole list) |
| Rules Typer follows (כללים ש-Typer שומר עליהם) | `strategy`: `customFlowInstructions` | `propose_change`, the whole text with the lines changed |
| The call-to-action wording, the first reply, the "are you a bot" answer, the disclaimer | `strategy`: `ctaCustomText`, `customFirstReply`, `botIdentityAnswer`, `disclaimerText` | `propose_change` |
| What the business does, its topics and products | `business`: `services`, `businessType`, `businessTopics`, `businessProducts` | `propose_change` |
| Opening hours (what the bot quotes) | `business`: `workingHours` | `propose_working_hours` |
| Hours leads can book on the calendar (separate from opening hours) | `availability`: `availabilityWindows` | `propose_list_change` on `availabilityWindows` |
| Booking: each process's name, texts, link, price, how leads book | `booking`: `name`, `description`, `propose`, `sendLink`, `explain`, `postConfirmation`, `postCancellation`, `postNoShow`, `bookingInstructions`, `ctaType`, `price`, `aliases`, `linkButtonLabel` | `propose_list_change` on `sopBookingProcesses` |
| FAQ answers | `faq` (refs in `faq_refs`) | `propose_faq_edit`, `propose_faq_add` |
| Objection replies | `objection_replies` | `propose_list_change` on `sopObjections` |
| Corrections the owner taught, rules the bot learned | `learned`: `learnedRules`, `learnedPrinciplesList` | `propose_list_change` on that field |
| Follow-ups: the message and the condition for sending it | `followups` | `propose_list_change` on `followupConfigs` |
| IF-THEN rules: what they say, the link they send | `flow_rules` | `propose_list_change` on `flowRulesList` |
| Campaign keyword answers | `campaign_keywords` | `propose_list_change` on `ctaTriggers` |
| Automations | `automations` | `propose_list_change` on `automation` where the read allows it. A scheduled broadcast's text and audience cannot be read here: list it for the owner to check in Typer, and stop it (`automationBroadcastCancel`) only once they say it holds the old version |
| Escalation rules text, the message sent on a hand-off | `escalation_rules`: `escalationRulesRaw`; `reply`: `escalationAutoMessageText` | `propose_change` |
| Probing tactics | `probing_tactics` | `propose_list_change` on `probingTactics` |
| Voice: greeting, personality, phrases, ways of addressing a man or a woman | `voice` | `propose_change` |
| Comment AI's own instructions | `comments`: `commentCustomInstructions` | `propose_change` |
| The location re-ask, the email consent offer and its privacy link | `silencing`: `activationReaskText`; `integrations`: `emailConsentOfferText`, `emailConsentPrivacyUrl` | `propose_change` |

A section that cannot be read right now was not checked: say so. An empty list has nothing to fix; a list missing from its section was not checked either: say so.

## Traps

- **Recordings.** Where `has_recording` is set (a stage question, an FAQ answer, a booking text; for an objection, where `recording_replaces_text` is true), the lead hears the recording, not the text. Fixing the text does not change what they hear: list the recording for the owner to record again in Typer, or propose dropping it where the tool allows.
- **Example chats.** Old examples teach the old version even when every rule is right, and an example that ends with the old link or the old way of booking can be copied. `set_examples` sends the whole list: keep the good ones as `{from: i}`, leave out (or rewrite) the old ones. Leaving one out waits for a confirm.
- **Switched-off items count.** A follow-up, rule, keyword or automation that is off still holds text, and switching it on later brings the old version back. Fix it too, or name it in the list as off.
- **A follow-up that waits for something that no longer happens** (a link no longer sent, a booking no longer offered) may stop firing. Put it on the list: reword it for the new way, or switch it off.
- **A stage the owner disconnected on the canvas** is not proof the bot stopped reading it. If it still holds the old version, rewrite it or delete it (a delete waits for a confirm), and name the rule pointing at it if there is one.
- **Corrections may be hidden.** `learnedRules` is listed only where the owner may edit corrections; absent is not none (section `settings`, `activeCorrectionsCount`). If some are active but unlisted, tell the owner to check the Learning page in Typer.
- **Several flows, several processes.** Change the same thing in each, never only the first.
- **Read again before each edit**: questions and examples are addressed by position, and an earlier edit can move them.
- Typer's own generated copies (the male, female and neutral versions of some texts) may keep old wording, and not every one can be read here: do not call them clean. End with one `test_bot` message about the change (`fresh` true) and show what the bot answers now.

## Only in Typer

- Recording a voice note or replacing a recorded bubble, an image or a video.
- An automation built on the canvas that the read marks neither `editable` nor `steps_editable`.
- Splitting a channel off into its own flow, and moving cards on the canvas.
- A first booking setup (`legacyBooking`), the account's own link (`strategy`: `bookingInstructions`), and automation texts with `has_variables`.
