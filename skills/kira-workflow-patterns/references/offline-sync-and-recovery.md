---
title: Offline sync, optimistic undo, and conflict recovery contract
category: components
severity: Barrier
---

# Offline sync, optimistic undo, and conflict recovery

Modern Web, Desktop, and Mobile products operate across spotty mobile networks, sleep-wake cycles, and concurrent collaborators. Never assume an always-online connection, and never lose user input when a request fails.

## The five-state local-first sync machine

Every user mutation and persistent workspace must model five explicit states without blocking routine work:

| State | User experience and visual contract |
| --- | --- |
| `1. synced` | Quiet baseline; zero noisy `"All changes saved!"` banners flashing on every keystroke; subtle timestamp or quiet synced indicator in document chrome only when document-centric |
| `2. optimistic_pending` | UI updates in **`0ms`** on user action (checking a task, moving a row, archiving an item) while network request runs in background; if reversible, surfaces a non-blocking `Undo` window (`8000ms+`, timer paused on hover/focus) |
| `3. offline_queued` | When connectivity drops, displays one calm, non-modal status pill or top strip (`Offline. 3 changes saved locally and will sync when reconnected.`). Never pop up blocking modal error alerts on every offline click, and keep read and draft actions operable where local cache permits. |
| `4. syncing_reconnected` | Automatically flushes queued mutations idempotently on reconnect; transitions status pill quietly back to `synced` |
| `5. conflict_or_rejected` | If an optimistic mutation fails permanently or hits a concurrent edit conflict: **never discard the user's typed or edited payload!** Roll back or badge the specific affected item with a clear non-color warning marker, preserve the user's draft locally, and open an actionable recovery or diff-merge view |

## Optimistic Undo vs Pre-Action Confirmation Ladder

Match interruption weight strictly to reversibility and blast radius:

| Blast radius | Required pattern |
| --- | --- |
| **Frequent & reversible** (archive, trash with 30-day recovery, move folder, dismiss item, toggle status) | **Execute immediately (`0ms`) + Undo toast** (`8000ms+` paused on hover/focus, plus `Cmd+Z` / `Ctrl+Z` shortcut where applicable). Zero `"Are you sure?"` modal! |
| **Irreversible single-item or shared impact** (permanently purge file, revoke active API key, remove team member, send external invoice) | **Verb-plus-object Confirmation Dialog** (`Revoke production API key?`), plain loss summary, `Cancel` focused by default, `Revoke key` destructive button |
| **Catastrophic workspace / repository / account destruction** | **Typed-name or `1800ms` Hold-to-Confirm gate** stating exact counts of destroyed child resources |

## Side-by-side Conflict Resolution flow

When local edits collide with newer server edits on the same fields:

1. Show **only the conflicting fields or lines**, not unchanged noise.
2. Label sides unambiguously: **`Your local version` with timestamp** versus **`Current shared version` with author and timestamp**, never cryptic `"HEAD"` versus `"incoming"` outside developer Git tools.
3. Provide three clear actions: `Keep your version`, `Accept shared version`, or `Edit merged version` before saving.

## Personality hooks

- `minimalism`: Quiet `12` unit status pill in header chrome (`Offline · 2 queued` with vector cloud-off glyph, zero middle-dot decorative abuse elsewhere), crisp inline field diff highlights.
- `brutalism`: Explicit `[OFFLINE: 2 QUEUED]` / `[CONFLICT]` inverted status cell in top structural bar, `0ms` state snap, two-column raw diff grid.
- `neobrutalism`: High-contrast amber `status.warning.subtle` pill with `2` unit ink border and `2px 2px 0` shadow when offline or conflicted.
- `typewriter`: Stamped ledger margin status (`UNSYNCED DRAFT`) with carbon-strikeout and redline insertion marks in conflict comparison views.
- `tactile-spatial`: Compact status capsule in floating toolbar that expands smoothly on tap to inspect queued changes.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| User types a 300-word comment, hits Save on a flaky train connection, sees `"Network Error"`, and loses all 300 words | Persist draft payload locally before firing network mutation, keep input populated on failure, and offer `Retry` or offline queueing |
| Archiving an email or deleting a list row into Trash pops up an `"Are you sure? Yes / No"` modal every single time | Execute immediately and provide an `8000ms+` hover-paused `Undo` toast plus `Cmd+Z` / `Ctrl+Z` |
| Dropping offline triggers five stacked red assertive `role="alert"` error toasts as background polls fail | Consolidate connectivity state into one calm polite `Offline` status pill and pause noisy poll error toasts until reconnect |
| Optimistic checkbox toggle fails on server, silently leaving UI checked until the user refreshes and finds their work gone | Revert or mark the failed item visibly with an inline `Retry` indicator and polite screen-reader announcement |
| Sync conflict dialog asks `"Overwrite remote with local? OK / Cancel"` without showing what changed | Display the exact conflicting values side-by-side labeled `Your local version` and `Current shared version` |
