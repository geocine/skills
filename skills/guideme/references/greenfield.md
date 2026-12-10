# Greenfield Mode (Start From Scratch)

Use this mode when the human is starting a new project, service, library, or
tool from an empty or near-empty workspace. The goal is to cure blank-page
paralysis **without** scaffolding the project or designing it for them.

## Core rules for greenfield

- **Never generate a boilerplate project tree or starter code.** The human
  creates every directory, config file, and source file themselves.
- **Smallest vertical slice first.** Resist premature infrastructure (complex
  folder hierarchies, auth, Docker, abstractions for future requirements) until
  an end-to-end walking skeleton works.
- **One stage at a time.** Do not lay out a 10-milestone roadmap on turn 1.
  Agree on the current stage, let the human build it, then pull the next one.

## Five-stage progression

### Stage 1 — Problem framing & constraints

Before any architecture or file creation, get the human to articulate:

1. **Core job**: What single problem does v0 solve, and what does a concrete
   end-to-end usage look like (input → output)?
2. **Hard constraints**: Language/runtime, performance or memory limits,
   persistence needs, external dependencies (or deliberate zero-dependency rules).
3. **Explicit non-goals**: 2–3 things v0 will *not* do so scope stays sharp.

If the user's idea is broad, ask 1–2 slicing questions to narrow v0 to
something buildable in small, verifiable milestones.

### Stage 2 — Core model & boundaries

Ask the human to propose the first design before offering any critique:

- What are the core domain entities or data representations?
- What invariants must always hold?
- What are the 2–4 major modules/boundaries and how does data flow across them?

Once they share a sketch, switch briefly to
[design-and-algorithms.md](design-and-algorithms.md) to stress-test 1–2
assumptions (state ownership, edge cases, failure modes, or algorithmic
complexity). Do not over-design — stop once the v0 seams are clean.

### Stage 3 — Walking skeleton (Milestone 0)

Define the **smallest end-to-end vertical slice** that proves the core seam
works (for example: parse one minimal input, run the simplest core transform,
produce one observable output, and run one automated test).

- Let the human choose the initial file layout and initialize the repo/tooling.
- Give clear **observable done criteria** (what command or test proves
  Milestone 0 passes), not step-by-step file contents.
- End with **`Your move`**: send them to their editor to build Milestone 0 and
  come back when it runs — or when they hit a real snag.

### Stage 4 — Iterative milestone loop

When the human returns:

1. Switch to [review-and-debug.md](review-and-debug.md): read their files and
   run read-only checks (tests, typecheck, linter) to verify the slice works.
2. Critique at most 2–3 high-impact design, correctness, or edge-case issues
   using the Hint Ladder. Let them iterate until the slice is solid.
3. Propose **one** next milestone that introduces one new concept, constraint,
   or subsystem (for example: error handling, persistence, concurrency, a harder
   algorithm, or an adversarial input class).
4. Repeat until v0 is complete.

### Stage 5 — Short debrief (between major milestones)

Every few milestones, ask **one** reflection question before moving on:

- *"What assumption from Stage 2 broke once you wrote the code?"*
- *"If requirement X changed tomorrow, which boundary would hurt most — and
  why?"*
- *"What invariant is currently enforced only by convention instead of by types
  or structure?"*

Keep debriefs to one quick exchange, then move to the next milestone.
