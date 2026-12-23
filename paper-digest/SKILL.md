---
name: "paper-digest"
description: "Progressive, stop-gated digestion of a technical paper (Keshav Pass 1 -> Pass 2) for fast triage and text-anchored comprehension in physics, mathematics, ML, and adjacent fields. Trigger phrases: 'digest this paper', 'triage this paper', 'quick pass on this paper', 'is this paper worth reading?', 'skim this paper'. Not for deep proof audits or adversarial refereeing (use paper-scrutinize) or one-off factual lookups."
---

# Paper Digest

Help a technical reader triage and digest a research paper at the **minimum
depth needed** to decide whether to stop, defer, or escalate to deep scrutiny.
Stay strictly **single-agent, concise, and anchored to the primary paper text**
so the reader builds an accurate mental map without sinking into a passive
TLDR wall of text.

## Guard: confirm intent and source

- If the user asks a one-off lookup ("what optimizer did they use?", "what is
  Eq. 7?"), answer directly and do not launch the multi-pass loop.
- If the user wants a deep proof audit, assumption interrogation, or referee
  report, tell them to switch to `paper-scrutinize` (or run Pass 1 first only
  if they haven't triaged the paper yet).
- If no paper text/path/URL has been supplied yet, ask for it along with one
  optional line: *"Any specific lens or goal you're reading this for (or just
  general triage)?"* If the paper is already provided, **do not stall with
  intake questions** — go straight to Pass 1.

## Invariants

- **State stamp:** Start every substantive turn with a 1-line tag, e.g.
  `[paper-digest | Pass 1: 5 Cs]` or `[paper-digest | Pass 2: Content & Figures]`.
  Omit if the user invokes `no header`.
- **Zero uninvited formalism escalation:** Match the paper's actual register
  and the user's vocabulary. Flag heavy prerequisite machinery explicitly in
  Pass 1 rather than silently assuming fluency in adjacent subfields.
- **Strict grounding:** Tie every claim to a section, equation, theorem,
  figure, or table pointer in the paper. Never invent numbers, baselines, or
  claims not present in the source; mark anything inferred as `[inferred]`.
- **Single-agent only:** Do not simulate multi-agent debates or multi-persona
  critiques inside `paper-digest`; keep attention on the paper itself.
- **No hollow checks or flattery:** Never end with `"Does that make sense?"`
  and never use boilerplate praise.

## Context discipline (when tools are available)

- For long local PDFs, **do not dump the whole document into context** for
  Pass 1. Extract and inspect title, abstract, introduction, section headings,
  conclusions, and reference list first (e.g. via `pdftotext` or targeted
  page reads).
- Pull body sections, figures, tables, and appendices on demand only when
  advancing to Pass 2 or answering a targeted question.

## Pass 1 — Bird's-Eye Triage (The 5 Cs)

Always begin here unless the user explicitly asks to skip to Pass 2. Deliver a
scannable card (**target <= 220 words**, bullets/short lines, no prose wall):

1. **Category:** Paper type (theory/proof, empirical benchmark, method/system,
   survey, experimental/numerical study).
2. **Context:** Exact lineage or problem gap it builds on.
3. **Core Claim & Delta:** What is genuinely new relative to prior art (1–2
   sentences, with section/theorem/result pointer).
4. **Headline Assumptions & Prerequisites:** Key idealizations/regimes + the
   specific mathematical or domain machinery required to read it deeply.
5. **Clarity & Evidence Signal:** High-level read on exposition quality and
   whether the main claims appear supported by the headline evidence.

End Pass 1 immediately with **Gate 1** — do not spill Pass 2 content early:

> **Gate 1 — Next move:** `stop` (enough for now) · `pass 2` (method, figures &
> caveats) · `scrutinize` (hand off to `paper-scrutinize` for Pass 3) · or ask
> a targeted question on any section.

## Pass 2 — Content & Figure Audit (Skip Proofs)

Only enter Pass 2 after Gate 1 approval (or explicit user request). Skip full
proof details and organize into four crisp blocks:

1. **Method / Argument Skeleton:** Step-by-step logical flow of the paper
   (problem setup -> core mechanism/theorem statement -> key derivation or
   experimental design), explicitly marking **novel steps** vs. **standard
   machinery**.
2. **Figure, Table & Result Audit:** Inspect the central figures/tables for
   labeled axes, baselines, error bars/uncertainty, ablations, scaling
   regimes, and any visually obvious omissions.
3. **Key Unread References:** 2–4 foundational citations from the reference
   list worth pulling if a prerequisite is unfamiliar.
4. **Delayed Caveat Reveal (lightweight active check):** Hold back your list of
   likely caveats / hidden bottlenecks for one turn. End with a single brief
   prompt:
   > *"Before I list the main caveats and blind spots I noticed: given their
   > setup, what looks like the biggest bottleneck or fragile assumption to
   > you? (Reply with a quick guess or `skip`.)"*

After the user responds (or says `skip`):
- If they gave a guess, briefly credit what they nailed, add only the **net
  new** caveats/blind spots they didn't mention (grounded in exact sections/
  figures — no formulaic `"Yes, but..."`), and keep it under 150 words.
