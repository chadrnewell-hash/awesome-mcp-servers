# Walk & Talk — Contact Page UX Spec

Handoff doc for the radiusos.ai frontend team. This is a design/copy spec, not code — the implementation lands in the radiusos.ai frontend repo. Investigated against the live product (Test Space → Contacts → Chad Newell Jr. → Walkthroughs tab) on 2026-06-13.

## TL;DR

The "Record a walkthrough" button on a contact starts the camera recorder immediately, on any device. On desktop that means it grabs the laptop webcam and the user films a selfie instead of a space. The fix is three things working together:

1. **Desktop click opens a phone-handoff modal**, not the recorder.
2. **Copy and naming unify around the real feature name, "Walk & Talk,"** and signal the mobile context explicitly.
3. **The phone icon stops carrying the "mobile-only" message alone** — microcopy does that job.

## Problems (confirmed against the live product)

1. **Critical — desktop click opens the recorder with the webcam, no warning.** Clicking "Record a walkthrough" on desktop navigates straight to `/walkthrough/{id}/record` and activates the front-facing camera. The user ends up recording themselves instead of the site. There is no device gate, no handoff, no warning.
2. **The button is device-agnostic in copy and behavior.** "Record a walkthrough" gives a desktop user no signal this is a phone flow, and behaves identically on laptop and phone even though only the phone produces a usable result.
3. **The Walk & Talk brand is hidden.** The feature is named "Walk & Talk" (the only place it appears today is the "How Walk & Talk works" help link in the empty state). The button, left nav, contact tab, and post-capture screen all say "walkthrough." Users never see the real product name at the moment of action.
4. **"Walkthrough" is overloaded.** It appears on the left nav, the contact tab, the button ("Record a walkthrough"), and the post-capture screen ("Review walkthrough") — four surfaces, slightly different meanings, while the actual feature name only shows up in a help link.
5. **The empty state explains the feature well; the button doesn't.** The Walkthroughs-tab empty state already reads: "Open RadiusOS on your phone, tap Record a walkthrough on this customer. Talk through what you see, snap photos as you go. We write the recap, draft the tasks, and save it here." But a desktop user who clicks the header button never sees it — they go straight to the selfie.

## Recommended design

### 1. Desktop click → phone-handoff modal

On desktop (and any non-mobile viewport), clicking the button opens a modal instead of the recorder. The modal is the primary education moment — the click teaches the user what Walk & Talk is.

Modal contents:

- **Title:** Start a Walk & Talk on your phone
- **Value line:** Walk the space, talk it through, snap photos. We'll turn it into a written update with tasks.
- **QR code** that deep-links to the recorder on the user's phone with this contact pre-wired (lands on this contact's record screen, not the app home).
- **"Send link to my phone"** fallback (SMS or email to the verified contact on the user's account) for when the phone isn't in hand.
- **"I'm already on my phone — open the recorder anyway"** escape hatch, small, at the bottom (covers tablets and the rare deliberate desktop capture).
- **Footer link:** How Walk & Talk works (existing help article).

On mobile, the button opens the recorder directly as it does today — no modal.

### 2. Button label, microcopy, tooltip, icon

- **Button label:** `📱 Start a Walk & Talk`
- **Microcopy** (small, muted, under or beside the button): On your phone
- **Tooltip (hover):** Walk the space with your phone. Talk through what you see and snap photos as you go. RadiusOS writes the update and pulls out follow-up tasks.
- **Icon:** Keep the phone icon as a visual anchor; optionally add a small record-dot overlay so it reads as "phone + action" rather than "phone the noun." The icon reinforces the label — it does not carry the mobile-only meaning by itself (see §4).

### 3. Naming pass — unify on "Walk & Talk"

Retire "walkthrough" as user-facing copy; make "Walk & Talk" the name of both the feature and the artifact.

| Surface | Today | Proposed |
|---|---|---|
| Button (contact header) | Record a walkthrough | Start a Walk & Talk |
| Contact tab | Walkthroughs | Walk & Talks |
| Left nav | Walkthroughs | Walk & Talks |
| Post-capture screen | Review walkthrough | Review your Walk & Talk |
| Empty-state heading | Walkthroughs live here once you've recorded one | Your Walk & Talks live here |
| Help link | How Walk & Talk works | (already correct) |

**Minimum acceptable scope** if the full rename is too large (renames may touch DB strings and routes): rename **the button** and **the post-capture screen header**. Those two carry the most weight.

### 4. Where the value gets taught (priority order)

1. **The handoff modal** — primary education moment; every desktop click reinforces what the feature is.
2. **The button label** — names the brand at the moment of intent.
3. **The empty-state copy** on the Walk & Talks tab — already strong; rename only.
4. **First-time hint** — on the first contact a new user views, anchor a one-time, dismissable tooltip to the button: "📱 New: Walk & Talk — narrate a site visit, get a written update back. Tap to try." Never returns once dismissed.
5. **Help Center article** — linked from the modal footer so users can go deeper without leaving the flow.

### 5. Icon rationale

The phone icon was originally meant to hint "mobile only" and is failing — not because it's the wrong icon, but because an icon can't carry that meaning alone (a phone icon could equally mean "call," "phone settings," or "view number"). Keep the icon as reinforcement; let the "On your phone" microcopy do the unambiguous signaling. Lesson: don't ask icons to teach — ask them to reinforce a label that already teaches.

## Open questions for the team

1. **Rename scope:** full unification across all five surfaces, or the minimum (button + post-capture header)? Depends on how deep "walkthrough" is wired into routes/DB.
2. **Send-link-to-phone channel:** SMS, email, or both? Depends on what contact info is verified on the user's account.

## Appendix — separate bug found during investigation

**Sample-data restore is incomplete for Sequences.** After clearing sample data and restoring it, the Sequences view shows a "welcome" sequence with the banner "A sample 3-step email sequence shows how multi-touch outreach works," but the sequence has **0 steps** ("No steps yet"). The restore rehydrates the sequence record but not its steps. Unrelated to Walk & Talk — filed here so it isn't lost. Recommend a separate ticket.
