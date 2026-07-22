# Conventions

The patterns every workspace in this factory follows. The folder structure *is* the
orchestration: numbering is execution order, boundaries are separation of
concerns. These are old ideas — separation of concerns, one-way dependencies, canonical
sources, pipe-and-filter architecture — applied to structuring context for an
AI agent working a regulated software-engineering pipeline.

The agent reads down five layers and stops when it has what it needs.

```
Layer 0  CLAUDE.md            "Where am I?"             Always loaded
Layer 1  workspace CONTEXT.md "Where do I go?"          Read on entry
Layer 2  stage CONTEXT.md     "What do I do here?"      Read per stage
Layer 3  reference material   "What rules apply?"       Loaded selectively
Layer 4  working artifacts    "What am I working with?" Loaded selectively
```

Layer 3 is the **factory**: conventions, compliance rules, examples, stack
defaults, agent briefs, templates. Configured once, stable across every run,
and stored in `engineering-vault/`. Layer 4 is the **product**: this run's
feature idea and the output of each stage. It changes every time and lives in
each stage's `output/` folder.

---

## Foundational principles

- **One stage, one job.** A stage that researches does not write. A stage that
  writes does not validate. Defects found downstream route back to the stage
  that owns them; they are not patched in place.
- **Plain text as the interface.** Stages communicate through Markdown and code
  files. Anything that reads text can participate; anyone with an editor can
  inspect or change any artifact.
- **Layered context loading.** A stage loads only the context its contract
  names. Less irrelevant context means better output. This is prevention, not
  compression.
- **Every output is an edit surface.** Each stage writes a file a human can
  open, edit, and save before the next stage runs. The next stage picks up
  whatever the human left there.
- **Configure the factory, not the product.** Setup is run once per workspace to
  capture stack, identity, and structural decisions. After that, each run
  produces a deliverable using the same configuration.

---

## Architecture

1. **Stage contracts.** Every stage `CONTEXT.md` has three parts: Inputs (a
   table of what to read), Process (numbered steps), and Outputs (a table of
   what to write). Simple enough for anyone to read; structured enough for an
   agent to follow.
2. **Stage handoffs.** `output/` folders connect stages. The output of stage N
   is the input of stage N+1. Edit any output and the next stage uses your
   edit.
3. **One-way references.** If A references B, B does not reference A. No
   circular dependencies. Stages reference the vault; the vault never
   references a stage.
4. **Selective section routing.** Inputs tables name the *sections* of a file to
   load, not the whole file. "Load the Service-layer and Error-handling
   sections of `backend.md`," not "load `backend.md`." This is how the factory
   keeps each stage lean even when a source file is large.
5. **Canonical sources.** Every piece of information has exactly one home in
   `engineering-vault/`. Other files point to it. The moment the same rule
   lives in two files, the two copies drift. (This factory was converted *out*
   of a structure that copied every reference into all nine stages.)

---

## Quality

6. **Specs are contracts.** Spec stages define WHAT changes and WHEN, not HOW.
   The build stages have creative freedom within the quality floor set by the
   conventions and compliance rules.
7. **Checkpoints.** Stages where the agent makes judgement calls pause for human
   steering between units of work — the agent completes a unit, presents what it
   found or decided, and waits before continuing.
8. **Stage audits.** A quality checklist the agent runs *after* doing the work
   but *before* writing output. Each check has an unambiguous pass condition.
9. **Value validation.** A stage states what kinds of value its output must
   deliver before it starts producing, so quality is defined up front rather
   than judged after.
10. **Docs over outputs.** The vault is the authoritative source for how to
    build. Agents do not learn patterns by reading earlier outputs — early
    outputs are the weakest outputs, and learning from them locks in mistakes.

---

## Onboarding

11. **Questionnaire design.** Flat, all-at-once, system-level only. The
    questionnaire configures the production system (stack, identity, compliance
    posture), not a single run. Questions that capture conventions extract
    concrete examples, not vague descriptions.
12. **Shared constants.** Code-producing workspaces define shared constant files
    that all generated code imports from. Change a value once; it updates
    everywhere.

---

## Approval gates

This is a regulated-environment pipeline. Human approval gates are first-class,
not optional. A gate is a stage whose output a human must approve before the
next stage runs. Gates sit at meaningful artifact boundaries — story, spec,
validation findings, final package. A stage marked as a gate states its review
questions in its `CONTEXT.md` and does not assume approval.

---

## Structural rules (enforced on every stage)

- Each stage `CONTEXT.md` stays under ~80 lines. If it grows past that, the
  stage is probably doing more than one job.
- Reference files in the vault aim for under ~200 lines. Larger legacy files are
  handled by selective section routing until they are split.
- `output/` folders contain only `.gitkeep` in a clean workspace. Run artifacts
  are produced by running the pipeline, not committed as part of the factory.
- Creative stages (research, story, spec, build, validate) carry at least one
  checkpoint and an audit section. Linear stages may run straight through.
- When a request is ambiguous, a stage asks one focused question rather than
  guessing. When a request touches a regulatory, brand, or `do-not-modify`
  matter it cannot resolve from the vault, it stops and routes the question to a
  stakeholder.