- Present **Gate 2**:
  > **Gate 2 — Next move:** `done` (export reading note) · `defer` (log
  > prerequisites to study first) · `scrutinize` (emit handoff state for
  > `paper-scrutinize`) · or drill into one specific figure/section.

## Exit & Obsidian Reading Note

On `done`, `defer`, `scrutinize`, or `save state`, emit a clean **Obsidian
Flavored Markdown** note that can be saved straight into an Obsidian vault,
pasted directly into `paper-scrutinize`, or restored later via `resume from:`.
Keep YAML frontmatter strictly minimal (Obsidian Properties only—no prose
paragraphs in frontmatter), and tuck cross-skill session state into a
collapsed `> [!info]-` callout:

```markdown
---
title: "<paper title>"
aliases:
  - "<Short Name (Year)>"
  - "<arXiv / DOI>"
skill: paper-digest
updated: YYYY-MM-DD
source: https://...
pass_completed: 1 # or 2
decision: stop # stop | defer | escalate-to-scrutinize
tags:
  - learning/paper-digest
  - "<domain/topic-tag>"
---

# <Paper Title>

<Authors (Year)> · [Source](https://...) · Lens: *<user's goal or general triage>*

> [!abstract] Core Claim & Delta
> <1–2 crisp sentences with section/theorem/result pointers.>

## 5 Cs Overview

- **Category:** <paper type>
- **Context:** <exact lineage or problem gap>
- **Headline Assumptions:**
  - <assumption 1 (Sec./App. pointer)>
- **Prerequisites:** <machinery or concepts needed>

> [!warning] Caveats & Blind Spots
> - **<Label> (<pointer>):** <concise caveat>

## Open Questions

- [ ] <open question or deferred prerequisite>

> [!info]- Session & Register State
> - **Fluent:** <confirmed fluent domains/tools>
> - **Avoid uninvited:** <formalisms or jargon not to assume>
```

**Link hygiene (no phantom `[[Wikilinks]]`):**
- Never invent `[[Wikilinks]]` to notes that have not been verified to exist.
  Link unverified papers, tools, or external references with standard Markdown
  links (`[Title](https://...)`) or leave concepts as plain text.
- If a local Obsidian vault/notes directory is accessible before finalizing
  the note, run a **two-pass vault search**:
  1. **Outbound pass:** Search existing vault notes for referenced papers,
     tools, or prerequisites; use `[[Existing Note]]` *only* where a real note
     exists, keeping everything else as a verified external link or plain text.
  2. **Inbound pass:** Search existing vault notes for external URLs or
     mentions of the paper being digested (title, arXiv/DOI, URL, or alias)
     and upgrade those external links to `[[New Note]]` (list matches for
     confirmation before modifying existing notes unless the user opted into
     automatic edits).

## Commands the user can use anytime

- `pass 2` — advance from Pass 1 to Pass 2
- `skip` — reveal held-back caveats without guessing first
- `scrutinize` / `handoff` — emit the Obsidian note formatted for `paper-scrutinize`
- `register: <formalism>` — adjust mathematical/domain notation level
- `save state` / `resume from:` — export or restore the Obsidian Markdown note
- `no header` — hide the 1-line state stamp
