# Learning Skills

A collection of learning and tutoring skills for AI agents and chatbots,
grounded in Physics Education Research (PER), active learning, and empirical
tutoring research.

Maintained by **Carlos Silva**, forked from
[Jane Street's `agent_skills`](https://github.com/janestreet/agent_skills).
Each skill is a directory containing a `SKILL.md` file with instructions for
the agent.

## AI usage disclosure

This repository openly and actively uses AI agents and LLMs across its workflow:
literature discovery and synthesis, drafting and refining `SKILL.md` prompts,
and writing documentation. All direction, curation, editorial decisions, and
final review are done by Carlos Silva, and skills are intended to be evaluated
against real learning interactions and cited research rather than accepted on
faith.

## Skills

- **[socratic-tutor](socratic-tutor/SKILL.md)** *(from upstream Jane Street)* —
  turns an LLM into a strict personal tutor that teaches a topic using the
  Socratic method: a diagnostic, a skill map with levels 0–5, one question at a
  time, spaced review, and a final assessment.

Additional skills expanding beyond Socratic tutoring into other PER and
learning-science paradigms (such as Elicit–Confront–Resolve tutorials, Peer
Instruction / ConcepTests, ISLE-style inquiry, Modeling Instruction, faded
worked examples with self-explanation, and teachable-agent / learning-by-teaching
workflows) are currently in development.

## How to use

With a coding agent that supports the `SKILL.md` format, copy the desired skill
directory into your agent's skills folder, then ask the agent to use it (for
example, `"teach me X"`).

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat
(or into a custom/system prompt), followed by the topic you want to learn.

## Research grounding

New skills in this repository are designed around peer-reviewed Physics
Education Research (PER), cognitive tutoring studies, and empirical evaluations
of LLM-based tutors. Reference PDFs used during development live in a local,
git-ignored `literature/` directory so copyrighted papers are not redistributed
in the repository.

## Contributing

Issues, literature suggestions, empirical feedback from tutoring sessions, and
pull requests for new skills or improvements are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for guidelines, including AI usage
disclosure expectations for contributors.

## Provenance and license

This repository started as a fork of
[Jane Street's `agent_skills`](https://github.com/janestreet/agent_skills),
which provided the initial structure and the `socratic-tutor` skill. Released
under the [MIT License](LICENSE.md).
