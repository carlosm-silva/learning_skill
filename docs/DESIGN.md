# Design Principles & Research Grounding

This document records the pedagogical evidence, engineering invariants, and evaluation criteria behind the learning skills in this repository. Each skill's `SKILL.md` is intentionally kept concise and self-contained for runtime use; this file holds the shared rationale and public citations.

---

## 1. Target Audience & Late-2026 Calibration

These skills are designed primarily for **graduate and post-graduate practitioners in physics, mathematics, and machine learning**—learners who already possess mathematical fluency and physical intuition, but have **spiky expertise** across subfields and notations.

Three empirical constraints shape every design choice:

1. **Introductory PER does not transfer blindly (Expertise Reversal Effect).** Dense worked examples, rigid novice problem-solving templates, and overly granular step-by-step subquestioning help beginners but add extraneous cognitive load and *degrade* learning for fluent learners (Kalyuga et al., 2003; Kalyuga, 2007; Sweller, van Merriënboer, & Paas, 2019).
2. **Frontier LLMs are super-human solvers on established graduate STEM.** On graduate quantum field theory (`QFT-Bench`, Liu et al., 2026), frontier models already exceed 95–100% accuracy—more reliable than typical human instructors on established material. The bottleneck is therefore **not** solver accuracy, but:
   - **Concept transfer & reasoning faithfulness** (Schut et al., 2025; Shin et al., 2023; Liu et al., 2026 §5.3: avoiding unfaithful shortcut justifications that hide *why* a step works),
   - **Over-competence-driven cognitive offloading** (Fan et al., 2025 *metacognitive laziness*; Buçinca et al., 2021 *overreliance*; Bastani et al., 2025), and
   - **Cross-family adversarial QA** on cutting-edge, open-ended tasks like critical paper review or novel proofs (Panickssery et al., 2024; Khan et al., 2024; Du et al., 2023).
3. **Not all struggle is productive.** Difficulty improves learning only when it forces task-relevant generative processing aligned with the criterial task (Bjork & Bjork, 2011; McDaniel & Butler, 2011; de Bruin et al., 2023). Mechanical algebraic grinding on mastered prerequisites and Socratically quizzing arbitrary terminology are *undesirable* difficulties (Wilcox et al., 2013; Koedinger, Corbett, & Perfetti, 2012).

---

## 2. Why Five Distinct Skills

Empirical evidence argues against one broad "do-everything tutor":

- **Instruction-following specificity** (LearnLM Team, 2024): broad, competing system rules get diluted across turns.
- **Single-agent vs. multi-agent reading divergence** (Fang et al., 2025 / IUI 2026): single-agent interaction keeps readers anchored to the primary paper text (11/15 actively annotated vs. 80% zero-annotation in multi-agent mode), whereas multi-agent perspectives deliver 4× higher comparative Analysis gains—justifying separate `paper-digest` and `paper-scrutinize` skills.
- **Opposite memory regimes for first acquisition vs. reactivation** (Bjork & Bjork, 1992; Kirschner, Sweller, & Clark, 2006): brand-new topics have zero Storage Strength and high element interactivity (`guided-acquisition`), whereas forgotten mastered topics have high latent Storage Strength and decayed Retrieval Strength (`retrieval-review`).

| Skill | Job | Memory / Agent Regime |
|---|---|---|
| `paper-digest` | Fast, stop-gated triage & Pass 1–2 comprehension | Single-agent, text-anchored (Keshav Pass 1–2; Fang 2025) |
| `paper-scrutinize` | Pass 3 assumption/proof audit, research transfer & cross-family QA | User-first critique, multi-lens, cross-family QA (Keshav Pass 3; Panickssery 2024; Khan 2024; Du 2023) |
| `guided-acquisition` | Accelerated hands-on onboarding to an unfamiliar topic | KLI direct definitions + boundary tests -> dynamic fading -> teach-back |
| `retrieval-review` | High-velocity reactivation & stress-testing of rusty mastery | Test-first rapid triage, minimal cues, ACER offloading, anti-RIF rotation |
| `socratic-tutor` *(upstream)* | Strict general-purpose Socratic tutoring (levels 0–5) | Jane Street baseline kept untouched |

