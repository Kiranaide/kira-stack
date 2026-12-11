---
title: Agentic and AI workflows behavioral contract
category: components
severity: Barrier
---

# Agentic and AI workflows

Autonomous and AI-assisted interfaces plan multi-step work, stream partial outputs, invoke tools, and mutate state. Traditional chat bubbles and spinning loaders fail these workflows; agentic UI requires explicit **intent visibility, risk-tiered approvals, zero-shift streaming, provenance, and human steering**.

## Core behavioral patterns

1. **Non-binary Step & Plan Tracker:**
   - Expose multi-step plans with six distinct states encoded by both icon shape and label/tone: `pending`, `in_progress`, `awaiting_approval`, `done`, `skipped`, and `failed`.
   - Keep step titles concise (`2` to `6` verb-first words) and allow users to expand completed or active tool calls on demand without dumping `2,000` lines of raw JSON onto the main screen by default.
2. **Zero-shift Streaming Output & Scroll Pinning (`Friction`):**
   - Streaming text, code blocks, and tool cards must reserve stable container geometry and append smoothly without jumping sibling controls (`CLS = 0`).
   - Auto-scroll follow must **disengage immediately** the instant the user scrolls upward to read earlier lines, surfacing a quiet floating `Jump to latest` button rather than yanking their scroll position back to the bottom on every streamed token!
3. **Risk-Tiered Approval Gates (`Barrier`):**
   - Never fatigue users with confirmation popups on reversible read-only lookups or local scratch edits.
   - Gate irreversible, external, financial, or destructive tool executions behind an inline or modal **Approval Card** stating four facts plainly: **Action & Target**, **Exact Scope / Diff Summary**, **Reversibility (`Reversible via Undo` vs `Permanent`)**, and explicit verb-object actions (`Approve deploy`, `Edit parameters`, `Reject`).
4. **Provenance & Citation Chips:**
   - Bind generated claims, numbers, and modified files to compact interactive citation chips or file links that preview or open the exact primary source and line/timestamp. Distinguish `Measured`, `Inferred`, and `Unverified` claims explicitly.
5. **Interrupt, Steer, and Background Continuity:**
   - Every running agent turn or background task exposes an immediate **`Stop` / `Cancel` action** reachable via pointer, touch, and keyboard (`Escape` or documented shortcut) that halts execution cleanly without losing partial output.
   - Long-running delegated tasks surface in a compact non-blocking **Background Status Pill** showing active count and `Needs Approval` alerts while the user works elsewhere.
6. **Granular Diff & Undo Checkpoints:**
   - Group multi-file or multi-record agent mutations into scannable before/after diff blocks sorted by risk, paired with one-click checkpoint rollback or post-run Undo where reversible.
7. **Zero AI-Slop Chrome (`Barrier`):**
   - **Zero four-point sparkle icons, zero glowing purple or cyan rainbow borders, zero anthropomorphic fake typing delays, and zero apologetic chatbot fluff such as `"I would be happy to help you with that!"`.** Present AI tools with the exact same calm industrial craft as every other tool in the product.

## Personality hooks

- `minimalism`: Crisp collapsible `1` unit hairline tool-call rows, monochrome step glyphs with surgical semantic status dots, `tabular-nums` elapsed durations (`1.4s`).
- `brutalism`: Raw terminal-grade structured log cells, `[RUN]` / `[DONE]` / `[HOLD]` bracketed monospace status stamps, `0ms` instant disclosure toggles.
- `neobrutalism`: High-contrast `2` unit bordered Approval Cards with `4px 4px 0` hard offset shadow and distinct risk-tier badges.
- `typewriter`: Archival research-dossier layout with numbered margin footnote citations and ruled diff ledgers.
- `tactile-spatial`: Compact floating Background Status Pill with smooth spring expansion (`Reduced Motion` uses `150ms` opacity fade).

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Streaming response forces scroll-to-bottom on every token even while the user tries to scroll up to read paragraph 1 | Disengage auto-scroll on upward user scroll delta and show a non-intrusive `Jump to latest` button |
| Agent asks `Are you sure?` before reading local files, then runs a production delete with the same generic `Continue` button | Execute safe reads silently and reserve explicit consequence-detailed Approval Cards for irreversible or external writes |
| AI trigger button and streaming frame wear rainbow gradient glow borders and four-point sparkle glyphs | Style AI actions with standard system iconography and the active personality's semantic tokens |
| Running background task shows an uninterruptible spinner with no Stop button or elapsed status | Provide an immediate keyboard-and-pointer-reachable `Stop` control plus active step name and `tabular-nums` timer |
| Generated summary states metrics with no link back to source records or files | Attach interactive provenance chips or direct source links to every factual claim |
