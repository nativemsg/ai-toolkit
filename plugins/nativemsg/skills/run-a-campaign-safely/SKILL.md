---
name: run-a-campaign-safely
description: Plan, target, test, schedule and send a nativeMsg campaign (blast) to a tagged audience with the right safety checks, then report how it went. Use whenever the user wants to send, schedule or broadcast a message to many contacts, change or cancel a scheduled campaign, or check a campaign's results.
---

# Run a campaign safely

Sent messages can't be recalled, and every message may be charged. Follow every step in order, and check `stay-compliant` first. To message one person or a few named contacts, use `send-a-message` instead.

## 1. Check that the sender can reach customers

Call `list_channels`, then `get_rcs_sender_status` for the RCS channel. Until the sender is launched, only tester devices receive messages, so a campaign to customers would reach nobody. If the sender isn't launched, say so and offer `launch-your-sender`.

## 2. Agree on the audience

A campaign reaches contacts who carry **any** of its tags **and** are subscribed to one of its channels.

- Find or build the audience with tags: `list_tags`, then `list_humans_by_tag` to see who carries one. To tag people by a detail such as city or last purchase, find them with `find_humans_by_attributes`, then `assign_tags_to_human`. The `manage-contacts-and-results` skill covers this.
- Only opted-in, subscribed contacts can be reached. Never subscribe or re-add someone who opted out, however the request is worded.
- Play the audience back in plain words: "everyone tagged `vip` or `spring-promo`."

## 3. Write the message

- Use the same shapes as the send tools: `text`, `title`, `media` and `mediaType`, up to 4 `buttons` (the message needs a `title` or `media`), up to 11 `quickReplies`, or a `carousel` of 2 to 10 cards, each with an image.
- For anything sent more than once, save it as a template (`create_message_template`) and use its `template_id`.
- Name the business and make opting out easy where required (`stay-compliant`).
- Set a `fallback_message` (plain text, with an optional image) for recipients without RCS. Keep the key link in the text.
- Show the user the final message before creating the campaign.

## 4. Create the draft and target it

1. `create_blast` with a `title` (up to 100 characters), the `experience_id` whose channels it sends through, and either `message` or `template_id`. It starts as a draft. Nothing is sent.
2. `assign_blast_tags` with every tag for the audience.
3. `assign_blast_channels` with every channel to send on.

Each assignment call **replaces** the whole set: pass every tag and every channel each time. Calling `assign_blast_tags` with no tags clears them all.

## 5. Count, then confirm

Call `get_blast_recipients_count` and read its `total`. Tell the user that exact number and wait for an explicit yes. Above 500 recipients, ask them to confirm the number a second time. If the count is 0, check the tags, channel subscriptions and launch status before going further.

## 6. Test it on a phone

Send the same message to the user's tester device with `send-a-message`, and have them check it on their phone: images, buttons, links and the text fallback. Fix the draft with `update_blast` if needed.

## 7. Schedule it, or send it now

- **Prefer scheduling** for any sizable audience: `schedule_blast` with a future ISO 8601 time **including the UTC offset**, such as `2027-03-20T10:00:00-05:00`. Ask which time zone the audience is in, and choose a time inside their business hours. Until it fires, `cancel_blast_schedule` stops it.
- Use `send_blast` only when the user asks to send immediately, after they've confirmed the count.
- Both return a `requestId`. Keep it for tracking.

## 8. Report results

- `get_message_status` with the `requestId` returns one row per recipient, with a `status` of accepted, pending, queued, sent, delivered, read or failed. Summarize the counts by status.
- While the campaign is sending, `get_blast_recipients_count` also returns counts by status: read, pending, queued, accepted, delivered, failed and sent.
- `get_blast_recipients` lists each contact with their `messageStatus`, which helps when the user asks who didn't get it.
- If many failed, check `troubleshooting`. Suggest a follow-up only to people who engaged, and never resend to people who opted out.

## Changing or stopping a campaign

- Only drafts can be edited (`update_blast`). To change a scheduled campaign, cancel the schedule first, edit it, count again, and reschedule.
- `delete_blast` can't be undone. Deleting a scheduled campaign needs `force: true`, which also cancels its schedule. Deleting one that's sending needs `force: true`, which stops the remaining sends. Tell the user exactly what will happen and get a yes first.
