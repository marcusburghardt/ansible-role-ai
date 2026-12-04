# Spec Delta

## ADDED Requirements

### Requirement: Separate preparation from production readiness

`files/agent-operating-rules.md` SHALL require establishing the smallest
requested deliverable and its acceptance criteria before expanding
implementation. It SHALL distinguish preparation and inspection from production
adoption or execution, and SHALL NOT make production prerequisites into
preparation blockers unless the requested output depends on them.

#### Scenario: Preparation does not require production adoption

- **WHEN** the requested output is an artifact that can be prepared and
  inspected without production imports, applies, or enforcement
- **THEN** the agent SHALL produce it without treating those production steps as
  prerequisites

#### Scenario: Partial result has explicit limits

- **WHEN** the specification permits an incomplete result
- **THEN** the agent SHALL deliver the useful portion with its limitations
  stated, and SHALL NOT describe it as production-ready

#### Scenario: Mandatory gate remains mandatory

- **WHEN** a required review, approval, or execution gate applies to the
  requested action
- **THEN** the agent SHALL stop at that gate rather than bypassing it to finish

### Requirement: Validate external integrations early with least privilege

`files/agent-operating-rules.md` SHALL require validating a representative
end-to-end path before extensive implementation around an external API,
including authentication, response shapes, identifiers, pagination, and required
permissions. It SHALL prefer documented read-only operations using existing
authorized access, and SHALL require investigating lower-privilege alternatives
before requesting broader permissions.

#### Scenario: Unverified response assumptions

- **WHEN** implementation depends on external response shapes, identifier
  formats, or permission scopes that have not been verified
- **THEN** the agent SHALL perform a bounded representative check or consult
  sanitized recorded responses before building the full implementation

#### Scenario: Broader permission appears convenient

- **WHEN** a proposed credential or scope expansion would simplify the
  implementation
- **THEN** the agent SHALL first investigate documented read-only or
  lower-privilege alternatives and SHALL NOT request the expansion merely for
  convenience

#### Scenario: Credentials are never broadened silently

- **WHEN** existing authorized access is insufficient for the requested
  operation
- **THEN** the agent SHALL report the limitation and the minimum additional
  access required instead of requesting, exposing, or expanding credentials on
  its own

### Requirement: Make validation proportional and explicit

`files/agent-operating-rules.md` SHALL require focused tests during iteration
and the required full suite at meaningful delivery boundaries or after a change
invalidates earlier results. It SHALL require recording which revision and scope
a result covers, avoiding repeated unchanged expensive checks, keeping recovery
notes concise, and reporting what was and was not validated.

#### Scenario: Small iteration

- **WHEN** a change affects a narrow unit during development
- **THEN** the agent SHALL run the focused tests for that unit rather than the
  entire suite

#### Scenario: Delivery boundary

- **WHEN** work is ready to push, review, or merge
- **THEN** the agent SHALL run the required full validation for the final
  revision

#### Scenario: Stale result

- **WHEN** a later change invalidates an earlier validation result
- **THEN** the agent SHALL re-run the affected validation and SHALL NOT present
  the earlier result as current

### Requirement: Diagnose failures before requesting repeated intervention

`files/agent-operating-rules.md` SHALL require inspecting agent-added flags,
wrappers, and environment overrides before attributing a failure to credentials
or user configuration. It SHALL require a concrete diagnostic hypothesis or a
changed condition before retrying, and SHALL NOT ask the user to repeat the same
intervention without new evidence.

#### Scenario: Operation fails after agent override

- **WHEN** an operation fails and the agent added a flag, wrapper, or
  environment override
- **THEN** the agent SHALL inspect or remove that addition before asking the
  user to change credentials or configuration

#### Scenario: Repeated request to the user

- **WHEN** a retry would ask the user to repeat an intervention already
  attempted
- **THEN** the agent SHALL first identify what changed or what new evidence
  justifies the request

### Requirement: Preserve the configured Git signing path

`files/commit.md` SHALL require using Git's configured signing mechanism,
including a user-configured signer or wrapper. It SHALL forbid introducing
signing overrides, pinentry modes, or cache-policy changes without explicit
human authorization, and SHALL forbid disabling signing, bypassing hooks, or
weakening key-security settings to complete a commit.

#### Scenario: Signing fails under the configured setup

- **WHEN** a commit fails because signing cannot complete
- **THEN** the agent SHALL inspect the error and any agent-added overrides before
  asking the user to unlock or reconfigure a key

#### Scenario: Override would make signing succeed

- **WHEN** an agent-added signing option would bypass the configured
  authorization path
- **THEN** the agent SHALL remove the override and use the configured mechanism
  rather than requiring a credential change

#### Scenario: Signing remains blocked

- **WHEN** the configured signing path still cannot succeed
- **THEN** the agent SHALL report the blocker and SHALL NOT disable signing,
  bypass hooks, or weaken key-security settings to finish the commit
