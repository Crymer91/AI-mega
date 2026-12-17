---
name: UMEM Memory
description: Use when saving, updating, or curating long-term memory in UMEM style — distilling reusable experiences from completed tasks, choosing ADD or UPDATE actions, deduplicating entries, and keeping a memory bank free of instance-specific noise.
---

# UMEM Memory

Maintain a long-term memory bank the way UMEM's Mem-Optimizer does: turn task
trajectories into a few reusable, generalizable entries and apply them with
explicit `ADD` / `UPDATE` actions.

This skill encodes the procedure, not the trained policy. Do the generalization
check below deliberately instead of trusting a single successful episode.

## Memory entry

An entry is a self-contained key-value record: a condition plus the action or
insight that applies under it. Store entries in the target memory file as a
numbered list; the number is the entry ID used by `UPDATE`.

Useful shape:

- **When** <situation or trigger>, **do** <action>, **because** <reason>.

## Rote memorization test

Before storing anything, ask: would this entry help on a *semantically related
but different* task? Reject candidates that:

- only restate the current task's answer, URL, filename, or exact wording;
- hardcode an instance-specific shortcut that happened to work once;
- duplicate an existing entry without adding a new condition or correction.

Rewrite candidates that fail into the general rule behind them, or drop them.
If nothing passes, leave the bank unchanged.

## Workflow

1. **Extract.** Review the task trajectory and its outcome. List candidate
   lessons that explain why it succeeded or failed.
2. **Generalize.** Run the rote memorization test on each candidate. Prefer
   cause-and-effect rules over descriptions of what happened.
3. **Read the bank.** Find entries that overlap with the candidate.
4. **Decide.** Pick one action per candidate:
   - `ADD` — no existing entry covers this lesson;
   - `UPDATE <id>` — an existing entry is wrong, incomplete, or should be
     merged with this candidate;
   - No action — the candidate is noise, trivial, or already covered.
5. **Apply.** Edit the memory file, then report only the actions taken.

Keep entries short (1-3 sentences), self-contained, and free of secrets and
personal data. Never delete or weaken an entry that still holds; refine it with
`UPDATE` instead.

## Action format

When emitting actions for a log or an external memory tool, use the UMEM XML
schema exactly:

```xml
<experience>
  <value>When ... do ... because ...</value>
  <operation>ADD</operation>
</experience>
```

```xml
<experience>
  <value>When ... do ... because ...</value>
  <operation>UPDATE 3</operation>
</experience>
```

One `<experience>` block per action; `UPDATE` takes the 1-based entry number.

## Marginal utility check

Keep a change only if it would plausibly:

- turn a wrong outcome into a right one on related tasks, or
- shorten the path to a right outcome without breaking correct behavior.

If an entry cannot pass that check, leave the bank unchanged.

## Source

- UMEM: Unified Memory Extraction and Management — <https://github.com/ATH-MaaS/Marco-DeepResearch/tree/main/Marco-DeepResearch-Family/UMEM>
- Paper — <https://arxiv.org/abs/2602.10652>
