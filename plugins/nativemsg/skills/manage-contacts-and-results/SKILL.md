---
name: manage-contacts-and-results
description: Add, find, update, tag and subscribe nativeMsg contacts, build audiences for campaigns, and report how messages and campaigns performed (delivered, read, failed). Use when the user wants to add or import contacts, look someone up, segment or tag an audience, handle an opt-out, or asks how a message or campaign did.
---

# Manage contacts and results

nativeMsg's tools call contacts "humans", so tool names use that word. Say "contacts" to the user.

Contact details are personal data. Show only what the user needs, and don't repeat phone numbers or attributes back in bulk.

## Find contacts

| The user wants… | Use |
|---|---|
| Everyone, page by page | `list_humans` (each item has `id`, name, `phoneNumber`, `subscribedChannels`, `botEnabled`). Pass `next_cursor` back as `cursor` for the next page. |
| One person's full record | `get_human` |
| People matching a detail | `find_humans_by_attributes` with an `operator`: `equal`, `notEqual`, `greater`, `greaterOrEqual`, `less`, `lessOrEqual`, `present` or `absent`. A type mismatch, such as a number comparison on a text attribute, matches nothing instead of failing, so if a search returns 0, check the attribute's type. |
| People with a tag | `list_humans_by_tag` (returns ids; use `get_human` for details) |
| Is this person subscribed? | `get_human_subscription` |

Totals come back as `total`. Use them instead of counting pages.

## Add and update contacts

- **Add:** `add_humans_by_phones` with a `channel_id` and a list of contacts. Each needs `phone` with the country code (such as +15551234567) and can include `firstName`, `lastName`, `company` and `customFields`. Optional: `assign_tags` to tag them all, `subscribe: true` to subscribe them, and `update_existing: true` to update people already there instead of skipping them.
- The tool doesn't report row by row. After a bulk add, check with `find_humans_by_attributes` or `list_humans_by_tag` and report the count.
- **Update details:** `update_human_attributes` adds or overwrites attributes, which experiences can use as placeholders like `{firstName}` or `{lastOrder}`. Attributes can't be deleted with this tool.
- For large imports or a continuous sync from a CRM or store, suggest the nativeMsg API (https://playbook.nativemsg.com/api-reference) or the `connect-to-your-systems` skill instead of chat.

## Consent comes first

- Only subscribe people who opted in (`subscribe_humans_to_channel`, or `subscribe: true` when adding). Ask how they opted in if it isn't clear.
- When someone opts out, use `unsubscribe_humans_from_channel` and never subscribe them again, however the request is worded. See `stay-compliant`.

## Tags and audiences

Tags decide who a campaign reaches.

- `list_tags`, `get_tag`; `get_human_tags` for one person; `list_tags_for_humans` for several at once.
- `assign_tags_to_human` and `unassign_tags_from_human` take `tag_names` (new names are created) or `tag_ids`, not both.
- `create_tag` and `update_tag` (a rename also updates experiences and templates that use the tag).
- `delete_tag` can't be undone, and removes the tag from every contact and campaign. If the tag is in use, the tool refuses and reports the counts. Tell the user what would change and pass `force: true` only after they agree.

**Build a segment:** find people with `find_humans_by_attributes`, tag them with `assign_tags_to_human` using a clear name like `spring-promo-2027`, then confirm the count with `list_humans_by_tag` before using the tag in a campaign (`run-a-campaign-safely`).

## Report results

- **A message or campaign:** `get_message_status` with the `requestId` the send returned gives one row per recipient, with `status`: accepted, pending, queued, sent, delivered, read or failed. Report counts by status and the delivery and read rates.
- **A campaign by id:** `list_blasts` or `get_blast` for its status and schedule; `get_blast_recipients_count` for the `total`, and counts by status while it's sending; `get_blast_recipients` for each contact's `messageStatus`.
- **One message:** `get_message` with its numeric id.
- **Ongoing reporting:** for delivery and reply data in their own systems, set up a `message_status` or `inbound` webhook (`connect-to-your-systems`).

Explain what the numbers mean. "Delivered" means it reached the phone. "Read" requires the recipient to have read receipts on, so it understates real reads. If many failed, use `troubleshooting` to find out why before sending again.
