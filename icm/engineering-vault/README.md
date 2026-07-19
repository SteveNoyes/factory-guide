# engineering-vault — the factory's canonical knowledge

This is the single home for all **Layer 3** reference material: the stable
knowledge the factory is built from. Every workspace and every stage references
files here. Nothing here references back into a workspace (one-way references).

In the previous version of this factory, every file below was copied into all
nine stage folders — nineteen reference files duplicated nine times. This vault
replaces that with one canonical copy of each. Edit a rule here once and it
takes effect for every workspace and every stage.

## What lives here

| Folder / file | Holds | Who reads it |
|---|---|---|
| `conventions/` | `general`, `js`, `backend`, `frontend`, `testing` standards | Research, spec, both builders, test |
| `compliance/` | `regulated-environment-rules.md`, `do-not-modify.md` | Every stage |
| `examples/` | Reference `backend-feature`, `frontend-feature`, `test-suite` patterns | Builders, test |
| `stack/` | `target-spec.md` (default stack), `deployment-notes.md` | Research, spec, package |
| `agent-briefs/` | The role prompt for each stage (`research`, `story`, `spec`, `backend`, `frontend`, `test`, `validate`, `document`, `package`) | The matching stage |
| `templates/` | Output shapes: `story`, `spec`, `documentation`, `package-manifest`, `validator-checklist` | The stage that produces that artifact |
| `knowledge-base.md` | Cross-cutting domain knowledge | Loaded selectively where a stage's contract calls for it |

## How stages use it

A stage never loads this whole folder. Its `CONTEXT.md` Inputs table names the
specific files — and the specific *sections* of those files — it needs. That is
"selective section routing": the mechanism that keeps each stage's context small
even when a source file is long.

## Editing

- Change a convention, compliance rule, or stack default **here**, once.
- `agent-briefs/` files are the canonical role definitions. The same brief is
  reused across workspaces (e.g. all three workspaces' research stages route to
  `agent-briefs/research.md`, each selecting the section for its mode).
- Keep new reference files under ~200 lines where practical. A few legacy files
  are longer; stages handle them with section routing until they are split.
