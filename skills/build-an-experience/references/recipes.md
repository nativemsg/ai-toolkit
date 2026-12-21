# Use-case recipes

Start from the closest recipe, adapt it to the user's business, and play the flow back in plain language before drafting it. For the exact JSON of each building block, see `experience-format.md` in this folder.

## Building blocks (RCS Experience Schema)

- **Menu:** a `send` message with `quickReplies`, each with `execute` pointing at a workflow. Up to 11 replies, titles up to 25 characters.
- **Capture a value:** `send` a prompt, then a `waitFor` storing to an attribute (letters, digits and underscores; must start with a letter) with a `validation` (regex `pattern`) on the **same action**. Add `executeOnError` and `executeOnTimeout` paths, with timeouts as ISO 8601 durations such as `PT15M`.
- **Branch:** `conditions` on actions, `goto` to jump.
- **Call your systems:** `send.request` with a `response` mapping into attributes, plus a `fallback` workflow for when the call fails.
- **Show products:** a `carousel` of 2 to 10 rich cards, each with an image, a title and up to 4 buttons. Button titles up to 25 characters.
- **Reach everyone:** restrict rich actions to RCS with `channel` conditions and add a plain-text version for recipients without RCS.
- **Personalize:** placeholders like `{firstName}`, only for attributes set earlier in the flow.

## Recipes

### Booking
- **Trigger:** keyword such as BOOK, a QR code or an ad.
- **Flow:** welcome, then services as quick replies (or a carousel with photos), then date and time (offer slots as quick replies; if free text, validate it), then name if unknown, then a confirmation with an **Add to calendar** button (type `calendar`, with `eventTitle`, `startTime` and `endTime`) and a **Change time** button.
- **Connects to:** a scheduling API via `send.request` for open slots and to place the booking. Its fallback should say "We couldn't load times right now" and offer a call button.
- **Don't forget:** a path for changing or cancelling, and a reminder message the business can send later.

### Order ahead and reorder
- **Trigger:** REORDER, ORDER, or a "your usual?" outbound message.
- **Flow:** menu categories, then a carousel of items, then quantity and options, then a pickup time, then a summary, then a checkout link button, then a confirmation.
- **Reorder shortcut:** if the last order is known (attribute or API lookup), offer "Your usual: {lastOrder}" with **Order again** and **Change it**.
- **Connects to:** the ordering or POS system for menu, prices and order creation.

### Lead capture
- **Trigger:** QR code on signage or packaging, an ad click, or a keyword.
- **Flow:** a one-line value promise (the offer, guide or quote), then capture name, then email or ZIP, each validated, then one qualifying question as quick replies, then a thank-you with the promised item and a next step.
- **Connects to:** the CRM via `send.request` or a webhook to create the lead and tag it.
- **Keep it short:** three questions at most. Every extra step loses people.

### Order updates
- **Trigger:** outbound from the business's system when an order ships or changes.
- **Flow:** a rich card with the order number, status and a delivery estimate, with buttons **Track**, **Change delivery** and **Ask a question**. Each reply runs a workflow that looks up the order by `send.request`.
- **Trust:** never ask for passwords or card numbers in the thread. The verified sender and the buttons are what make it trustworthy.

### Product showcase or promotion
- **Trigger:** an outbound campaign to a tagged segment (see the `run-a-campaign-safely` skill).
- **Flow:** one line of copy, then a carousel of 3 to 6 products with images and **Shop now** buttons, then quick replies for **More like this** and **Not interested**.
- **Respect opt-out:** **Not interested** should tag the contact so they're left out of the next promotion.

### Support with handoff to a person
- **Trigger:** HELP, SUPPORT, or a failed lookup.
- **Flow:** a menu of top questions answered in-thread, then **Talk to a person**. That uses `updateSettings` to raise priority, add a routing tag and leave an internal note, then confirms to the customer when a person will reply.
- **Taking over:** an `inbound` webhook alerts the team. The person pauses the experience for that contact with `set_human_bot_enabled` (`bot_enabled: false`), replies, then turns it back on when done (`send-a-message`, step 5).
- **Always:** include a way out of any loop and a path to a person.

## Before building any recipe

Confirm the trigger, the choices, the systems to connect, and what happens when something fails. If the user wants something these recipes don't cover, combine the building blocks. Don't force a recipe.
