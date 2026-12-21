---
name: connect-to-your-systems
description: Connect nativeMsg experiences to a business's own systems, such as a CRM, store, scheduling or order system. Covers calling an outside API from inside a conversation, sending conversation events to the business's systems with webhooks, and bringing in contacts and their data. Use when the user wants an experience to look something up, save something, sync with another tool, or react to replies outside nativeMsg.
---

# Connect to your systems

There are three ways data moves. Pick the one that matches what the user wants, and confirm it in plain words before building:

| The user wants to… | Use |
|---|---|
| Look something up or save something **during** a conversation (open slots, order status, create a lead) | An outside call inside the experience (`send.request`) |
| Have **their systems hear about** what happens in conversations (replies, button taps, delivery) | A webhook (`create_webhook`) |
| **Bring contacts and their details into** nativeMsg | Contacts and attributes (`add_humans_by_phones`, `update_human_attributes`) |

## 1. Calls to outside systems inside an experience

A `send.request` action calls an HTTPS API mid-conversation and saves fields from the reply as attributes for later messages.

- **Set:** `url` (placeholders like `{orderNumber}` work), `method`, `headers`, `dataFormat: "json"`, and `content` for POST, PUT or PATCH.
- **Map the reply:** `response` maps top-level JSON fields to attribute names, for example `"status": "orderStatus"`. Then use `{orderStatus}` in a later message. For nested fields, save the raw reply to an attribute and use `send.populate`.
- **Always add a `fallback` workflow** that sends a friendly message and offers a next step, like trying again or calling. Without it, a slow or failed API leaves the customer with silence. Optionally set `retries`.
- **Collect inputs first:** capture and validate whatever the call needs (order number, ZIP, date) with `waitFor` and `validation` before calling.

**Get the details right:**
- If you're also connected to the other system (the CRM or store), read that system's real field names and endpoints yourself instead of asking the user to type them.
- Never write a secret key or password into the experience JSON, and don't ask the user to paste one into the chat. If the API needs a key, ask how their team stores credentials for nativeMsg, and point to the Playbook.
- Run `validate_experience`, then test the path on a phone, including the failure path. Ask the user to make the outside API fail once, or point it at a test endpoint.

Full example: Common Patterns, "Calling an External API," at https://playbook.nativemsg.com/rcs-experience-schema

## 2. Webhooks: send events to their systems

`create_webhook` registers an HTTPS URL. nativeMsg POSTs every event of the chosen kinds to it:

- `inbound`: a contact sends a message or **taps a button or quick reply** (the tap's `payload` is included)
- `outbound`: nativeMsg sends a message to a contact
- `message_status`: a message is delivered, read, or fails

**Tell the user what their endpoint must do:**
- Answer `200 OK` within **5 seconds**, and do slow work afterward. Otherwise nativeMsg retries, up to five times.
- Check every request: the `x-api-key` header must match the webhook's `secretKey`, which `create_webhook` returns once. Tell the user to store it securely, and don't repeat it in later messages. Signed payloads, which are stronger, can be turned on through the API: https://playbook.nativemsg.com/api-reference/guides/webhooks
- Expect duplicates from retries. Skip repeats using `messageId`.

`update_webhook` changes the URL or events (`events` replaces the whole list). `list_webhooks` shows what's registered.

**Common uses:** log conversations to a CRM, alert a team when someone taps "Talk to a person," record delivery and read rates, or start a follow-up in another tool when a customer replies.

**Live handoff:** when the team takes over a conversation, pause the experience for that contact with `set_human_bot_enabled` so it doesn't answer over the person, and turn it back on afterward (`send-a-message`).

## 3. Contacts and their data

- **Add contacts:** `add_humans_by_phones` with a channel, phone numbers (with country code), and optional details, tags and subscription. **Only subscribe people who opted in.**
- **Keep details in step:** `update_human_attributes` adds or overwrites attributes that experiences use as placeholders, like `{lastOrder}`.

The `manage-contacts-and-results` skill covers finding, tagging and subscribing contacts in detail. For large imports or a continuous sync, suggest the user's developers use the nativeMsg API rather than chat: https://playbook.nativemsg.com/api-reference

## Before you build any connection

Confirm with the user: which system, what data moves in which direction, what happens if their system is down, and whether customer data involved is covered by their privacy policy and opt-in.
