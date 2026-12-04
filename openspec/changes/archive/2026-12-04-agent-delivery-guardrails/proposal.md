## Why

Recent sessions produced correct outcomes but took far longer than the work
justified. The avoidable delays came from agent behavior, not from the
environment:

- Production prerequisites such as synchronization and exhaustive grant
  provenance were treated as blockers for preparation that did not require
  them.
- A collector was built around assumed API fields and permissions before a
  representative read validated response shapes, identifiers, and required
  scopes.
- An agent-added signing override (`--pinentry-mode error`) caused repeated
  failures that were attributed to the user's configured keys. Native signing
  worked once the override was removed.
- Heavyweight validation and expansive recovery notes were repeated during small
  iterations.

The role already deploys always-on instructions. These lessons belong there so
they apply to every repository instead of being rediscovered per session.

## What Changes

- Extend `files/agent-operating-rules.md` with guidance on separating
  preparation from production readiness, validating external integrations early
  with the least privilege, making validation proportional and explicit, and
  diagnosing failures before asking the user to intervene again.
- Extend `files/commit.md` with signing safeguards: use the configured signing
  mechanism, do not add overrides or weaken key security, and report blockers
  instead of bypassing signing.
- Extend `tests/test.yml` to assert the new guidance is deployed.
- Update `README.md` to describe the additional operating and signing
  safeguards.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `opencode-configuration`: Add delivery-scope, external-integration, validation,
  failure-diagnosis, and signing-safeguard requirements to the deployed global
  instruction files.

## Impact

- **Files modified**: `files/agent-operating-rules.md`, `files/commit.md`,
  `tests/test.yml`, `README.md`,
  `openspec/changes/agent-delivery-guardrails/`.
- **Defaults**: no new role variables.
- **Compatibility**: instruction-only additions. No deployment behavior,
  permissions, credentials, or task ordering changes.
- **Out of scope**: releasing the role, refreshing the installed Galaxy role,
  and applying the playbook. These are environment operations tracked
  separately from this change.
- **Consumers**: environment-specific overrides remain unnecessary; the
  guidance is generic and ships with the role.