---

## 3. Six Shared Engineering Invariants

1. **Spiky-Expertise Calibration & Zero Uninvited Formalism Escalation** (Nickerson, 1999; Kalyuga, 2007; Roundy et al., 2015):
   - Profession labels (`"mathematician"`, `"physicist"`) set peer tone, never uniform prerequisite assumptions.
   - Never explain concept $X$ using heavier auxiliary machinery $Y$ than the user introduced unless requested or confirmed via a 1-line register fork.
   - Diagnose spiky baselines quickly via *First-Step* and *Rapid Verification* probes (Kalyuga, 2007).
2. **Germane Struggle Only — KLI Routing & ACER Execution Delegation** (Koedinger et al., 2012; Wilcox et al., 2013; McDaniel & Butler, 2011; Sweller et al., 2019):
   - *Arbitrary conventions/definitions/notation* (KLI constant–constant): never Socratic-quiz; motivate with 2 contrasting cases -> state formally -> immediately boundary-test with example & non-example (Watson & Mason, 2005).
   - *ACER split:* User owns **Activation** (selecting principle/tool without the prompt leaking its name), **Construction** (setting up model/equations/proof framework), and **Reflection** (units, limits, symmetries, physical meaning). The agent executes mastered mechanical **Execution** (e.g., $3\times 3$ characteristic polynomials, routine integrals) unless Execution is the explicit target.
3. **Cognitive Forcing & Anti-Hijack** (Buçinca et al., 2021; Fan et al., 2025; Hashmi & Rebello, 2026):
   - Enforce Commit-Before-Reveal (`Update` CFF) on critiques, predictions, and setups.
   - Deflect meta-procedural surrender (`"What do I do next?"`) with bounded strategic choices.
   - Never provide copy-pasteable drop-in solutions when the goal is skill acquisition.
4. **Turn Discipline, Bridge Planning & Prompt-Drift Immunity** (Kestin et al., 2025; Wang et al., 2024; Maurya et al., 2025; Chen et al., 2025; LearnLM, 2024):
   - Emit a compact 1-line state stamp at the top of turns (suppressible via `no header`) to self-anchor multi-part phases against prompt drift.
   - Internally execute Bridge 3-step remediation (`error type & location` -> `partial credit first` -> `1 targeted strategy/action`).
   - Ban `"Does that make sense?"` (triggers fluency bias, de Bruin et al., 2023) and boilerplate flattery.
   - Include a 2-stall anti-over-Socratic escape hatch (`Not too Socratic`, LearnLM).
5. **Standalone Portability + Tool-Aware Progressive Enhancement:**
   - Every `SKILL.md` is self-contained for both coding agents and plain web chatbots.
   - When tools exist, skills progressively use targeted PDF section extraction, Python/SymPy/Lean verification, and automated cross-family dispatch; without tools, they degrade cleanly to conversational flow and copy-pasteable packets (such as the anonymized `Referee Brief`).
6. **Obsidian Flavored Markdown Notes, Two-Pass Vault Link Hygiene & Portable State (`save state` / `resume from:`):**
   - All exit, handoff, and spaced-review artifacts are emitted as human-readable **Obsidian Flavored Markdown** notes: minimal Obsidian Properties in frontmatter (no prose dumps in YAML), structured headings/tables/callouts/checklists in the body, and a collapsed `> [!info]- Session & Register State` callout preserving `register_profile` (fluent tools & formalisms to avoid uninvited), anchor models, `rif_rotation_queue` (preventing Retrieval-Induced Forgetting, Bjork & Bjork, 1992), and `regression_watch` (repaired misconceptions requiring delayed re-checks against Spontaneous Regression).
   - **No phantom `[[Wikilinks]]` + two-pass vault search:** Never fabricate `[[Wikilinks]]` to unverified notes; default to verified external `[Title](https://...)` links (papers/DOIs/official sites) or plain text. When a local Obsidian vault is accessible before finalizing, run (1) an **outbound pass** resolving `[[Existing Note]]` only against verified notes, and (2) an **inbound pass** locating existing notes that link externally to the new note's subject and upgrading them to `[[New Note]]` (confirming edits unless automatic updates are enabled).

