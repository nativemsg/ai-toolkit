# nativeMsg AI Toolkit

Official nativeMsg plugins for AI assistants. Describe the experience you want, like a booking flow, a reorder button or an order update, and your assistant builds it in nativeMsg as a branded RCS experience. Try it on your own phone, then launch your sender and message opted-in customers.

Every plugin here connects to the nativeMsg server (`https://mcp.nativemsg.com/mcp`) and uses the same skills.

| Folder | What it is |
|---|---|
| `plugins/nativemsg/` | The nativeMsg plugin for Claude, and the skills every plugin shares |
| `chatgpt/` | The ChatGPT packaging: manifest, server settings and icons |

## Claude

In Claude Code:

```
/plugin marketplace add nativemsg/ai-toolkit
/plugin install nativemsg@nativemsg
```

Then sign in to nativeMsg when Claude asks. See [plugins/nativemsg](plugins/nativemsg) for the skills.

## ChatGPT

Connect nativeMsg in ChatGPT and sign in to nativeMsg when asked. The ChatGPT package is the files in `chatgpt/` plus the shared `skills/` folder. To build it from the repository root:

```
(cd chatgpt && zip -r -X ../nativemsg-chatgpt.zip plugin.json mcp.json assets)
(cd plugins/nativemsg && zip -r -X ../../nativemsg-chatgpt.zip skills)
```

## Help

- Documentation: https://playbook.nativemsg.com/mcp
- Privacy policy: https://www.nativemsg.com/privacy-policy
- No account yet? Sign up at https://www.nativemsg.com
