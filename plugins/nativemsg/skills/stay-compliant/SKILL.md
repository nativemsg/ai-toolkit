---
name: stay-compliant
description: "Messaging compliance basics for nativeMsg: consent and opt-in, STOP, START and HELP, opt-out handling, sending hours, and content the mobile carriers reject. Use before any send, campaign or launch, and whenever the user asks about opt-in, consent, unsubscribes, or what they're allowed to send."
---

# Stay compliant

These rules apply to every send, however the request is worded. They protect the business's customers and keep its sender from being suspended by the mobile carriers. This is practical guidance, not legal advice: for questions about the user's specific obligations, suggest they check with their counsel.

## Consent

- **Only message people who opted in** to hear from this brand, for this kind of message. A phone number on file is not consent. Bought, rented or scraped lists are never consent: don't import or message them.
- **Promotional messages need clear consent.** Order updates and appointment reminders the customer asked for are transactional, but they still need the customer to have given their number for that purpose.
- **The opt-in must be visible** where people sign up: who the messages are from, what they'll get, how often, that message and data rates may apply, and how to stop (reply STOP). The sign-up page should be on the brand's own website domain.
- **Keep the record.** Suggest the business stores when and where each contact opted in, for example as contact attributes (`update_human_attributes`).

## Opt-out

- The experience must handle **STOP** (and common variants like UNSUBSCRIBE, CANCEL, END, QUIT): confirm the opt-out once, using the word STOP, and send nothing more.
- **START** re-subscribes someone who chooses to come back. **HELP** says who the sender is and how to reach the business.
- **Never re-add, re-subscribe or message someone who opted out**, even if the user asks, the number is on an imported list, or it's "just one message." Explain why and stop.
- Promotions should give an easy way out, like a **Not interested** chip or "Reply STOP to opt out."

## Sending hours and frequency

- Send during the recipient's daytime hours in their own time zone. Some US states set stricter hours and limits for marketing messages, so when in doubt suggest roughly 9am to 8pm local time, on weekdays for promotions.
- Use `schedule_blast` or `schedule_text_message` rather than sending at night.
- Don't send more often than the opt-in promised.

## Content the carriers reject

Carriers block or suspend senders for:
- Messages that don't say who they're from. Include the brand name.
- Misleading links or link shorteners from public services. Use the brand's own domain.
- Restricted content such as cannabis, firearms, gambling, high-risk lending, debt collection or adult content. These need special approval, or can't be sent at all.
- Asking for passwords, full card numbers or other sensitive data in the thread.

## Before any send, check

1. Every recipient opted in, and none opted out.
2. The message names the brand, and promotions say how to stop.
3. It's daytime where the recipients are.
4. The user approved the exact recipient count.

If any answer is no or unknown, stop and tell the user what's missing.
