---
title: Anti-slop visual and copy guardrails
category: invariants
severity: Barrier
---

# Anti-slop visual and copy guardrails

AI-generated interfaces and prose share recognizable clichés that erode trust on sight. Every Kira personality enforces these visual and writing exclusions.

## 1. Visual anti-slop laws

1. **Zero emoji and zero AI sparkles in UI chrome.** Never use emoji glyphs or four-point sparkle stars as navigation icons, status markers, feature bullets, empty-state art, or AI action triggers. Use one consistent vector icon set with `currentColor` fills or strokes matched to adjacent text weight.
2. **Zero unrequested purple, indigo, or neon mesh glows.** Never add decorative radial blur blobs, aurora meshes, pervasive glassmorphism across content cards, or rainbow gradient borders unless the user's explicit brand palette demands it.
3. **Zero fake sequence numbering.** Never stamp `01`, `02`, `03` markers onto feature cards or sections unless the items represent a literal ordered step sequence or chronological timeline.
4. **Zero mandatory ALL-CAPS eyebrow clutter.** Do not place a tracked-out uppercase eyebrow label above every heading, and do not join metadata strings with decorative middle-dot chains or trailing right-arrow glyphs on every link.
5. **Zero single-word headline tricks.** Never italicize, bold, or recolor one isolated word inside a headline for artificial drama. Let composition, scale, and plain phrasing carry emphasis.
6. **Zero SaaS card-soup.** Do not chop cohesive content into grids of identical rounded boxes with identical soft shadows. Apply Coco Chanel's subtraction check before finishing: inspect the screen and remove one unnecessary border, wrapper, or badge.

## 2. Prose and documentation anti-slop laws

Derived from `unslop` and `deslop`, every specification, tooltip, onboarding note, and doc string must follow these rules:

1. **Banned AI vocabulary.** Never write `additionally`, `crucial`, `delve`, `enhance`, `foster`, `landscape`, `pivotal`, `showcase`, `testament`, `underscore`, `vibrant`, `utilize`, or `leverage`. Use plain words such as `use`, `important`, `show`, and `build`.
2. **Direct verbs over puffery.** Write `is` or `has`, never `serves as`, `stands as`, `boasts`, or `features`. Cut `"not just X, but Y"` framing, trailing `-ing` filler clauses, forced rules of three, and self-restating bold lead-ins.
3. **Concrete mechanisms over mood.** State what a control does or give the exact number. Delete any sentence that could appear unchanged in an unrelated product's marketing page.

## 3. Interface microcopy laws

1. **Verb-first action labels matched across the whole flow.** Every button starts with a concrete verb naming what happens: `Save changes`, `Publish post`, `Export CSV`. Never write `Submit`, `OK!`, or `Let's go!`. Keep one noun and one verb per concept across the entire flow: a button labeled `Publish` triggers a toast reading `Published`, never `Item went live`.
2. **Sentence case by default.** Write headings, buttons, menus, and labels in natural sentence case. Never mix Title Case and sentence case across peer controls.
3. **Toggles describe the ON state.** Name every switch or checkbox positively for what happens when active: `Send read receipts`, never `Don't send read receipts`.
4. **Calm, instructive inline errors.** Place error copy directly beside the failed field and state how to fix it: `Choose a password with at least 12 characters` or `Unable to save. Check your connection and try again.` Never write `Oops!`, never blame the user, never use exclamation marks in errors, and never write `"we"` to deflect failure.
5. **Undo beats confirmation; confirmations name verb plus object.**
   - For frequent, reversible actions such as archiving, moving, or trashing, act immediately and surface an Undo window: `Project archived. Undo`.
   - Reserve pre-action confirmation modals for irreversible, shared, or bulk destruction. Title the modal with verb plus object (`Delete 'Q4 Forecast'?`, never `Are you sure?`), state exact loss counts in the body, and label buttons `Delete forecast` and `Cancel`, never `Yes` and `No`. Require typing the resource name only for workspace, account, or repository destruction.
6. **Forward-pointing empty states and example placeholders.**
   - Empty states explain what belongs here and offer one primary action (`No invoices yet. Create an invoice to bill a client.`), or offer `Clear filters` when a search returns zero matches.
   - Input placeholders show a realistic format example such as `alex@company.com`, never an instruction that disappears on focus.
7. **Whole-string localization.** Write complete translatable message templates with plural-aware locale formatting rather than concatenating string fragments around variables.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Empty state or AI button renders a sparkle or magnifying-glass emoji glyph as an icon | Replace with a vector icon from the single active icon set using `currentColor` |
| Three non-sequential benefit cards carry `01`, `02`, `03` badges and ALL-CAPS eyebrows | Delete the numbers and eyebrows; let the card headings carry hierarchy |
| Form ends with a button labeled `Submit` and a dialog asking `Are you sure?` with `Yes` and `No` | Rename button to the exact verb plus object, and label confirmation buttons `Delete item` and `Cancel` |
| Error banner reads `Oops! Something went wrong!` | State what failed and the exact recovery action in calm, plain prose without exclamation marks |
| Toggle label reads `Disable email alerts` | Flip polarity to the positive ON state: `Send email alerts` |
| Copy contains `utilize`, `seamlessly`, `delve`, `showcase`, or `"not just X, but Y"` | Rewrite with plain verbs and concrete facts |
