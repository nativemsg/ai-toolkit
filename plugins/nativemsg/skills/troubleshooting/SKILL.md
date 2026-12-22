---
name: troubleshooting
description: "Diagnose and fix nativeMsg problems: experiences that fail validation or go silent, tester phones that don't receive messages, senders stuck pending, refused actions, sends that reach nobody, and sign-in or permission errors. Use when something didn't work as expected."
---

# Troubleshooting

Find the symptom, check the cause with the tools listed, and tell the user what you found in plain language before changing anything.

## The experience won't save
Run `validate_experience` and fix each item in `problems` (each has a `path` and a `reason`). The usual causes:
- `welcomeMessageExecute`, `execute`, `goto`, `executeOnError`, `executeOnTimeout` or `fallback` names a workflow or action that doesn't exist (often a typo).
- Two workflows share a name, or a name starts with the reserved `nm:` prefix.
- A carousel has fewer than 2 or more than 10 cards.
- A button is missing its `title` or `payload`, or a title is longer than 25 characters.
- A `waitFor` is missing `data` or `content`, or the attribute name has hyphens or starts with a digit.
- A `send.request` using POST, PUT or PATCH has no `content`.

If `validate_experience` passes but the save still fails:
- **"Text cannot be parsed to a Duration":** a `waitFor` `timeout` isn't an ISO 8601 duration. Write `PT30S`, `PT15M` or `PT1H`, not `30s` or `15m`.
- **A plain "Bad Request":** look for a `validation` placed as an action of its own. Move it onto the same action as the `waitFor` it checks.

`warnings` save fine but misbehave on phones. The common one is carousel cards or list items without an image. Fix them.

## The experience saves but goes silent or behaves oddly
- **No reply to a new contact:** there's no welcome workflow, or it points to the wrong one.
- **No reply to some messages:** there's no fallback workflow for unmatched input. Give one workflow the intent `nm:unrecognized`.
- **Stops after a question:** the `waitFor` timed out with no `executeOnTimeout` path, or the `validation` pattern never matches. Test the regex on real answers.
- **Placeholder shows as `{name}`:** the attribute was never set before that message, or the braces are "smart" characters instead of plain `{ }`.
- **Hangs after an outside call:** the `send.request` has no fallback, or the API failed. Add a fallback that sends a friendly message.
- **Edits not showing:** the experience is published, so contacts get the published revision. Check `get_experience` and `list_experience_revisions`, then `publish_experience` when the user approves.
- **Edits went live too soon:** the experience is unpublished, so every edit reaches contacts immediately. Publish a revision to go back to staged edits.

## Tester phone isn't getting messages
Check `get_tester_device` for `inviteStatus`:
- `PENDING` or `WAITING_FOR_TESTER_ACCEPTANCE`: the invite hasn't been accepted. Ask the user to look for it on the phone and accept it.
- `APPROVED`: the phone can receive. Run `start_tester_conversation` again, which restarts the test.
- `EXPIRED`: the invite lapsed. Add the phone again with `add_tester_device`.
- `UNSUPPORTED`: the phone or its carrier can't receive RCS from this sender right now. Try another phone.
- `FAILED`: the invite failed. Add the phone again, and if it fails twice, suggest contacting nativeMsg support.

`start_tester_conversation` answers 409 if the invite isn't accepted yet, and 422 if the experience has no opening step (add a welcome workflow). Before launch, `check_rcs_capability` can say a tester phone is unreachable even when it receives tester messages, so trust `get_tester_device` instead.

## Sender stuck or can't reach customers
Check `get_rcs_sender_status` (the stored status on `get_channel` can lag):
- `PENDING`: a new sender, usually ready for testing within minutes. Check again about every 30 seconds.
- `READY_FOR_TESTING`: tester phones only. To reach customers, the sender must be launched: the user clicks **Start launch** in the nativeMsg app (Launch plan or higher). See `launch-your-sender`.
- `PENDING_LAUNCH` or `LAUNCHED_IN_PROGRESS`: in carrier review. It takes days to weeks and the carriers don't commit to a turnaround, so don't promise one.
- `SENDER_UPDATE_REQUIRED`: reviewers want the sender details changed. The feedback is on the app's launch screen.
- `LAUNCHED_PARTIAL_SUCCESS`: live on some carriers, not all. The user can launch again for the rest.
- **Launch not available:** the account is on the free Build plan, which is for testing only. The user can change plans in their nativeMsg account.
- If a `warning` comes back, the live status couldn't be read and you're seeing the last stored one. Say so.

## A tool refused an action
The server refuses risky changes and reports what's at stake: subscriber counts, channels, active blasts or tags in use. Tell the user exactly what would happen. Only retry with `force: true` after they say yes. Never force on your own.

## A campaign reaches nobody, or fewer people than expected
- Check `get_blast_recipients_count`.
- Contacts must be opted in and subscribed to the channel. Opted-out contacts never count, and must never be re-added.
- `assign_blast_tags` and `assign_blast_channels` replace the whole set each call, so an earlier tag may have been dropped. Check with `get_blast_tags` and `get_blast_channels`.
- Before launch, only tester phones can receive.
- After a send, `get_message_status` with the `requestId` shows delivered, failed and read per recipient.

## A direct message didn't arrive
- Check `get_message_status` with the `requestId`.
- The contact must be subscribed to a channel (`get_human_subscription`), and opted in. Before launch, only tester phones receive.
- A carousel or list was refused: every card and item needs an image on RCS senders.
- An old image keeps showing: media is cached for 30 days. Use a new URL, or a rich card with `layout.forceRefresh`.
- Only two buttons show: iPhones show the first two buttons on a card. Put the key action first.

## The experience stopped answering one person
Someone may have handed the conversation to a person and left the experience switched off for that contact. Check `get_human`, and turn it back on with `set_human_bot_enabled` (`bot_enabled: true`) once the user confirms the conversation is finished.

## Sign-in and permission errors
- **"read-only access" on a send or change:** the user approved read access only. Ask them to reconnect nativeMsg and allow sending messages and changing data.
- **Token invalid or expired:** ask the user to disconnect and reconnect nativeMsg, then sign in again.

## Still stuck
Point the user to the Playbook (https://playbook.nativemsg.com) or nativeMsg support, with the experience or channel name and what they tried.
