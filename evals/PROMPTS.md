# Evaluation Prompts (Cold-Probe Generator & Blind EMRN Grader)

Run these prompts in a **fresh session** at the target delay ($+48\text{–}72\text{h}$
or $+7\text{d}$), ideally on a **different model family** from the one that ran
your tutoring session (to eliminate self-preference bias).

---

## Prompt 1 — Delayed Cold-Probe Generator

Paste into a fresh chat with the target paper or topic scope (and optionally
your saved Obsidian Markdown note):

```text
Generate a 3-item closed-notes delayed mastery check (5–10 minutes total) for
the target below. Do NOT include hints, answers, or mechanical algebraic
grinding (e.g., no 3x3 characteristic polynomials or long routine integrals).
Do NOT leak method names when testing tool selection.

Skill tested: <paper-digest | paper-scrutinize | guided-acquisition | retrieval-review>
Target paper / topic: <title, scope, or paste saved Obsidian note>
User register to match (do NOT escalate beyond this): <e.g., coordinates/variational mechanics, graduate probability>

Follow the exact 3-item structure for the specified skill:
- paper-digest:
  1. 5-Cs Delta: Reconstruct the core claim and exact delta vs. prior art from memory.
  2. Mechanism & Evidence: Sketch the core method and name one key figure/baseline caveat.
  3. Triage Calibration: State your original Go/Stop/Defer decision and whether it still holds.
- paper-scrutinize:
  1. Assumption Stress-Test: Name the most load-bearing explicit or implicit assumption and explain what breaks if relaxed.
  2. Proof / Method Crux: Pinpoint where the main proof/method becomes non-routine and why the naive approach fails.
  3. Research Transfer: State one concrete adaptation, counterexample, or improvement relevant to your work.
- guided-acquisition:
  1. Definition Boundary: Construct 1 non-trivial valid example and 1 boundary non-example violating a specific clause of a core definition.
  2. Unlabeled ACER Setup + Reflection: Present a novel scenario WITHOUT naming the technique; ask for tool choice + decoy rejection + equation setup (no algebra grind) + 1 limiting-case prediction.
  3. Crux / Hypothesis Necessity: Ask why one key theorem hypothesis or algorithmic step is necessary and what breaks without it.
- retrieval-review:
  1. Varied-Context Regression Check: Test one repaired boundary/regression_watch item in a fresh surface context.
  2. Strategic Choice or Flaw-Spot: Either ask for First-Step proof/setup framework on an unseen problem OR present a short plausible derivation with one subtle global/assumption flaw to locate.
  3. Anti-RIF Sibling Check: Probe one sibling subtopic from the rotation queue.

Output ONLY the 3 numbered prompts cleanly, with a brief reminder that each
answer must include its reasoning/rationale.
```

---

## Prompt 2 — Blind Cross-Family EMRN Grader

After writing your closed-notes answers, paste this into a **different model
family** than the session tutor (do NOT mention which skill, version, or
condition produced the session):

```text
Act as a strict, objective graduate-level examiner grading a closed-notes
delayed mastery check using the EMRN rubric. You are blind to how the learner
studied. Do not flatter or pad scores.

EMRN Rubric (per item):
- E (3 pts — Exemplary): Complete, rigorous, proactively handles edge cases/limits/caveats; teachable quality.
- M (2 pts — Meets Mastery): Sound independent reasoning and valid rationale; at most minor notation slips that do not affect logic.
- R (1 pt — Revision Needed): Partial grasp, fails a boundary/assumption, OR gives the right final answer backed by hand-waved, missing, or flawed rationale.
- N (0 pts — Not Demonstrated): Blank, fundamentally incorrect, or unsupported guess.

Binary Mastery Pass rule:
- PASS iff at least 2 of 3 items are M or E AND 0 items are N.
- Otherwise REVISE.

Reference context (paper excerpt / ground-truth scope, if applicable):
<paste or omit for standard graduate topics>

The 3 Cold-Probe Questions:
<paste questions>

Learner's Closed-Notes Answers:
<paste answers>

Output:
1. Per-item table: Item | Grade (E/M/R/N) | Points | Exact strengths | Exact logical gap or missing rationale (1–2 lines).
2. Summary line: `EMRN: <X/Y/Z> | Points: <0-9>/9 | Verdict: <MASTERY PASS | REVISE>`.
3. Top 1–2 concrete items to add to `regression_watch` (if any).
```
