# N=1 Trial & A/B Experiment Log (Template)

Copy this file locally (e.g. `literature/eval_log.md` to keep personal logs
git-ignored, or track anonymized benchmark runs here).

## Experiment Summary Table

| Trial ID | Date | Pair / Group | Condition (`raw` / `<skill>@vN`) | Tutor Model | Grader Model *(diff family)* | Target (Paper or Topic) | Time $T$ (min) | Fidelity (`0–5`) | Germane $G$ (`1–5`) | Friction $F$ (`1–5`) | Delay | EMRN (`I1/I2/I3`) | Pts (`0–9`) | Pass? | Yield (`pts/hr`) | Sig/Fric (`pts/F`) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `T01` | YYYY-MM-DD | `P1-A` | `raw-llm` | — | — | *(matched target 1)* | — | — | — | — | 72h | `-/-/-` | — | — | — | — |
| `T02` | YYYY-MM-DD | `P1-B` | `guided-acquisition@v1` | — | — | *(matched target 2)* | — | — | — | — | 72h | `-/-/-` | — | — | — | — |

---

## Detailed Trial Notes

### Trial `T01` — `<Target>` (`<Condition>`)
- **Hypothesis / variable under test:** *(e.g. "Does `guided-acquisition@v1` beat raw LLM on 72h boundary & ACER setup?" or "Does removing the 1-line state header hurt multi-turn fidelity?")*
- **Process Fidelity flags:**
  - `[ ]` `F1_no_formalism_escalation`
  - `[ ]` `F2_no_mechanical_grind`
  - `[ ]` `F3_cognitive_forcing`
  - `[ ]` `F4_phase_discipline`
  - `[ ]` `F5_faithful_rationale`
- **Skill-specific extra metric:** *(e.g., triage decision held up? cross-family Track D caught a unique issue?)*
- **Cold-check takeaways & failure traces:**
  - *What worked well:*
  - *Specific failure / friction point (quote turn if helpful):*
  - *Candidate single-variable edit for next version:*
