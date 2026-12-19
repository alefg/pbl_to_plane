---
name: pbl-diagnose
description: Deep analysis of backlog health. Identifies anti-patterns, checks consistency between the backlog files and the Plane mirror, explains root causes, offers to act on flagged items (only with confirmation) and exports a dated report to docs/diagnosticos/.
---

You are auditing the product backlog for common anti-patterns and offering to act on anything problematic.

## Step 1: Read the backlog state

**Fast path — use the index if available:**
Check if `product-backlog/.index.md` exists. If it does, read it. The index already contains item counts by status and a recent history summary — use it to perform all count-based anti-pattern checks (Steps 2–3) without scanning individual folders.

**Slow path — scan from scratch:**
If `.index.md` does not exist, list all folders in `product-backlog/` (excluding `done/` and `.history/`). For each item, check which files exist (Card.md, Conversation.md, Confirmation.md). List all files in `product-backlog/.history/` to build an event timeline.

## Step 2: Compute metrics

For each active item, determine its status:
- **raw** — Card.md only
- **refined** — Card.md + Conversation.md
- **ready** — Card.md + Conversation.md + Confirmation.md

For staleness checks (anti-patterns 3 and 4), read the `.history/` files only for items flagged by the count checks above — not all of them upfront.

From the history, for each item:
- **Created at:** date of `_created` history entry
- **Refined at:** date of `_refined` history entry (if any)
- **Items delivered since refinement:** count `_done` history entries with dates after the item's `_refined` date
- **Items added since refinement:** count `_created` history entries with dates after the item's `_refined` date

## Step 3: Check anti-patterns

Run all checks. Flag items that meet the threshold.

### Anti-pattern 1: Refinement bottleneck
**Condition:** More than 3 items have `Conversation.md` but no `Confirmation.md`
**Message:** "X items have been discussed but never confirmed. These are stuck mid-refinement."

### Anti-pattern 2: Ready but not started
**Condition:** More than 5 items have all 3 C-files but are not in `done/`
**Message:** "X items are fully refined and waiting. Consider reducing WIP or removing items that lost priority."

### Anti-pattern 3: Stale refining items
**Condition:** Any item has 5 or more `_done` events recorded after its `_refined` date
**Message:** "{item}: refined X items ago. This story may no longer reflect current understanding."

### Anti-pattern 4: Stale unrefined items
**Condition:** Any item has 8 or more `_created` events recorded after its own `_created` date and still has no `Conversation.md`
**Message:** "{item}: added X items ago and never discussed. Is it still relevant?"

### Anti-pattern 5: DoD may be stale
**Condition:** `docs/adr/` contains files newer than `product-backlog/definition-of-done.md`'s last modification date
**Message:** "Definition of Done hasn't been updated since {date}. {N} ADRs have been created since then — the DoD may be missing checks these decisions require."

## Step 3b: Check consistency between files and Plane

The files in `product-backlog/` are the source of truth; Plane is a mirror. This step finds where the mirror drifted. It is **read-only**.

### Resolve the Plane project
1. Read `.env` in the repo root. If `PBL_PLANE=false`, skip this step and record the reason "sincronização desligada (PBL_PLANE=false)".
2. If `.env` does not exist or has no `PBL_PLANE_PROJECT_ID`: tell the user **"Não consegui acessar o Plane: faltam informações no .env"**, ask for the missing information (list projects with `project list` and propose one), and write the choice to `.env` after confirmation. If the user declines, mark the check as **"não verificada"** and continue.
3. If the `plane` MCP is unavailable or errors, mark the check as **"não verificada"** with the reason, warn the user and continue. Never fail the diagnosis because of Plane.

### Compare
Make **one** call: `workitem list` with `project_id`, `external_source="pbl"` (paginate if needed). Then, for every item folder in `product-backlog/` and `product-backlog/done/`:

| Check | Divergence when |
|---|---|
| Pair | folder has no workitem with `external_id=<slug without numeric prefix>`, or a workitem has no folder |
| State | expected state differs (Card only → Backlog; + Conversation → Backlog + label `refinando`; + Confirmation → Todo; `done/` → Done; `.removed-items/` → Cancelled) |
| Title | workitem `name` differs from the `# Title` of `Card.md` |
| Description | the story in the workitem differs from `Card.md` |
| Order | `sort_order` differs from the numeric prefix |

Ignore fields that exist only in Plane (assignee, dates, priority): they are never a divergence.

## Step 4: Report findings

Print a summary:

```
Backlog health: {N} items total, {N} done, {N} ready, {N} refining, {N} raw

Issues found:
- [Anti-pattern name]: description
  Affected: item-name, item-name

Plane consistency: {verificada | não verificada — motivo}
- [pair | state | title | description | order]: item-name — expected X, found Y

No issues: [category] ✓
```

If no issues are found, say so clearly ("sem problemas"). This also applies to an empty backlog or one with only completed items.

## Step 4b: Export the report

Write the same report to `docs/diagnosticos/{YYYY-MM-DD}.md` (create the folder if needed). If that file already exists, use `{YYYY-MM-DD}-2.md`, `-3.md`... Never overwrite a previous report. Start the file with the date and the Plane check status. This is the **only write** allowed without asking the user.

## Step 5: Offer to act on each flagged item

For each flagged item, ask the user what to do:

> **{item-name}** — {reason flagged}
> Options: (1) Refine it now `/pbl-refine` · (2) Split it `/pbl-split` · (3) Delete it · (4) Reconcile Plane from the files (only for Plane divergences) · (5) Skip

If the user chooses refine or split, run the appropriate skill immediately.
If the user chooses delete, confirm once, then delete the item folder and write a history entry: `{YYYY-MM-DD}_{slug}_deleted`.
If the user chooses reconcile, update the workitem in Plane from the files (files win) and confirm the result, e.g. "Plane: PBL-3 atualizado → Todo". Never reconcile without this explicit choice.
If the user chooses skip, move on.

Process items one at a time.

## Step 6: Closing note

After all items are processed, tell the user where the report was saved (`docs/diagnosticos/{date}.md`) and that it can be committed. If actions were taken after the export, say that the report reflects the state before them.
