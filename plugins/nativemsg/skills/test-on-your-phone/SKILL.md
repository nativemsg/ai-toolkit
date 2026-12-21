---
name: test-on-your-phone
description: Put a nativeMsg experience on the user's own phone to try it, using tester devices. Use when the user wants to test, preview, try or see an experience on a phone.
---

# Test on your phone

A sender that hasn't launched can message only its tester devices. Testing is free and nothing reaches customers.

1. **Find the sender first.** `list_channels`. An RCS channel is the sender. Many users already have one: the nativeMsg app's onboarding wizard offers to create it, with values filled in that they can keep or change. Use it if it exists.

   If they skipped that step, offer two ways to create one:
   - **Fastest: use the defaults.** `create_channel` (`channel_type: "rcs"` and the experience's id) with no brand details. nativeMsg fills in the values, so the user can try the experience on their phone in minutes with nothing to prepare. They can edit most details later, like the display name, logo and colors, but **not the brand**, which is fixed when the sender is created. If they plan to launch, suggest setting their own brand now.
   - **Their own brand:** create it with their name, logo, banner, color, country and privacy and terms links (`launch-your-sender` step 2). Confirm the brand and country first, because those can't be changed later. The rest can be edited at any time.

   **Free (Build) accounts get one sender, running one experience.** If the sender already runs a different experience, explain the limit and offer to build the new idea into the existing experience (`update_experience`), or mention that other plans allow more senders, managed in their nativeMsg account. Don't create a second sender.

   A new sender starts `PENDING`. Check `get_rcs_sender_status` about every 30 seconds until it shows `READY_FOR_TESTING`, usually within minutes.
2. **Add the phone.** Ask for the user's mobile number with country code, then `add_tester_device`. The phone gets an invitation it must accept.
3. **Wait for acceptance.** Ask the user to accept the invite on their phone, then check `get_tester_device` until `inviteStatus` is `APPROVED`. If it shows `UNSUPPORTED`, the phone or carrier can't receive RCS from this sender yet. Say so plainly.
4. **Start the conversation.** `start_tester_conversation` sends the experience's opening step exactly as a customer would see it. Calling it again restarts the test.
5. **Try a failure path too:** a wrong answer, a skipped step, a timeout. Fix anything that breaks, then restart the test.

Note: `check_rcs_capability` can report a tester phone as unreachable before the sender launches, even though that phone receives tester messages. Trust `get_tester_device` for tester phones.

When the user is happy with it, explain the next step: launching their sender with the mobile carriers so it can reach every customer (`launch-your-sender`).
