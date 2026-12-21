---
name: build-an-experience
description: Design, create and change nativeMsg RCS experiences from a plain-language description, starting from proven recipes for booking, order ahead and reorder, lead capture, order updates, product showcases and support with handoff to a person. Use whenever the user asks to build, create, design or change an experience, or describes something they want customers to be able to do by text.
---

# Build an experience

## 1. Get the outcome, then play it back

If the request matches a common use case (booking, order ahead or reorder, lead capture, order updates, product showcase or promotion, support with handoff), read `references/recipes.md` and start from that recipe. Don't force a recipe if none fits.

Ask for what's missing: the outcome (book, order, sign up), the trigger keyword (for example BOOK), the choices to offer, what to capture, and any system to connect. Then describe the flow back in plain language, screen by screen, before creating anything. This is the cheapest point to change it.

## 2. Draft it so it works on a real phone

Every experience you write should have:

- A `welcome_workflow` that names a real workflow, so a new visitor never gets silence.
- A fallback workflow for input that doesn't match anything: give it the intent `nm:unrecognized`.
- Prompt, wait and validate for every value you capture, with timeout and error paths. Put the `validation` on the same action as its `waitFor`, and write timeouts as ISO 8601 durations (`PT15M`, not `15m`).
- To ask a question and save the reply, use a `waitFor` action, such as `{ "waitFor": { "data": "message", "content": "preferred_day" } }`, never `input`: unknown actions save without an error but do nothing, so the experience won't wait for the answer. Read the answer back as `{preferred_day}`.
- On carousel cards, card text goes in `description` (not `subtitle`) and the image in `imageUrl`.
- Plain-text fallbacks so recipients without RCS still get a usable message.
- An image on every carousel card and list item, all with the same shape. Cards without images save fine but misbehave on RCS senders.
- The most important button first: iPhones show only the first two buttons on a card.
- STOP, START and HELP handling (`stay-compliant`).
- For calls to outside systems (`request` actions): a fallback for every request, so a slow API ends in a friendly message, not silence. Never put API keys in the experience JSON.

Field names, limits and a working example are in `references/experience-format.md`. Read it before writing JSON. Full schema: https://playbook.nativemsg.com/rcs-experience-schema

## 3. Check it, then save it

1. Run `validate_experience` on the draft. Fix every `problem`, and fix or explain each `warning`.
2. Create it with `create_experience` (or `update_experience` for an existing one). Every save is a revision.
3. Tell the user it can also be opened and edited visually in Creator, nativeMsg's no-code builder.

## 4. Changing an experience that's already in use

- If it's **published**, contacts keep the published revision, so edits are staged until `publish_experience` runs. Say so before publishing, because publishing takes effect for contacts immediately.
- If it's **unpublished and has subscribed contacts**, an edit reaches those contacts immediately, so the server refuses unless forced. Tell the user the subscriber count and ask first.
- To roll back, use `list_experience_revisions`, then `publish_experience` with the earlier revision number or `restore_experience_revision`.
- `unpublish_experience` does **not** stop an experience. It keeps answering on its latest revision, and from then on every edit reaches contacts immediately. If the latest revision differs from the published one and there are subscribers, the server refuses unless forced, because those edits would go live. Explain that before forcing.

## 5. Next step

Offer to put it on their phone (`test-on-your-phone`).
