# Learning Skills

A collection of learning, tutoring, and technical-reading skills for AI agents
and chatbots, grounded in Physics Education Research (PER), cognitive learning
science, and empirical AI-tutoring research.

Maintained by **Carlos Silva**, forked from
[Jane Street's `agent_skills`](https://github.com/janestreet/agent_skills).
Each skill is a self-contained directory with a `SKILL.md` file designed for
both tool-equipped coding agents and plain web chatbots.

## AI usage disclosure

This repository openly and actively uses AI agents and LLMs across its workflow:
literature discovery and synthesis, drafting and refining `SKILL.md` prompts,
and writing documentation. All direction, curation, editorial decisions, and
final review are done by Carlos Silva, and skills are intended to be evaluated
against real learning interactions and cited research rather than accepted on
faith.

## Skills

Designed primarily for **graduate and post-graduate learners in physics,
mathematics, and machine learning** (with Jane Street's upstream
`socratic-tutor` preserved intact as the general baseline):

| Skill | Best for | Example triggers |
|---|---|---|
| **[paper-digest](paper-digest/SKILL.md)** | Fast, stop-gated triage and text-anchored comprehension of a paper (Keshav Pass 1 -> Pass 2, single-agent). | `"digest this paper"`, `"triage this paper"`, `"is this paper worth reading?"` |
| **[paper-scrutinize](paper-scrutinize/SKILL.md)** | Deep Pass-3 review: assumption ledgers, proof disassembly, research transfer, multi-lens critique, and cross-family adversarial QA. | `"scrutinize this paper"`, `"deep review"`, `"referee this paper"` |
| **[guided-acquisition](guided-acquisition/SKILL.md)** | Fast, hands-on onboarding to an unfamiliar topic: spiky-background calibration, KLI-aware direct definitions + boundary tests, canonical anchor models, ACER mechanical offloading, dynamic fading, and teach-back. | `"learn X from scratch"`, `"onboard me to X"`, `"fast intro to X"` |
| **[retrieval-review](retrieval-review/SKILL.md)** | High-velocity reactivation of a topic you studied before and forgot: rapid First-Step/Verification diagnostics, minimal cues, ACER mechanical offloading, proof/flaw-spotting probes, anti-RIF sibling rotation, and spaced-review state export. | `"review X"`, `"refresh X"`, `"I used to know X"`, `"spaced review X"` |
| **[socratic-tutor](socratic-tutor/SKILL.md)** *(upstream Jane Street)* | General-purpose strict Socratic tutoring with a 0–5 skill map, one question at a time, spaced review, and a final assessment. | `"tutor me"`, `"quiz me"`, `"drill me"`, `"socratic tutor"` |

## Shared design principles

See [docs/DESIGN.md](docs/DESIGN.md) for the full research synthesis,
adversarial QA test cases, and bibliography. Core invariants shared across the
four new skills:

- **Zero uninvited formalism escalation:** Profession labels ("mathematician",
  "physicist", "ML researcher") set peer tone, never uniform prerequisite
  assumptions; expertise is treated as spiky.
- **Germane struggle only (KLI + ACER):** Arbitrary definitions and conventions
  are motivated and stated crisply rather than Socratically quizzed; once you
  set up a problem (`Activation` & `Construction`), the agent offloads routine
  mechanical `Execution` (e.g., 3×3 characteristic polynomials) so effort stays
  on conceptual setup and `Reflection`.
- **Cognitive forcing against metacognitive laziness:** Commit-before-reveal
  checks, meta-procedural surrender deflection, and anonymized **cross-family
  adversarial QA** (`paper-scrutinize`) for frontier claims.
- **Obsidian Markdown notes & portable state:** Unified `save state` /
  `resume from:` Obsidian Flavored Markdown notes (minimal Properties
  frontmatter, callouts, collapsed register state, zero phantom `[[Wikilinks]]`,
  and two-pass vault link hygiene when vault access is available) preserving
  your `register_profile`, review queue, and `regression_watch` across sessions.

## How to use

With a coding agent that supports the `SKILL.md` format, copy the desired skill
directory (or all of them) into your agent's skills folder, then invoke it via
natural trigger phrases (for example, `"digest this paper"` or `"learn X from
scratch"`).

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat
(or into a custom/system prompt), followed by the paper or topic you want to
work on.

## Research grounding & evaluation

New skills in this repository are grounded in peer-reviewed Physics Education
Research (PER), cognitive psychology, advanced mathematics education, and
empirical AI-tutoring literature—summarized with citations in
[docs/DESIGN.md](docs/DESIGN.md). To test whether a skill actually improves
learning and run controlled N=1 A/B iterations, see the mastery-based
evaluation protocol in [evals/EVALUATION.md](evals/EVALUATION.md) (with
runnable cold-probe and blind cross-family EMRN grader prompts in
[evals/PROMPTS.md](evals/PROMPTS.md)). Reference PDFs used during development
live in a local, git-ignored `literature/` directory so copyrighted papers are
not redistributed in the repository.

## Contributing

Issues, literature suggestions, empirical transcripts from testing these skills
on real sessions, and pull requests for new skills or improvements are welcome.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines, including AI usage
disclosure expectations for contributors.

## Provenance and license

This repository started as a fork of
[Jane Street's `agent_skills`](https://github.com/janestreet/agent_skills),
which provided the initial structure and the `socratic-tutor` skill. Released
under the [MIT License](LICENSE.md).
