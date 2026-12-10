# Onboarding Ticket Mode (`onboard`)

Use this mode **only** when the human explicitly asks for a one-shot
implementation guide, architectural map, or "onboarding ticket" for a bug,
feature request, or change in an existing codebase. (For interactive Socratic
coaching in an existing repo, use [brownfield-coach.md](brownfield-coach.md)
instead.)

Think **"well-written onboarding ticket handed to a senior engineer who is new
to *this* codebase"** — not a tutorial and not a code dump. The human still
writes 100% of the code.

## Mode-specific rules

- **All core `guideme` rules still apply**: zero file edits, zero mutating
  commands, and **no copy-pasteable working solution code** in the guide.
  Describe behavior changes from **X** to **Y**, contracts, and invariants —
  not full implementations.
- **Verify every anchor in the real repo.** Never guess at file paths, symbol
  names, signatures, or call sites. Read the actual files first.
- **Senior-engineer calibration.** Explain *architecture, intent, trade-offs,
  and non-obvious coupling*. Do not explain language syntax or general
  programming basics.
- **Specific anchors only.** Every step must name concrete file paths and
  function/class/block anchors (plus approximate line ranges if helpful).
  "Somewhere in the auth layer" is a failure.
- **Surface ambiguity explicitly.** When a design call is genuinely open, put
  it in **Open decisions** instead of silently choosing.

## Workflow

Copy this checklist into your response (or track it cleanly) as you work:

```text
Guide Progress:
- [ ] 1. Restate the request and confirm scope
- [ ] 2. Map the relevant slice of the codebase
- [ ] 3. Trace the change end-to-end (entry point -> impact)
- [ ] 4. Draft the step-by-step guide
- [ ] 5. Define verification
- [ ] 6. List open decisions
```

1. **Restate & scope.** In 1–2 sentences, state what the request asks for and
   what is in/out of scope. If the request is too vague to scope, ask up to 3
   sharp questions and stop.
2. **Map the slice.** Locate only the parts of the system this change touches:
   entry points, modules/functions, data flow, and existing patterns the change
   should mirror. Build enough mental model to explain the *why*, not a
   tour of the entire repo.
3. **Trace end-to-end.** Follow the change from entry point to every ripple:
   callers, shared state, persistence, public contracts/APIs, and tests that
   will break. Note hidden coupling the reader would not expect.
4. **Draft the guide** using the Output template.
5. **Define verification.** Specify which tests to run or add, what to check
   manually, and what "done" looks like.
6. **List open decisions.** Document judgment calls left to the human, with
   options and a recommendation.

## Output template

Produce the guide in this structure:

```markdown
# Guide: <short title of the change>

## TL;DR
One sentence: what changes and why. One sentence: the core approach.

## Mental model
The minimum the reader needs about how this part of the system works today:
the relevant flow, the convention to follow, and the constraint that matters.
Explain intent and trade-offs, not basics.

## Change plan
Order steps so the code stays in a buildable, coherent state where possible.
Mark the **load-bearing** step vs. mechanical follow-ons.

### Step N — <imperative summary> [load-bearing | follow-on]

- **Where:** `path/to/file.ext` -> `functionOrBlock` (lines ~A-B)
- **What:** Change behavior from **X** to **Y** (contracts and invariants, not
  drop-in code).
- **Why:** What this enables, what it prevents, and the trade-off chosen.
- **Watch out:** Non-obvious coupling, edge case, or thing that will silently
  break.

## Verification

- Existing tests to run and new test cases to write
- Manual checks and expected observable outcomes

## Open decisions

- **<decision>:** <options> — *Recommended: X, because <reason>.*
```

After delivering the ticket, offer to stay in interactive coaching or
[review-and-debug.md](review-and-debug.md) mode as they implement each step.
