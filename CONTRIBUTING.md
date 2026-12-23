# Contributing

This repository is maintained by **Carlos Silva** as an open fork of
[Jane Street's `agent_skills`](https://github.com/janestreet/agent_skills),
focused on building agent learning skills grounded in Physics Education
Research (PER) and empirical learning science.

Unlike the upstream repository, pull requests, new skills, revisions to
existing skills, literature pointers, and issue reports are welcome here.

## AI usage disclosure

This project openly uses AI agents and LLMs to help survey literature, draft
documentation, and iterate on skill prompts under the maintainer's direction
and review.

Contributors are likewise welcome to use AI tools, provided you:

- **Disclose AI usage plainly** in your pull request or issue description (what
  tools were used and for which parts of the contribution).
- **Verify every citation and claim yourself.** Do not submit unverified
  references, DOIs, or summaries of papers you have not checked.
- **Test the skill in real interactive sessions** and report what worked, what
  failed, and which model(s) you tested it with.

## Ways to contribute

- **Report issues:** If a skill fails to follow its pedagogical guardrails
  (for example, gives away answers prematurely, hallucinates progress, or
  breaks down on edge cases), open an issue with a short transcript or
  reproduction steps.
- **Propose or add a new skill:** Each skill lives in its own top-level
  directory containing a `SKILL.md` with `name` and `description` YAML
  frontmatter.
- **Share literature and evaluations:** Pointers to PER papers, active-learning
  protocols, or empirical evaluations of AI tutoring methods are always
  welcome in issues or pull requests.

## Guidelines for new skills

1. **Ground the pedagogy in evidence.** Explain which PER or learning-science
   method the skill adapts (e.g., Elicit–Confront–Resolve, Peer Instruction,
   ISLE, Modeling Instruction, faded worked examples, teachable agents) and
   cite the primary papers or frameworks in your PR description or skill notes.
2. **Enforce active learning guardrails.** Default LLMs tend to give direct
   answers and encourage cognitive offloading. Skills should clearly specify
   when to withhold answers, how to scaffold when a learner is stuck, and how
   to verify genuine understanding.
3. **Keep instructions concise and concrete.** Follow the clear, operational
   style of [socratic-tutor/SKILL.md](socratic-tutor/SKILL.md): explicit phases,
   observable evaluation criteria, and user-facing commands.
4. **Do not commit copyrighted papers.** Place local reference PDFs in the
   git-ignored `literature/` directory rather than committing them to git.

## License

By contributing to this repository, you agree that your contributions will be
licensed under the [MIT License](LICENSE.md).
