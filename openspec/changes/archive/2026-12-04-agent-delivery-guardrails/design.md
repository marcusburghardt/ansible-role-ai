## Context

`files/agent-operating-rules.md` and `files/commit.md` are deployed as global
OpenCode instructions. They already cover autonomy, context budget, shell
hygiene, delegation, commit format, and trailers. They do not cover how to scope
a deliverable, how much validation is proportionate, how to approach an external
API, or how to handle signing failures without weakening security.

The observed delays were process failures, not capability gaps: the agent had
the tools and permissions it needed.

## Goals / Non-Goals

**Goals:**

- Encode the smallest-deliverable and preparation-versus-production distinction.
- Require early, least-privilege validation of external integrations.
- Make validation scope explicit and avoid redundant expensive reruns.
- Require diagnosing agent-added overrides before escalating to the user.
- Preserve the user's configured Git signing path and key security.

**Non-Goals:**

- Adding role variables, tasks, permissions, or credential handling.
- Creating a new instruction file or restructuring the instruction chain.
- Weakening any mandatory gate or repository policy.
- Releasing the role or applying the playbook as part of this change.

## Decisions

### 1. Extend the existing instruction files

Add sections to the files that are already deployed and loaded. A new file
would need a deployment task, an instruction-chain entry, and README surface for
no additional isolation benefit.

### 2. Keep guidance behavioral, not tool-specific

Rules refer to "external API" and "configured signing mechanism" rather than
GitHub, GraphQL, GPG, or a particular wrapper. The same lessons apply to other
providers and signing backends.

### 3. Preserve least privilege in the wording

The integration rule prefers documented read-only operations and existing
authorized access. It requires investigating lower-privilege alternatives before
requesting broader permissions, and it forbids expanding credentials merely to
simplify implementation.

### 4. Test the deployed content, not the source only

`tests/test.yml` already slurps deployed instruction files. Extend those
assertions so a deployment regression or accidental removal is caught by the
isolated role test.

## Risks / Trade-offs

- **Instruction growth**: the files get longer and consume context in every
  session. Mitigation: terse, non-overlapping bullets grouped by concern.
- **Over-correction**: "smallest deliverable" could be read as discouraging
  necessary safeguards. Mitigation: the rule explicitly preserves mandatory
  gates and forbids presenting incomplete evidence as production-ready.
- **Signing wording could block legitimate fixes**: mitigation: the rule permits
  overrides only with explicit human authorization and requires reporting the
  blocker, not disabling signing.
