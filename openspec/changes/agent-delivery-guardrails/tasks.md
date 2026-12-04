## 1. Operating rules

- [x] 1.1 Add a `Deliverables and scope` section that establishes the smallest
  requested deliverable and separates preparation or inspection from production
  adoption or execution.
- [x] 1.2 Add an `External integrations` section that requires an early
  representative end-to-end validation, prefers read-only operations, and
  requires investigating lower-privilege access before requesting broader
  permissions.
- [x] 1.3 Add a `Validation` section that requires focused iteration tests, full
  suites at delivery boundaries, revision-scoped results, and concise recovery
  notes.
- [x] 1.4 Extend `When something stalls` with failure diagnosis: inspect
  agent-added flags, wrappers, and environment overrides before escalating, and
  retry only with new evidence.

## 2. Commit standards

- [x] 2.1 Add a `Signing` section that requires the configured signing
  mechanism, forbids unauthorized overrides or weakened key security, and
  requires reporting blockers instead of bypassing signing.

## 3. Verification and documentation

- [x] 3.1 Extend `tests/test.yml` to assert the deployed operating rules and
  commit standards contain the new guidance.
- [x] 3.2 Update `README.md` to describe the operating-rule and signing
  safeguards.
- [x] 3.3 Run `make lint` and `make test`.
- [ ] 3.4 Release the role through its normal workflow and refresh the installed
  Galaxy role before applying the playbook.
