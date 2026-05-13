# Walk & Talk CTA — Contact Page UI Spec

Handoff doc for the radiusos.ai frontend. Recommendations for the entry-point button, icon, and tooltip that launches the Walk & Talk capture flow from the contact page.

## Problem

The current entry point is a button labeled **"Record Walkthrough"** with a lock icon and a tooltip reading:

> Talk through what happened. RadiusOS turns your voice and photos into a clean update with task follow-ups.

Three issues:

1. **"Record Walkthrough"** reads like screen-recording a desktop demo. It doesn't tell the user this is a mobile feature that uses the phone camera to capture a physical space.
2. **The lock icon** doesn't signal "mobile," "camera," or "capture." It actively misleads.
3. **The tooltip** uses past tense ("what happened"), omits the mobile context, doesn't mention photos clearly enough, and calls the output a "clean update" — which is jargon, not value.

## What the user needs to understand at a glance

1. This is a **mobile, in-the-moment capture** flow — not a desktop action.
2. It uses **camera + voice together** — not just narration.
3. The output is a **structured update with task follow-ups**, not raw media.

## Button label

Replace "Record Walkthrough" with one of:

| Option | Why it works |
|---|---|
| **Capture a site walk** (recommended) | "Site walk" is industry-native for trades/PM; "capture" implies on-location |
| **Start a Walk & Talk** | Names the feature directly; pairs well with onboarding |
| **Walk the site on your phone** | Most explicit about device and physicality, but verbose |
| **Record on-site update** | Neutral fallback if "site walk" doesn't resonate with the audience |

Add a small qualifier under or beside the button if there's room:

> *Open on your phone*

## Icon

Drop the lock. Options in order of preference:

1. **Phone with a record dot** — clearest: this is mobile + recording.
2. **Camera + waveform** — communicates the photo + voice combo.
3. **QR icon** — if the desktop click actually surfaces a QR code for a mobile handoff, this is the most honest icon. Confirm what the click does on desktop.
4. **Walking figure with a camera badge** — distinctive but more illustrative than functional.

If the desktop click is really a mobile handoff, the icon should signal handoff (QR or "send to phone"), not just "camera."

## Tooltip

Pick one:

**Short (recommended):**

> Open on your phone, walk the space, and narrate as you snap photos. We turn it into a structured update with follow-up tasks — no typing.

**Two-line, scannable:**

> **Walk the site, talk it through, snap photos.**
> Your phone captures it all. RadiusOS writes the update and pulls out the follow-up tasks.

**Outcome-first:**

> Turn a 2-minute phone walkthrough into a written site update with tasks assigned — just walk, talk, and tap photos as you go.

## Optional: first-use inline hint

If the desktop flow is in fact a QR handoff, add a one-time hint the first time a user sees the button:

> 📱 This one's for your phone — scan a QR code to start.

## Open questions for the team

1. **What does clicking the button do on desktop today?** QR handoff? Email link? Just a description? The right icon depends on this.
2. **Is "Walk & Talk" the official product name** in marketing? If yes, the button should reference it so users connect docs/help to the action.
3. **Is "Walkthrough" used elsewhere in the product** for a different concept (e.g., the "Review walkthrough" screen)? Using the same word for two distinct things is part of why the meaning is muddy — another reason to rename this entry point.
