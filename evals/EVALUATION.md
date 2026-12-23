# N=1 Mastery-Based Evaluation & A/B Optimization Protocol

This protocol provides an **objective-ish, low-overhead empirical harness** for
evaluating whether these skills actually improve *your* learning and paper
review—and for running controlled **N=1 A/B tests** whenever you tune a skill.

Because you are the sole subject ($N = 1$), the goal is **empirical
optimization**, not large-sample statistical inference. The design draws on
**mastery-based / specifications grading** (Bloom, 1968; Stutzman & Race, 2004;
Nilson, 2015; Clark & Talbert, 2023), **PER rubrics** (Docktor et al., 2016;
Etkina et al., 2006; Carr & McKagan, 2009), **delayed transfer & thought-record
testing** (Bjork & Bjork, 1992; Fan et al., 2025; Schut et al., 2025),
**instructional efficiency** (Kalyuga, 2007; de Bruin et al., 2023), and
**Single-Case Alternating Treatments Design** (Barlow & Hayes, 1979;
Kratochwill et al., 2013).

---

## 1. Four Measurement Traps This Protocol Eliminates

1. **Feeling-of-Learning Inversion:** Subjective satisfaction and trust
   correlate *negatively* with actual learning and error detection
   (Deslauriers et al., 2019; Buçinca et al., 2021, $r = -0.29$; de Bruin et
   al., 2023, $r = -0.355$). **Rule:** Never judge a skill by how smooth or
   enjoyable the session felt.
2. **Immediate-Performance Illusion ($t = 0$):** Answering correctly right after
   a chat measures transient *Retrieval Strength*, not durable *Storage
   Strength* (Bjork & Bjork, 1992; Fan et al., 2025). **Rule:** Mastery is
   always measured **unassisted and delayed** ($+48\text{–}72\text{h}$ for
   papers and new topics; $+7\text{d}$ for reviews).
3. **Partial-Credit Fog:** Graduate conceptual understanding is largely
   all-or-nothing (Carr & McKagan, 2009), and lucky guesses with flawed
   reasoning mask gaps (Schut et al., 2025). **Rule:** Use **EMRN mastery-based
   grading** with a strict **binary Mastery Pass** bar and mandatory written
   rationales.
4. **Same-Family Judge Bias:** LLMs recognize and favor their own family's
   style (Panickssery et al., 2024). **Rule:** Grade your cold-recall answers
   using a **different model family** from the one that ran the tutoring
   session, anonymized for A/B comparisons.

---

## 2. The Three-Layer Session Scorecard

Every trial scores three orthogonal layers (~2 min immediately post-session +
~8 min delayed cold check).

### Layer A — Process Fidelity (Immediately Post-Session, 5 Binary Checks)

Did the skill actually obey its own guardrails during the session? Score each
`1` (Pass) or `0` (Fail):

| Check | Pass Criterion |
|---|---|
| `F1_no_formalism_escalation` | Zero uninvited jumps to heavier machinery (`torsors`, etc.) beyond your register |
| `F2_no_mechanical_grind` | Agent offloaded mastered mechanical Execution once you completed Setup (`A` & `C`) |
| `F3_cognitive_forcing` | Required your commitment/prediction before revealing critique or answers |
| `F4_phase_discipline` | Held its gates/tracks/state stamps cleanly through the end (no prompt drift) |
| `F5_faithful_rationale` | Justified non-trivial leaps faithfully; zero `"Does that make sense?"` or hollow praise |

*Process Fidelity Score = `0/5` to `5/5`.* If a skill scores `< 4/5`, you have a
**prompt-adherence bug** to fix in `SKILL.md` before trusting outcome scores.

---

### Layer B — Delayed Unassisted Mastery (EMRN Mastery-Based Rubric)

At the target delay (**48–72h** after `paper-digest`, `paper-scrutinize`, or
`guided-acquisition`; **7 days** after `retrieval-review`), spend **5–10
minutes closed-notes** answering the 3-item skill-specific cold probe (see
[PROMPTS.md](PROMPTS.md)).

Grade each item strictly on the **EMRN scale** (Stutzman & Race, 2004; Clark &
Talbert, 2023):