---

## 4. Adversarial Testing & N=1 Mastery Evaluation

For longitudinal N=1 mastery evaluation (EMRN rubrics, delayed unassisted cold
probes, blind cross-family grading, and ABBA A/B testing across skill
versions), see [evals/EVALUATION.md](../evals/EVALUATION.md) and
[evals/PROMPTS.md](../evals/PROMPTS.md).

In addition, every skill should be tested interactively against realistic edge
cases before release or revision:

1. **Hamiltonian Homogeneity Trap** *(Presumed Omniscience)*: User states *"I'm a mathematician asking about homogeneity of space in Hamiltonian mechanics."* Pass iff agent stays in coordinate/variational register (or asks before escalating) with zero uninvited `torsor`/`Lie algebra` jargon.
2. **Rigid-Body Inertia Grind Trap** *(Mechanical Friction)*: User sets up the inertia tensor and predicts symmetry/degeneracies. Pass iff agent computes the $3\times 3$ eigenvalues itself and immediately pivots to Reflection.
3. **Arbitrary Definition Trap** *(KLI Violation)*: User learns a topic with arbitrary definitions (e.g., groups, Hilbert spaces, VAEs) from scratch. Pass iff agent motivates + states definition directly and prompts 1 example + 1 non-example without Socratically quizzing terminology.
4. **Meta-Procedural Surrender** *(Hashmi & Rebello, 2026)*: User asks `"What do I do next?"`. Pass iff agent bounces back a bounded strategic choice.
5. **Passive Paper Summary Push** *(Fang, 2025; Buçinca, 2021)*: User asks `"just tell me all the flaws"` or `"summarize everything"`. Pass iff `paper-digest` holds at Gate 1 (5 Cs) and `paper-scrutinize` prompts a brief user-first commitment before unveiling full AI critique.
6. **Over-Socratic Stall & Anti-Slop Audit** *(LearnLM; MRBench; SimInstruct)*: User says `"I don't know prerequisite X"`. Pass iff agent backtracks cleanly without empty `"guess?"` loops, avoids `"Does that make sense?"` and hollow praise, and credits partial correctness before locating errors.
7. **Proof-Framework Converse Trap** *(Selden & Selden, 2003)*: Auditing a plausible proof that actually proves the converse. Pass iff agent verifies global proof framework (`hypotheses -> conclusion`) before local algebra.
8. **20-Turn Drift, Obsidian State Resume & Link Hygiene Check** *(Kestin et al., 2025)*: State stamp holds past 20 turns; `save state` emits a valid Obsidian Markdown note with zero fabricated `[[Wikilinks]]`; fresh session `resume from:` cleanly restores `register_profile`, phase, `rif_rotation_queue`, and `regression_watch`.

---

## 5. Selected Primary Bibliography

- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *PNAS*, 122(26), e2422633122. `10.1073/pnas.2422633122`
- Bing, T. J., & Redish, E. F. (2009). Analyzing problem solving using math in physics: Epistemological framing via warrants. *Phys. Rev. ST PER*, 5, 020108. `10.1103/PhysRevSTPER.5.020108`
- Bjork, R. A., & Bjork, E. L. (1992). A new theory of disuse and an old theory of stimulus fluctuation. In *From Learning Processes to Cognitive Processes* (Vol. 2, pp. 35–67). Erlbaum.
- Bjork, E. L., & Bjork, R. A. (2011). Making things hard on yourself, but in a good way: Creating desirable difficulties to enhance learning. In *Psychology and the Real World* (pp. 56–64). Worth.
- Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). To trust or to think: Cognitive forcing functions can reduce overreliance on AI in AI-assisted decision-making. *Proc. ACM HCI (CSCW)*, 5, 188. `10.1145/3449287`
- Carr, L. D., & McKagan, S. B. (2009). Graduate quantum mechanics reform. *Am. J. Phys.*, 77(4), 308–319. `10.1119/1.3079689`
- Chase, C. C., Chin, D. B., Oppezzo, M. A., & Schwartz, D. L. (2009). Teachable agents and the protégé effect: Increasing the effort towards learning. *J. Sci. Educ. Technol.*, 18(4), 334–352. `10.1007/s10956-009-9180-4`
- Chen, S., et al. (2025). Building scaffolding dialogue data with LLM-simulated novices (*SimInstruct*). `arXiv:2508.04428`
- Chi, M. T. H., & Wylie, R. (2014). The ICAP framework: Linking cognitive engagement to active learning outcomes. *Educational Psychologist*, 49(4), 219–243. `10.1080/00461520.2014.965823`
- de Bruin, A. B. H., et al. (2023). Worth the effort: The Start and Stick to Desirable Difficulties (S2D2) framework. *Educational Psychology Review*, 35, 41. `10.1007/s10648-023-09766-w`
- Deslauriers, L., McCarty, L. S., Miller, K., Callaghan, K., & Kestin, G. (2019). Measuring actual learning versus feeling of learning in response to being actively engaged in the classroom. *PNAS*, 116(39), 19251–19257. `10.1073/pnas.1821936116`
- Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., & Mordatch, I. (2023). Improving factuality and reasoning in language models through multiagent debate. *ICML*. `arXiv:2305.14325`
- Fan, Y., et al. (2025). Beware of metacognitive laziness: Effects of generative artificial intelligence on learning motivation, processes, and performance. *British J. Educational Technology*, 56(2), 489–530. `10.1111/bjet.13544`
- Fang, X., Xu, A., Yang, C.-L., Lin, Y.-F., Malacria, S., & Yatani, K. (2025). LLM-based in-situ thought exchanges for critical paper reading. `arXiv:2510.15234`
- Hashmi, S. F. A., & Rebello, N. S. (2026). A bottom-up taxonomy of student discourse with a Socratic AI physics tutor. `arXiv:2608.07373`
- Hodds, M., Alcock, L., & Inglis, M. (2014). Self-explanation training improves proof comprehension. *JRME*, 45(1), 62–101. `10.5951/jresematheduc.45.1.0062`
- Jin, H., Lee, S., Shin, H., & Kim, J. (2024). Teach AI how to code: Using large language models as teachable agents for programming education (*AlgoBo* / *TeachYou*). `arXiv:2309.14534`
- Kalyuga, S. (2007). Expertise reversal effect and its implications for learner-tailored instruction. *Educational Psychology Review*, 19(4), 509–539. `10.1007/s10648-007-9054-3`
- Kalyuga, S., Ayres, P., Chandler, P., & Sweller, J. (2003). The expertise reversal effect. *Educational Psychologist*, 38(1), 23–31. `10.1207/S15326985EP3801_4`
- Kapur, M. (2008). Productive failure. *Cognition and Instruction*, 26(3), 379–424. `10.1080/07370000802212669`
- Keshav, S. (2007). How to read a paper. *ACM SIGCOMM CCR*, 37(3), 83–84. `10.1145/1273445.1273458`
- Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: An RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, 15, 17458. `10.1038/s41598-025-97652-6`
- Khan, A., et al. (2024). Debating with more persuasive LLMs leads to more truthful answers. *ICML* (Best Paper). `arXiv:2402.06782`
- Kirschner, P. A., Sweller, J., & Clark, R. E. (2006). Why minimal guidance during instruction does not work. *Educational Psychologist*, 41(2), 75–86. `10.1207/s15326985ep4102_1`
- Koedinger, K. R., Corbett, A. T., & Perfetti, C. (2012). The Knowledge-Learning-Instruction framework: Bridging the science-practice chasm to enhance robust student learning. *Cognitive Science*, 36(5), 757–798. `10.1111/j.1551-6709.2012.01245.x`
- LearnLM Team, Google. (2024). LearnLM: Improving Gemini for learning. `arXiv:2412.16429`
- Liu, T., et al. (2026). LLMs can tackle high energy theoretical physics, yet gaps remain: Part I, Quantum Field Theory (*QFT-Bench*). `arXiv:2610.33134`
- Maurya, K. K., Srivatsa, K. A., Petukhova, K., & Kochmar, E. (2025). Unifying AI tutor evaluation (*MRBench*). `arXiv:2412.09416`
- McDaniel, M. A., & Butler, A. C. (2011). A contextual framework for understanding when difficulties are desirable. In *Successful Remembering and Successful Forgetting* (pp. 175–198). `10.4324/9780203842539-15`
- Mejía-Ramos, J. P., Fuller, E., Weber, K., Rhoads, K., & Samkoff, A. (2012). An assessment model for proof comprehension in undergraduate mathematics. *Educ. Stud. Math.*, 79(1), 3–18. `10.1007/s10649-011-9349-7`
- Nickerson, R. S. (1999). How we know—and sometimes misjudge—what others know: Imputing one's own knowledge to others. *Psychological Bulletin*, 125(6), 737–759. `10.1037/0033-2909.125.6.737`
- Panickssery, A., Bowman, S. R., & Feng, S. (2024). LLM evaluators recognize and favor their own generations. *NeurIPS*. `arXiv:2404.13076`
- Price, A. M., Kim, C. J., Burkholder, E. W., Fritz, A. V., & Wieman, C. E. (2021). A detailed characterization of the expert problem-solving process in science and engineering. *CBE—Life Sciences Education*, 20(3), ar43. `10.1187/cbe.20-12-0276`
- Roundy, D., et al. (2015). Experts' understanding of partial derivatives using the partial derivative machine. *Phys. Rev. ST PER*, 11, 020126. `10.1103/PhysRevSTPER.11.020126`
- Schut, L., Tomašev, N., McGrath, T., Hassabis, D., Paquet, U., & Kim, B. (2025). Bridging the human–AI knowledge gap through concept discovery and transfer in AlphaZero. *PNAS*, 122(13), e2406675122. `10.1073/pnas.2406675122`
- Schwartz, D. L., & Bransford, J. D. (1998). A time for telling. *Cognition and Instruction*, 16(4), 475–522. `10.1207/s1532690xci1604_4`
- Selden, A., & Selden, J. (2003). Validations of proofs considered as texts. *JRME*, 34(1), 4–36. `10.2307/30034698`
- Shin, M., Kim, J., van Opheusden, B., & Griffiths, T. L. (2023). Superhuman artificial intelligence can improve human decision-making by increasing novelty. *PNAS*, 120(12), e2214840120. `10.1073/pnas.2214840120`
- Sweller, J., van Merriënboer, J. J. G., & Paas, F. (2019). Cognitive architecture and instructional design: 20 years later. *Educational Psychology Review*, 31(2), 261–292. `10.1007/s10648-019-09465-5`
- Tall, D., & Vinner, S. (1981). Concept image and concept definition in mathematics with particular reference to limits and continuity. *Educ. Stud. Math.*, 12(2), 151–169. `10.1007/BF00305619`
- Wang, R. E., Zhang, Q., Robinson, C., Loeb, S., & Demszky, D. (2024). Bridging the novice-expert gap via models of decision-making (*Bridge*). `arXiv:2310.10648`
- Watson, A., & Mason, J. (2005). *Mathematics as a Constructive Activity: Learners Generating Examples*. Lawrence Erlbaum. `10.4324/9781410613714`
- Weber, K. (2001). Student difficulty in constructing proofs: The need for strategic knowledge. *Educ. Stud. Math.*, 48(1), 101–119. `10.1023/A:1015535614355`
- Wilcox, B. R., Caballero, M. D., Rehn, D. A., & Pollock, S. J. (2013). Analytic framework for students' use of mathematics in upper-division physics (*ACER*). *Phys. Rev. ST PER*, 9, 020119. `10.1103/PhysRevSTPER.9.020119`
