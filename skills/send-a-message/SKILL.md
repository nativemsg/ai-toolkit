---
name: send-a-message
description: Send a one-off RCS message to specific contacts, such as a text, rich card, carousel, image or video, buttons or quick replies, or a saved template, now or at a set time. Also covers choosing the right message format and handing a conversation to a person. Use when the user wants to message one person or a small named group, reply to a customer, or send a quick update outside a campaign.
---

# Send a message

## Pick the right tool for the job

| The user wants to… | Use |
|---|---|
| Message one person or a few named contacts now | A direct send (this skill) |
| Message a tagged audience or a large list | A campaign (`run-a-campaign-safely`) |
| Let customers start a conversation and tap through it | An experience (`build-an-experience`) |
| Take over a conversation as a person | Handoff (step 5 below) |

If a "quick message" is going to more than a handful of people, switch to `run-a-campaign-safely`. Campaigns give a recipient count and a cancel window.

## 1. Find the recipients

- Look contacts up with `find_humans_by_attributes`, `list_humans_by_tag` or `list_humans`, and use the ids they return. Never guess an id.
- Read the names back to the user: "This goes to Dana Lee (+1 555…1234)."
- Only message contacts who opted in and are subscribed to the channel. Before launch, only tester phones can receive.

## 2. Choose the format

| Goal | Tool | Notes |
|---|---|---|
| A short update | `send_rcs_text_message` | Up to 1,600 characters. `{firstName}` style placeholders work. |
| A question with set answers | `send_rcs_quick_replies_message` | Up to 11 chips, titles up to 25 characters. Chips disappear when a newer message arrives. |
| One offer or update with actions | `send_rcs_rich_card_message` or `send_rcs_buttons_message` | Up to 4 buttons. **iPhones show only the first two**, so put the key action first. |
| Several products or options | `send_rcs_carousel_message` | 2 to 10 cards. Every card needs an image on RCS senders; use the same image shape on every card. iPhones stack the cards and show two buttons each. |
| A photo or short video | `send_rcs_media_message` | Public https file, up to 100 MB. Files are cached for 30 days, so use a new URL for a changed file. |
| A message the business sends often | `send_message_from_template` | Save it first with `create_message_template`. |
| A list of 2 to 4 rows | `send_rcs_list_message` | Lists render unevenly; prefer a carousel and preview on a tester phone. |

**Button types:** open a web page (`weburl`), call (`call`, number in +E.164 form), reply into the experience (`postback`, optionally with `execute` to run a workflow), share location, view a location on a map, or add to calendar. Titles are 1 to 25 characters.

**Write for every phone:** some recipients fall back to SMS. Make the text make sense on its own, without the card, buttons or image. Add alt text (`layout.contentDescription`) to images.

## 3. Confirm, then send

1. Show the user the exact message, the format and every recipient.
2. Say plainly: "This sends a real message now. It can't be recalled, and it may be charged per message."
3. Wait for an explicit yes. Then send, and keep the `requestId`.

**Later, not now?** `schedule_text_message` sends plain text at a set time (ISO 8601 with an offset, such as `2027-03-20T09:00:00-05:00`), within the recipient's daytime hours. For rich content at a set time, use a campaign with `schedule_blast`.

## 4. Check it arrived

`get_message_status` with the `requestId` shows delivered, read and failed per recipient. If it failed, see `troubleshooting`.

## 5. Hand a conversation to a person

When a customer needs a human:

1. `set_human_bot_enabled` with `bot_enabled: false` for that contact. The experience stops answering them automatically, so a person can reply.
2. The person replies with the send tools above, or from their own system through the API.
3. When they're done, `set_human_bot_enabled` with `bot_enabled: true` so the experience answers again. Don't leave a contact switched off by accident: they'd get silence.

To alert the team when someone asks for a person, use an `inbound` webhook (`connect-to-your-systems`).
