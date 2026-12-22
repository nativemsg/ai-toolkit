---
name: launch-your-sender
description: Take a nativeMsg RCS sender from testing to live with customers, including creating the sender with the right brand details, preparing for carrier review, starting the launch, and tracking its status. Use whenever the user wants to create or edit an RCS sender (`create_channel` or `update_channel` with `channel_type` rcs), asks how to go live, launch or reach real customers, or checks launch status.
---

# Launch your sender

Before launch, a sender can only message its tester phones. Launching takes it through carrier review so it can reach every customer. nativeMsg handles registration and the review with the carriers. Never name carriers to the user; say "the mobile carriers."

## What you can and can't do here

- **You can:** create the sender (`create_channel`), test it, check readiness, and track launch status with `get_rcs_sender_status`.
- **You can't:** submit the launch, answer reviewer feedback or withdraw a launch. The user does those in the nativeMsg app with **Start launch**, or their developers use the API. Guide: https://playbook.nativemsg.com/api-reference/guides/launch-an-rcs-sender

## 1. Check the plan

Launching needs the Launch, Scale or Enterprise plan. The free Build plan is for testing only: one sender, running one experience, on tester phones. It can't launch. If they're on Build, explain that and let them know plans are managed in their nativeMsg account. Don't quote prices or promote plans.

## 2. Create the sender with the right details

Launch needs the business's own brand details.

- **Already have a sender (from the onboarding wizard or the defaults)?** Edit it with their details using `update_channel` and `config.data`, rather than creating a new one. Updating an RCS sender resubmits its registration, so the server asks for `force`: confirm the changes with the user first. The display name, logo, banner, color and contact details can be edited, but the **brand and country set at creation can't**. If the sender was created with the default brand or the wrong country, editing won't fix it: tell the user, and suggest contacting nativeMsg support before they launch.
- **No sender yet?** Create one with their details. An RCS channel is the sender. `create_channel` with `channel_type: "rcs"`, the experience's id, and `config.data` holding the brand details:

| Field | Rule |
|---|---|
| `name` | Shown on phones. Up to 40 characters: letters, digits, spaces and `' , . - _` |
| `description` | Up to 100 characters |
| `brand` | Defaults to `name` |
| `countryCode` | Two-letter country code, and a country nativeMsg supports |
| `color` | `#RRGGBB`, readable on white (contrast at least 4.5:1) |
| `logo` | Image URL, exactly 224×224, at most 50 KB |
| `hero` | Banner image URL, exactly 1440×448, at most 200 KB |
| `privacyPolicy`, `termsOfService` | Required public URLs |
| `websites`, `phones`, `emails` | Contact details people see, each with a label |
| `useCase` | `TRANSACTIONAL`, `PROMOTIONAL`, `OTR` or `MULTI_USE` (default) |

Don't send `senderName`; nativeMsg generates it.

Use these exact field names. Others, such as `displayName`, `logoUri`, `heroUri`, `website`, `phoneNumber` or `termsAndConditions`, are rejected with a bare "Bad Request". Contact details are lists of objects, even for one value. Phone numbers must be valid numbers in +E.164 form: area code 555, such as +1 555 555 0100, is not a valid number. Example:

```json
{
  "channel_type": "rcs",
  "experience_id": 123,
  "name": "Bloom Salon",
  "config": {
    "data": {
      "name": "Bloom Salon",
      "description": "Book cuts, color and blowouts by text",
      "brand": "Bloom Salon",
      "countryCode": "US",
      "color": "#7A2E4D",
      "logo": "<https URL of the 224×224 logo>",
      "hero": "<https URL of the 1440×448 banner>",
      "privacyPolicy": "https://example.com/privacy",
      "termsOfService": "https://example.com/terms",
      "websites": [{ "label": "Website", "url": "https://example.com" }],
      "phones": [{ "label": "Call us", "phone": "+13125550199" }],
      "emails": [{ "label": "Email us", "email": "hello@example.com" }]
    }
  }
}
```

**Warn before creating:** the brand, country and generated sender name can't be changed afterward, and there are no drafts. Other details, like the display name, logo, banner, color and contact details, can be edited later. Confirm the brand and country with the user first.

If the response has `findings`, fix every field listed and try again. Then wait for `READY_FOR_TESTING` and test on a phone (`test-on-your-phone`).

## 3. Get ready for review

Most rejections are avoidable. Before the user clicks **Start launch**, check:

- The experience handles **STOP** (opt-out) and **START**, and STOP replies confirm the opt-out using the word STOP. HELP gives a way to reach the business.
- Opt-in is clear: wherever customers sign up says they'll get messages from this brand, and that page is on the brand's own website domain.
- The privacy policy and terms pages load and belong to the brand.
- The contact email is a company address, not a free email account, and the company phone isn't the same as the contact person's own number.
- Logo and banner meet the sizes above, and the brand details match the business's legal name and website.

The launch form asks further questions that vary by country and change over time, such as business details, use case and contacts, and some ask for documents. In the US, a tax document is optional but helps.

## 4. Track the launch

Use `get_rcs_sender_status` and explain `senderStatus` in plain words:

| Status | Tell the user |
|---|---|
| `READY_FOR_TESTING` | Ready to test and to launch |
| `PENDING_LAUNCH` | Launch submitted, review not started yet |
| `SENDER_UPDATE_REQUIRED` | Reviewers want the sender details changed. They fix it in the app, or you update the sender with `update_channel` after they approve the change. Changing an RCS sender resubmits its registration, so the server asks for `force`. |
| `LAUNCHED_IN_PROGRESS` | Going live carrier by carrier |
| `LAUNCHED_PARTIAL_SUCCESS` | Live on some carriers, not all yet. They can launch again for the rest. |
| `LAUNCHED` | Live. They can now send to opted-in customers (`run-a-campaign-safely`) |

If a reviewer asks for changes or rejects the launch, the details and feedback are in the app's launch screen. They fix the answers there and resubmit.

## Timing

Never give a single number. Carrier review takes days to weeks, and the carriers don't commit to a turnaround time. Once launched in a country, the sender's tester phones are removed automatically.
