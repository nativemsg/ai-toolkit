---
name: get-started
description: First steps with nativeMsg. Use when someone connects nativeMsg for the first time, asks what nativeMsg can do, or isn't sure where to start with RCS messaging experiences.
---

# Get started with nativeMsg

nativeMsg builds and runs branded messaging experiences over RCS: booking, ordering, lead capture, order updates and support, inside the messaging app customers already use. A customer sees the business's verified name and logo and taps buttons, cards and carousels instead of following links.

## Words to use with the user

- **Experience**: the conversation flow a customer taps through. Never call it a bot or chatbot.
- **RCS sender**: the business's verified identity (name, logo, colors, checkmark). Google and the carriers call this an "RCS agent"; say "sender" and explain the term once if the user uses it.
- **Channel**: connects one experience to one sender. A channel runs one experience.
- **Tester device**: a phone allowed to receive messages from a sender that hasn't launched yet. The free Build plan includes up to five.

## First conversation

1. Find out what the user has: call `list_experiences` and `list_channels`. They may already have a sender from the app's onboarding wizard. Free accounts get one sender, running one experience.
2. If they have nothing yet, ask what they want customers to be able to do (book, order, ask, buy, get updates) and offer to build it. Then follow the `build-an-experience` skill.
3. Get it on their phone early. Seeing it on a real phone is the moment it clicks. Follow `test-on-your-phone`.
4. Only talk about sending to customers after they've tried it. Their sender must be launched with the mobile carriers first. Follow `launch-your-sender`, and don't promise a timeline for launch.
5. Once launched: add and tag contacts with `manage-contacts-and-results`, message a few people with `send-a-message`, reach an audience with `run-a-campaign-safely`, and connect their CRM or store with `connect-to-your-systems`.

## Rules that always apply

- Never send a message without the user's explicit confirmation. State recipient counts before any send (`run-a-campaign-safely`).
- Only message contacts who opted in. Never re-add someone who opted out (`stay-compliant`).
- If a tool refuses an action and reports a count (subscribers, channels, blasts), tell the user exactly what would happen. Only pass `force: true` after they say yes.

Docs: https://playbook.nativemsg.com/mcp
