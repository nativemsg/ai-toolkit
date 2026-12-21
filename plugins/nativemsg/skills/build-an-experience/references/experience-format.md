# Experience format (RCS Experience Schema 1.0.0)

A quick reference for drafting experience JSON. `validate_experience` is the final word: it runs the same checks as `create_experience` and `update_experience`. Full schema and worked examples: https://playbook.nativemsg.com/rcs-experience-schema

## Tool arguments

`create_experience`, `update_experience` and `validate_experience` take:

- `name`: 1 to 100 characters.
- `workflows`: an array of workflows (below).
- `welcome_workflow`: the name of the workflow a new visitor sees first. It must name a workflow in the same experience.

## Workflow

| Field | Notes |
|---|---|
| `name` | Unique in the experience. Must not start with `nm:`. |
| `intents` | **Required.** What triggers the workflow: names as strings, or `{ "name": ... }` objects. Two built-in intents: `nm:start` runs when a conversation starts, and `nm:unrecognized` catches replies that match nothing (use it for the fallback workflow). Use `[]` for a workflow that only runs from a button, `execute` or `goto`. |
| `keywords` | Optional trigger words: `{ "name": ..., "values": [{ "value": ..., "expressions": [...] }] }`. |
| `expressions` | Optional example phrases for matching free text. |
| `actions` | **Required.** The steps, run in order. |

## Action

Each action does one main thing. The common ones:

| Key | What it does |
|---|---|
| `send.message` | Sends a message (shape below). |
| `send.request` | Calls an outside HTTPS API. Requires `url`. Also `method`, `headers`, `dataFormat` (`json`, `text`, `form`), `content` (for POST, PUT, PATCH), `response` (maps reply fields to attributes), `retries`, and `fallback` (a workflow or action to run on failure, always set it). |
| `send.populate` | Pulls nested values out of a saved reply into attributes. |
| `waitFor` | Waits for the contact's reply. Requires `data` (such as `message`, `text`, `quick reply`, `number`, `datetime`) and `content` (the attribute to save it to: a letter first, then letters, digits or underscores). Optional `timeout` as an ISO 8601 duration (`PT30S`, `PT15M`, `PT1H`; not `15m`), `executeOnTimeout`, `executeOnError`. |
| `validation` | Checks the reply a `waitFor` just saved. Put it **on the same action as the `waitFor`**, not as an action of its own. Requires `content` (the attribute) and `pattern` (a regex). Optional `executeOnError`: what to run when the reply doesn't match, usually a message followed by the same `waitFor` again. |
| `execute` / `goto` | Runs or jumps to a workflow or action by name. |
| `conditions` | Runs the action only when they're met. Always an array, such as `[{ "channelTypes": ["rcs"] }]`; also `tags` and attribute comparisons. |
| `channel` | Limits the action to one channel type, such as `rcs`. Pair it with a plain-text action for everyone else. |
| `assignTags` | Tags the contact (a name or a list of names). |
| `assignAttributes` / `updateAttribute` | Sets attributes on the contact. |
| `updateSettings` | `conversation.priority` (`normal` or `high`) or `bot.enabled`, used for handing off to a person. |
| `subscribe` | `true` subscribes the contact to the channel. Only after they opt in. |
| `delay` / `pause` | Waits before the next step. |

An action key that isn't in the schema saves without an error but does nothing. To ask a question and save the answer, use `waitFor`, never `input`.

## Message (`send.message`)

| Field | Limits |
|---|---|
| `text` | Up to 3,072 characters. Placeholders like `{firstName}` work for attributes set earlier. |
| `title` | Up to 200 characters. |
| `media` + `mediaType` | A URL and one of `image`, `video`, `audio`, `file`. |
| `buttons` | Up to 4. Needs a `title` or `media` on the message. |
| `quickReplies` | Up to 11. |
| `carousel` | 2 to 10 rich cards. |
| `richCard` | Layout: `cardOrientation` (`VERTICAL`, `HORIZONTAL`), `mediaHeight` (`SHORT`, `MEDIUM`, `TALL`), `imageAlignment` (`LEFT`, `RIGHT`). |

**Carousel cards:** `title` (up to 200 characters), `description` for the card text (up to 2,000 characters, not `subtitle`), `imageUrl` for an https image, and up to 4 `buttons`. Give every card an image of the same shape. Cards without one save, but `validate_experience` warns because they arrive as empty messages on RCS senders.

## Buttons and quick replies

Both need a `type`. Titles are up to 25 characters, and payloads up to 1,000. `postback`, `weburl` and `call` buttons need both a `title` and a `payload`, even when `execute` is set (for a postback, the payload can repeat the title).

| Type | Use |
|---|---|
| `postback` | Runs a workflow: set `execute` to its name. |
| `text` | Sends the title back as the contact's reply. |
| `weburl` | Opens a link: the URL goes in `payload`. Optional `webviewViewMode` (`FULL`, `HALF`, `TALL`). |
| `call` | Dials the number in `payload`. |
| `calendar` | Adds an event: `eventTitle`, `startTime`, `endTime` (ISO). |
| `viewLocation` | Shows a place: `query`, or `latLong` and `label`. |
| `location` / `datetime` | Asks the contact to share a location or pick a date and time. |

iPhones show only the first two buttons on a card, so put the most important one first.

## Minimal example

A welcome menu with two choices, one captured and checked value, and a fallback:

```json
{
  "name": "Bloom Salon Booking",
  "welcome_workflow": "welcome",
  "workflows": [
    {
      "name": "welcome",
      "intents": ["welcome"],
      "actions": [
        { "send": { "message": {
          "text": "Hi! Welcome to Bloom Salon. What can we help with?",
          "quickReplies": [
            { "type": "postback", "title": "Book a visit", "payload": "BOOK", "execute": "book" },
            { "type": "postback", "title": "Opening hours", "payload": "HOURS", "execute": "hours" }
          ]
        } } }
      ]
    },
    {
      "name": "book",
      "intents": ["book"],
      "actions": [
        { "send": { "message": { "text": "What day works best for you?" } } },
        {
          "name": "ask_day",
          "waitFor": { "data": "message", "content": "preferred_day", "timeout": "PT10M", "executeOnTimeout": "welcome" },
          "validation": { "content": "preferred_day", "pattern": "^[A-Za-z]{3,}.*$", "executeOnError": ["bad_day", "ask_day"] }
        },
        { "send": { "message": { "text": "Thanks! We'll confirm a time on {preferred_day} shortly." } } }
      ]
    },
    {
      "name": "bad_day",
      "intents": [],
      "actions": [
        { "send": { "message": { "text": "Please reply with a day, like Tuesday." } } }
      ]
    },
    {
      "name": "fallback",
      "intents": ["nm:unrecognized"],
      "actions": [
        { "send": { "message": {
          "text": "Sorry, I didn't catch that.",
          "quickReplies": [{ "type": "postback", "title": "Main menu", "payload": "MENU", "execute": "welcome" }]
        } } }
      ]
    },
    {
      "name": "hours",
      "intents": ["hours"],
      "actions": [
        { "send": { "message": { "text": "We're open Tuesday to Saturday, 9am to 7pm." } } }
      ]
    }
  ]
}
```

A complete experience also needs STOP, START and HELP handling (see the `stay-compliant` skill). Run `validate_experience` before saving.
