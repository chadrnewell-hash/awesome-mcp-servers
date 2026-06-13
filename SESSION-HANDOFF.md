# Session Handoff — Implement Walk & Talk Contact-Page Changes

**Give this file to a new session that is scoped to the radiusos.ai frontend repository.**

## Why this handoff exists

The original work was started on a mobile device, and the session got pinned to the wrong repository: `chadrnewell-hash/awesome-mcp-servers` (a curated markdown list with no product code). All GitHub access and the working directory were locked to that repo, so the actual radiusos.ai UI changes could not be implemented there.

The design/copy work is done and lives as a spec. This file tells the next session how to pick it up and ship the real code.

## What's already done

- **Spec:** `walk-and-talk-ui-spec.md` (in the `awesome-mcp-servers` repo, on branch `claude/improve-walk-talk-ui-IS3W3`)
- **PR to cite:** chadrnewell-hash/awesome-mcp-servers#1 — "Add Walk & Talk contact-page UX spec"
- **Investigation:** confirmed against the live product (Test Space → Contacts → Chad Newell Jr. → Walkthroughs tab) on 2026-06-13

Copy the full spec from PR #1 / `walk-and-talk-ui-spec.md` into the new session. The summary below is enough to start, but the spec is the source of truth.

## First steps for the new session

1. **Confirm you are in the radiusos.ai frontend repo** (not the markdown list). Check that GitHub access and the working directory both point at the frontend.
2. **Locate the contact-page entry point.** Search the codebase for the current button copy and routes:
   - `"Record a walkthrough"` (button label on the contact header)
   - `"Walkthroughs"` (left nav item + contact tab)
   - `"Review walkthrough"` (post-capture screen)
   - the recorder route, around `/walkthrough/:id/record`
   - `"How Walk & Talk works"` (help link in the empty state — the one place the real feature name appears today)
3. **Develop on a feature branch** and open a PR in the frontend repo, citing chadrnewell-hash/awesome-mcp-servers#1 for the design rationale.

## What to implement (confirmed with the product owner)

### 1. Desktop click → phone-handoff modal (the critical fix)
Today, clicking "Record a walkthrough" on desktop opens the recorder immediately and grabs the laptop webcam — users film a selfie instead of the space. On desktop / non-mobile viewports, the click must open a modal instead of the recorder:
- **Title:** Start a Walk & Talk on your phone
- **Value line:** Walk the space, talk it through, snap photos. We'll turn it into a written update with tasks.
- **QR code** deep-linking to the recorder on the user's phone with this contact pre-wired (lands on the contact's record screen, not the app home).
- **"Send link to my phone"** fallback (SMS or email — see open question).
- **"I'm already on my phone — open the recorder anyway"** small escape hatch at the bottom (tablets, deliberate desktop capture).
- **Footer link:** How Walk & Talk works.
- On **mobile**, keep current behavior — open the recorder directly, no modal.

### 2. Button copy / microcopy / tooltip / icon
- **Button label:** `📱 Start a Walk & Talk`
- **Microcopy** (small, muted, near the button): On your phone
- **Tooltip:** Walk the space with your phone. Talk through what you see and snap photos as you go. RadiusOS writes the update and pulls out follow-up tasks.
- **Icon:** keep the phone icon as reinforcement (optional record-dot overlay); the "On your phone" microcopy carries the mobile-only signal, not the icon alone.

### 3. Naming pass — unify on "Walk & Talk"
Retire "walkthrough" as user-facing copy. Full scope:

| Surface | Today | Proposed |
|---|---|---|
| Button (contact header) | Record a walkthrough | Start a Walk & Talk |
| Contact tab | Walkthroughs | Walk & Talks |
| Left nav | Walkthroughs | Walk & Talks |
| Post-capture screen | Review walkthrough | Review your Walk & Talk |
| Empty-state heading | Walkthroughs live here once you've recorded one | Your Walk & Talks live here |
| Help link | How Walk & Talk works | (already correct) |

**Minimum scope** if full rename is too costly (routes/DB strings): rename **the button** and **the post-capture screen header** only.

### 4. First-time education hint
On the first contact a new user views, anchor a one-time, dismissable tooltip to the button: "📱 New: Walk & Talk — narrate a site visit, get a written update back. Tap to try." Never returns once dismissed.

## Open questions to resolve during implementation

1. **Rename scope:** full unification across all five surfaces, or the minimum (button + post-capture header)? Depends on how deep "walkthrough" is wired into routes/DB.
2. **Send-link-to-phone channel:** SMS, email, or both? Depends on what contact info is verified on the user's account.

## Separate bug to file (not part of this work)

Sample-data restore is incomplete for Sequences: after clearing and restoring sample data, the "welcome" sequence shows the banner "A sample 3-step email sequence shows how multi-touch outreach works" but has **0 steps**. The restore rehydrates the sequence record but not its steps. Recommend a separate ticket.

## Notes on the scope split (so it doesn't recur)

The blocker was that GitHub access was restricted to a single repo (`chadrnewell-hash/awesome-mcp-servers`) and the working directory pointed at that same markdown-list repo. To fix: launch the new session with both the **working directory** and the **GitHub access scope** pointed at the radiusos.ai frontend repo. If unsure whether the frontend is even a git repo (vs. a no-code platform like Webflow/Bubble/Retool/internal builder), determine that first — if there's no repo, this spec is the deliverable and a developer applies it in the platform editor.