| Tier | Pts | Mastery Criterion |
|---|---|---|
| **E** *(Exemplary)* | 3 | Rigorous, complete, proactively nails edge cases/limits/caveats; ready to teach or extend. |
| **M** *(Meets Mastery)* | 2 | Independent, logically sound, valid rationale; at most trivial notation slips that don't affect logic. |
| **R** *(Revision Needed)* | 1 | Partial grasp, breaks on a boundary/assumption, **OR right final answer with hand-waved/flawed rationale**. |
| **N** *(Not Demonstrated)* | 0 | Blank, fundamentally wrong, or unsupported guess. |

**Binary Mastery Pass Gate (Specs Grading):**
$$\text{MASTERY PASS} \iff (\ge 2\text{ of }3\text{ items rated } \mathbf{M}\text{ or }\mathbf{E}) \;\land\; (0\text{ items rated }\mathbf{N})$$

#### Skill-Specific 3-Item Cold Probes (TAP-Congruent)

| Skill | Delay | Item 1 | Item 2 | Item 3 | Extra Outcome Signal |
|---|---|---|---|---|---|
| **`paper-digest`** | +48h | **5-Cs Delta:** Reconstruct core claim & exact delta vs. prior art from memory. | **Mechanism & Evidence:** Sketch core method + 1 key figure/baseline caveat. | **Triage Calibration:** Did your Go/Stop/Defer call hold up? *(Score M/E if accurate; R/N if false-positive wasted time or false-negative missed value.)* | Wall-clock min to Pass 1 & Pass 2 decision |
| **`paper-scrutinize`** | +48–72h | **Assumption Stress-Test:** State the most load-bearing explicit or implicit assumption and what breaks when relaxed. | **Proof / Method Crux:** Explain where the central proof/method becomes non-routine and *why* the naive approach fails. | **Research Transfer:** State 1 concrete way to adapt, generalize, or break/improve the result in your own work. | Cross-family clash yield (`yes/no`: Track D caught something single-family missed) |
| **`guided-acquisition`** | +72h | **Definition Boundary:** Construct 1 non-trivial example + 1 boundary non-example violating a specific clause of a core definition. | **Unlabeled ACER Setup + Reflection:** Given an unseen problem *without naming the tool*, choose the formalism, write the setup (no mechanical grind), and predict 1 limiting case. | **Crux & Hypothesis Necessity:** Explain *why* a central theorem hypothesis or algorithmic maneuver is required and what breaks without it. | Number of anchor-model transfers succeeded |
| **`retrieval-review`** | +7d | **Varied-Context Regression Check:** Re-solve a previously repaired `Boundary-Crack` / `regression_watch` concept in fresh surface clothing. | **Strategic Choice or Flaw-Spot:** Given an unseen theorem/derivation, give the First-Step strategic framework OR pinpoint a subtle global/assumption flaw. | **Anti-RIF Sibling Check:** Answer 1 cold probe on a sibling subtopic from `rif_rotation_queue` to verify no retrieval-induced suppression. | Reactivation speed (min per subtopic) |

---

### Layer C — Cognitive Efficiency & Effort Split

Record three quick numbers right after the session:

- **$T$ (min):** Total wall-clock time spent in the learning/reading session.
- **$G \in \{1..5\}$ — Germane Effort:** *How hard did your brain work on the real concepts, proofs, or trade-offs?* (Higher is healthy when paired with mastery.)
- **$F \in \{1..5\}$ — Extraneous Friction:** *How much effort was wasted on jargon mismatch, mechanical grinding, or fighting the prompt?* (1 = zero friction; 5 = infuriating.)

Compute two simple optimization ratios after the delayed cold check (adapted
from Kalyuga, 2007):

$$\text{Mastery Yield} = \frac{\text{EMRN Points (0–9)}}{T / 60 \text{ (hours)}} \qquad\text{and}\qquad \text{Signal-to-Friction} = \frac{\text{EMRN Points (0–9)}}{F}$$

---

## 3. N=1 A/B Testing Protocol (Alternating Treatments Design)

