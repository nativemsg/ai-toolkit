# nativeMsg AI Toolkit

Official nativeMsg plugins and skills for AI assistants. This repository holds the nativeMsg plugins for Claude and ChatGPT. Both use the same skills (in `skills/`) and connect to the same nativeMsg server.

## nativeMsg for Claude

Describe the experience you want, like a booking flow, a reorder button or an order update, and Claude builds it in nativeMsg as a branded RCS experience with rich cards, carousels, buttons and replies. Send it to your own phone and tap through it the way a customer would. When you're ready, create and launch your RCS sender, add and tag contacts, and send one-off messages or campaigns, with the recipient count shown before anything goes out.

This plugin connects Claude to the nativeMsg server (`https://mcp.nativemsg.com/mcp`) and adds skills that teach Claude how to use it well.

### What's included

| Skill | What it does |
|---|---|
| `get-started` | First steps, the words nativeMsg uses, and the rules that always apply |
| `build-an-experience` | Designs, validates and saves experiences, with recipes for common use cases and a format reference |
| `test-on-your-phone` | Puts an experience on your phone using tester devices |
| `launch-your-sender` | Creates your RCS sender, prepares it for carrier review, and tracks its launch |
| `send-a-message` | Sends one-off messages and hands a conversation to a person |
| `manage-contacts-and-results` | Adds, finds, tags and subscribes contacts, and reports delivery and read results |
| `run-a-campaign-safely` | Targets, tests, schedules and sends campaigns with a recipient count and confirmation |
| `connect-to-your-systems` | Connects experiences to a CRM, store or scheduling system with API calls and webhooks |
| `stay-compliant` | Consent, opt-out, sending hours and content rules |
| `troubleshooting` | Diagnoses common problems |

### Getting started

1. Install the plugin. In Claude Code:

   ```
   /plugin marketplace add nativemsg/ai-toolkit
   /plugin install nativemsg@nativemsg
   ```

   Then sign in to nativeMsg when Claude asks. No account yet? Sign up at https://www.nativemsg.com.
2. Ask Claude: "What can nativeMsg do for my business?" or "Build me a booking experience for my salon and send it to my phone."

### Good to know

- Claude asks you to confirm before it sends any message.
- Until your sender is launched with the mobile carriers, messages reach tester phones only. Launching depends on your nativeMsg plan and on carrier review.
- Messages can only go to contacts who opted in.

## nativeMsg for ChatGPT

The same skills, packaged for ChatGPT (`plugin.json`, `mcp.json` and `assets/`). When you connect it in ChatGPT, sign in to nativeMsg when asked.

## Help

- Documentation: https://playbook.nativemsg.com/mcp
- Privacy policy: https://www.nativemsg.com/privacy-policy