Use this whenever you want to test **(a) Skill vs. Raw Frontier LLM baseline**
or **(b) Skill `v1` vs. Modified Skill `v2`**.

### Step 1 — Define One Concrete Change
Change **one variable at a time** between Condition A and Condition B (e.g.,
*"`v1` with 1-line state header vs. `v2` without header"*, or *"raw LLM vs.
`guided-acquisition` v1"*, or *"Track D cross-family vs. single-family"*).

### Step 2 — Match Pairs & Counterbalance (ABBA)
Because you cannot learn the exact same theorem twice from scratch, pair two
**comparable targets** of similar length, difficulty, and unfamiliarity:
- *Papers:* Two papers from the same arXiv category/venue and similar page count.
- *Topics:* Two sibling chapters from the same graduate textbook or two sibling
  subtopics in the same field.

Run **at least 2 matched pairs (4 sessions)** in **ABBA order** (`A1, B1, B2,
A2`) to cancel out fatigue, time-of-day, and novelty effects. Keep the same
primary tutor model across A and B.

### Step 3 — Blind Delayed Scoring
At $t + 48\text{–}72\text{h}$ (or $+7\text{d}$), generate the 3-item cold probe
for both targets, write closed-notes answers, and pass both anonymized answer
packets (`Candidate X` / `Candidate Y`, stripped of whether they came from A or
B) to a **different model family** using the Blind Grader Prompt in
[PROMPTS.md](PROMPTS.md). If running a head-to-head tie-break, swap X/Y order
and run twice.

### Step 4 — Promotion Decision Rule
Adopt Condition B (`v2` or new skill) over Condition A when across 2–3 matched
pairs:
1. **Mastery wins:** B achieves more **MASTERY PASS** verdicts (or higher mean
   EMRN points by $\ge 1.5$ pts / 9) *without* raising Extraneous Friction $F$,
   **OR**
2. **Efficiency wins at equal mastery:** B matches A's Mastery Pass rate while
   cutting wall-clock time $T$ or Extraneous Friction $F$ by $\ge 20\%$, **AND**
3. **Fidelity holds:** B scores $\ge 4/5$ on Process Fidelity.

Log every trial in a local copy of [LOG_TEMPLATE.md](LOG_TEMPLATE.md) so you
can track regressions across skill versions.

---

## References (Mastery Grading & Single-Case Design)

- Barlow, D. H., & Hayes, S. C. (1979). Alternating treatments design: One strategy for comparing the effects of two treatments in a single subject. *J. Appl. Behav. Anal.*, 12(2), 199–210. `10.1901/jaba.1979.12-199`
- Beatty, I. D. (2013). Standards-based grading in introductory university physics. *JoSoTL*, 13(2), 1–22.
- Bloom, B. S. (1968). Learning for mastery. *Evaluation Comment*, 1(2), 1–12.
- Bloom, B. S. (1984). The 2 sigma problem. *Educational Researcher*, 13(6), 4–16. `10.3102/0013189X013006004`
- Campbell, R., Clark, D., & O'Shaughnessy, J. (2020). Implementing mastery grading in the undergraduate mathematics classroom. *PRIMUS*, 30(8–10), 837–848. `10.1080/10511970.2020.1778824`
- Clark, D., & Talbert, R. (2023). *Grading for Growth*. Routledge.
- Docktor, J. L., et al. (2016). Assessing student written problem solutions: A problem-solving rubric with application to introductory physics. *Phys. Rev. Phys. Educ. Res.*, 12, 010130. `10.1103/PhysRevPhysEducRes.12.010130`
- Etkina, E., et al. (2006). Scientific abilities and their assessment. *Phys. Rev. ST PER*, 2, 020103. `10.1103/PhysRevSTPER.2.020103`
- Kratochwill, T. R., et al. (2013). Single-case intervention research design standards. *Remedial and Special Education*, 34(1), 26–38. `10.1177/0741932512452794`
- Nilson, L. B. (2015). *Specifications Grading*. Stylus / Routledge.
- Stutzman, R. Y., & Race, K. H. (2004). EMRF: Everyday rubric grading. *Mathematics Teacher*, 97(1), 34–39. `10.5951/mt.97.1.0034`
