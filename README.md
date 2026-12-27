ansible-role-ai
===============

This Ansible Role will ensure AI developer tools are installed, updated, and configured
according to user preferences. Settings can be customized through variables. Take a look
in the existing defaults defined in `defaults/main.yml` and override them in a Playbook.

This role will:
- Install and manage Ollama for running open models locally (enabled by default);
- Pull a curated selection of open models via Ollama (default: `qwen3:8b`);
- Ensure OpenCode V2 (`@opencode/cli`) is installed and updated via npm;
- Ensure OpenSPEC (@fission-ai/openspec) is installed and updated via npm;
- Ensure SpecKit (specify-cli) is installed and updated via uv;
- Deploy the OpenCode configuration file (`opencode.json`) with customizable model, provider, and permission settings;
- Deploy an AI agent wrapper script for launching OpenCode with proper environment variables;
- Auto-discover and deploy built-in OpenCode commands, with support for disabling specific commands and adding custom ones from external paths;
- Auto-discover and deploy built-in OpenCode skills, with support for disabling specific skills and adding custom ones from external paths;
- Optionally clean up specific commands and skills from the target host;
- Optionally install system-level dependencies (nodejs, npm, uv) when enabled;
- Optionally deploy a Grafana metrics dashboard with a helper script for visualizing opencode-metrics data via an ephemeral podman container;

Requirements
------------

- `community.general` Ansible collection (for `community.general.npm` module)
- `npm` / `nodejs` on the target host (or enable `install_dependencies` task)
- `uv` on the target host (or enable `install_dependencies` task)
- `curl` on the target host (for Ollama install script, when `install_ollama` is enabled)

Role Variables
--------------

You can customize your environment in a very simple and centralized way editing some variables in:
- `defaults/main.yml`

In some rare cases, you may change some configuration to reflect your local environment in:
- `vars/*.yml`

Observe that the above variables could be set in your Playbook too, which is much more elegant.
Take a look in the Example Playbook section.

### Key Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ai_tasks` | See defaults | List of sub-tasks with `enabled` flags |
| `ai_ollama_install_method` | `auto` | Install method: `auto`, `package`, or `script` |
| `ai_ollama_selinux_policy` | `false` | Deploy confined SELinux policy for Ollama (see below) |
| `ai_ollama_service_enabled` | `false` | Enable Ollama service to persist across reboots |
| `ai_ollama_service_state` | `started` | Ollama service runtime state (`started` or `stopped`) |
| `ai_ollama_models` | See defaults | Curated list of models to pull (with `enabled` flags) |
| `ai_opencode_version` | `latest` | OpenCode V2 version (`latest` or pinned, e.g., `2.0.0`) |
| `ai_openspec_version` | `latest` | OpenSPEC version (`latest` or pinned) |
| `ai_speckit_version` | `latest` | SpecKit version (`latest` or pinned tag, e.g., `v0.4.4`) |
| `ai_model` | `ollama/qwen3:8b` | Primary AI model |
| `ai_opencode_agent_build_model` | `{{ ai_model }}` | Model for build agent |
| `ai_opencode_agent_plan_model` | `{{ ai_model }}` | Model for plan agent |
| `ai_opencode_agent_explore_model` | `{{ ai_model }}` | Model for explore agent |
| `ai_opencode_agent_general_model` | `{{ ai_model }}` | Model for general agent |
| `ai_opencode_agents` | See defaults | Full agent routing dict (rendered into `opencode.json`) |
| `ai_opencode_metrics_version` | `0.7.0` | opencode-metrics version; `0.7.0` provides permission-capture contract v1 and requires OpenCode V2. Loading remains opt-in (set `"local"` for local dev) |
| `ai_opencode_metrics_local_path` | `""` | Path to local opencode-metrics repo (only used when version is `"local"`) |
| `ai_opencode_metrics_config` | `{}` | Optional metrics plugin config dict (deployed as `config.yaml` when non-empty) |
| `ai_opencode_metrics_data_dir` | `~/.local/share/opencode-metrics` | Metrics plugin data directory (bind-mounted into Grafana container) |
| `ai_opencode_metrics_data_dir_mode` | `0775` | Data directory mode; group-writable so the Grafana user can create the SQLite `-shm` index |
| `ai_opencode_plugins` | `[]` | V2 plugins; metrics excluded pending V2 migration |
| `ai_opencode_permissions` | `[]` | Ordered permission rules appended to defaults; last match wins |
| `ai_opencode_compaction` | See defaults | Compaction settings dict (`auto`, `keep.tokens`, `buffer`) |
| `ai_opencode_mcp_servers` | `{}` | MCP servers rendered as the OpenCode V2 `mcp.servers` block (see below) |
| `ai_opencode_providers` | See defaults | Provider catalog for OpenCode (rendered into `opencode.json`) |
| `ai_opencode_ollama_models` | See defaults | Ollama models visible in OpenCode (subset of pulled models) |
| `ai_gcp_project` | `your-gcp-project` | GCP project for Vertex AI (see note below) |
| `ai_vertex_location` | `us-central1` | GCP Vertex AI region (see note below) |
| `ai_vertex_credentials_file` | `""` | Protected service-account JSON key file on the target host, exported as `GOOGLE_APPLICATION_CREDENTIALS` (see note below) |
| `ai_enmaas_key_file` | `""` | Protected API-key file on the target host, readable by the OpenCode server |
| `ai_opencode_restart_service` | `true` | Restart the shared OpenCode service after the role changes its installation or configuration |
| `ai_agent_script_name` | `skynet` | Name of the wrapper script in `~/bin/` |
| `ai_opencode_server_env` | See defaults | Environment exported by the launcher and passed to the restarted service (default: `TRUSTED_GITHUB_ORGS`); consumer entries are preserved and merged |
| `ai_opencode_instructions` | See defaults | Global commit standards, coding standards, agent operating rules, `.specify/memory/constitution.md`, and `AGENTS.md` |
| `ai_trusted_github_orgs` | `[]` | Trusted GitHub organizations for command security |
| `ai_opencode_commands_disabled` | `[]` | Built-in command names to skip (without `.md`) |
| `ai_opencode_commands_custom` | `[]` | Custom commands to deploy (list of `src`/`name` dicts) |
| `ai_opencode_skills_disabled` | `[]` | Built-in skill names to skip (directory name) |
| `ai_opencode_skills_custom` | `[]` | Custom skills to deploy (list of `src`/`name` dicts) |
| `ai_skills_target` | `agent-neutral` | Skills deploy target: `agent-neutral` or `opencode` |
| `ai_opencode_commands_cleanup` | `[]` | Command filenames to remove (used by `cleanup_opencode`) |
| `ai_opencode_skills_cleanup` | `[]` | Skill directory names to remove (used by `cleanup_opencode`) |
| `ai_grafana_metrics_port` | `3033` | Host port for the Grafana container |
| `ai_grafana_metrics_container_name` | `opencode-grafana` | Podman container name |
| `ai_grafana_metrics_script_name` | `opencode-grafana` | Helper script name in `~/bin/` |
| `ai_grafana_metrics_image` | `docker.io/grafana/grafana:13.3.0` | Pinned Grafana container image |
| `ai_grafana_metrics_sqlite_plugin` | `frser-sqlite-datasource` | SQLite datasource plugin ID installed at container start |
| `ai_grafana_metrics_sqlite_plugin_version` | `4.0.6` | Pinned SQLite datasource plugin version |
| `ai_grafana_metrics_provisioning_dir` | `~/.config/opencode/grafana` | Grafana provisioning and dashboard files directory |
| `ai_grafana_metrics_monthly_budget` | `300` | Monthly cost budget (USD). Drives color thresholds on all cost KPI panels |

### Ollama (Local Models)

Ollama is **enabled by default**, giving every user a working OpenCode setup at zero cost.
The role installs Ollama, manages the systemd service, and pulls models from a curated list.

**Install method:**

By default (`ai_ollama_install_method: auto`), the role detects the OS family and uses the
native package manager when available:

| Method | When used | How it installs |
|--------|-----------|-----------------|
| `package` | RedHat/Fedora, Debian/Ubuntu (auto-detected) | `dnf install ollama` / `apt install ollama` |
| `script` | Other distros (fallback) | Official install script from `ollama.com` |

You can force a specific method by overriding the variable:

```yaml
ai_ollama_install_method: script    # force install script on any distro
```

**SELinux policy (disabled by default):**

On SELinux-enforcing systems (e.g., Fedora), the Ollama package does not ship its own
SELinux policy. Without one, Ollama runs as `init_t` (the generic systemd service context)
and is denied network access -- it cannot bind to port 11434 or pull models from the
registry.

Setting `ai_ollama_selinux_policy: true` deploys a confined policy that creates a dedicated
`ollama_t` domain with only the permissions Ollama needs:

| Permission | Purpose |
|------------|---------|
| Bind to port 11434 | Serve the local API |
| Listen/accept TCP connections | Handle API requests |
| Connect to HTTPS ports | Pull models from `registry.ollama.ai` |
| Read `/proc/sys/net`, `/proc/meminfo` | Network config and memory detection |
| Read/write `/usr/share/ollama` | Model storage |
| DNS resolution | Resolve registry hostname |
| Read `/etc/*`, NSS, locale | Standard daemon operation |

The full policy with detailed rationale for each rule is in `files/selinux/ollama.te`.

```yaml
ai_ollama_selinux_policy: true    # enable on SELinux-enforcing hosts
```

> **Note:** This installs `selinux-policy-devel` and `policycoreutils-python-utils` as
> build dependencies on the target host.

**Service lifecycle:**

| `ai_ollama_service_enabled` | `ai_ollama_service_state` | Behavior |
|-----------------------------|---------------------------|----------|
| `false` (default) | `started` (default) | Runs now, gone after reboot |
| `true` | `started` | Runs now, auto-starts on boot |
| `false` | `stopped` | Installed but not running |
| `true` | `stopped` | Will start on next boot, not now |

**Model selection:**

The default curated list enables only `qwen3:8b` (~5 GB, runs on virtually any modern
hardware). Enable additional models in your playbook:

```yaml
ai_ollama_models:
  - { enabled: true, name: 'qwen3:8b' }
  - { enabled: true, name: 'qwen3:32b' }      # strong all-round (~20 GB VRAM)
  - { enabled: false, name: 'devstral' }        # Mistral code model (~15 GB VRAM)
  - { enabled: false, name: 'qwen3-coder:a3b' } # MoE code specialist (~20 GB VRAM)
  - { enabled: false, name: 'llama3.1:8b' }     # Meta general model (~5 GB VRAM)
```

Models are only pulled when the Ollama service is running. If you set
`ai_ollama_service_state: stopped`, model pulls are gracefully skipped.

**OpenCode-visible models:**

By default, all enabled models appear in OpenCode. To control which pulled models are
visible in the OpenCode `/models` picker, override `ai_opencode_ollama_models`:

```yaml
ai_opencode_ollama_models:
  qwen3:8b:
    name: "Qwen 3 8B (local)"
  qwen3:32b:
    name: "Qwen 3 32B (local)"
```

### Provider Configuration

The OpenCode provider catalog is fully data-driven via the `ai_opencode_providers`
variable. By default, both Ollama and Google Vertex are configured. Override
this variable to add, remove, or customize providers:

```yaml
# Ollama-only setup (remove Vertex entirely)
ai_opencode_providers:
  ollama:
    package: "aisdk:@ai-sdk/openai-compatible"
    name: "Ollama (local)"
    settings:
      baseURL: "http://localhost:11434/v1"
    models: "{{ ai_opencode_ollama_models }}"
```

### Google Vertex AI Configuration

If you are using Google Vertex AI as the model provider, you **must** set the following
variables to your real values in your playbook:

```yaml
ai_gcp_project: "my-actual-gcp-project"
ai_vertex_location: "us-east5"
ai_model: "google-vertex/claude-opus-4-6@default"
ai_opencode_agent_explore_model: "anthropic/claude-sonnet-4-5"
```

These values are written to `providers.google-vertex.settings.project` and
`settings.location`. They are unused when `google-vertex` is removed from
`ai_opencode_providers`. Authenticate through Google Application Default Credentials.

For key-based ADC, store the GCP service-account JSON key in a protected file on each
target host (for example, `~/.config/vertex/service-account.json` with mode `0600`) and
set its path. Only the path is rendered by Ansible; the key is never read by the role:

```yaml
ai_vertex_credentials_file: "{{ ai_user_home_dir }}/.config/vertex/service-account.json"
```

When set, the role exports `GOOGLE_APPLICATION_CREDENTIALS` with the expanded path on
both launch paths — the launcher script and the role-driven shared-service restart —
merged with `ai_opencode_server_env`, so consumer entries are preserved. When left
empty, the environment is unchanged and authentication falls back to
`gcloud auth application-default login`. Because the shared service only receives this
environment through the launcher or a role-driven restart, start OpenCode via the
launcher script (or let the role restart the service) after changing this variable.

### EnMaaS API Key File

Store only the API key as plain text in a protected file on each target host
(for example, `~/.config/enmaas/api-key` with mode `0600`). Set its absolute path in
the playbook so it is unambiguous for every consumer:

```yaml
ai_enmaas_key_file: "{{ ai_user_home_dir }}/.config/enmaas/api-key"
```

Point the provider at the file instead of an environment variable:

```yaml
ai_opencode_providers:
  enmaas:
    name: "EnMaaS"
    package: "@opencode/ai/providers/openai-compatible"
    settings:
      baseURL: "https://api.enmaas.devshift.net/v1"
      apiKey: "{file:{{ ai_enmaas_key_file }}}"
```

The OpenCode server reads the file itself, so the shared background service works
regardless of how or when it was started. Ansible renders only the path; the key
is neither read during deployment nor embedded in generated files.

`{file:...}` substitutes the contents literally, so the file must not end with a
newline:

```bash
printf '%s' "$(cat ~/.config/enmaas/api-key)" > ~/.config/enmaas/api-key.trimmed
mv ~/.config/enmaas/api-key.trimmed ~/.config/enmaas/api-key
chmod 600 ~/.config/enmaas/api-key
```

The launcher also exports `ENMAAS_KEY` when `ai_enmaas_key_file` is set, which
keeps `--standalone` and other tools working. A configured unreadable or empty
file stops the launcher.

### Shared Background Service

OpenCode V2 clients talk to one per-user background server. The role restarts it
automatically when a playbook run changes the installation or configuration:

```yaml
ai_opencode_restart_service: true   # default
```

- Only a running service is restarted; the role never starts one.
- Stored sessions survive a restart; in-flight requests are interrupted.
- The restarted service receives `ai_opencode_server_env` (`TRUSTED_GITHUB_ORGS`),
  the same environment the launcher exports, so command security checks keep
  working.
- Set the variable to `false` to manage restarts manually.

Because a service restarted by Ansible does not inherit the launcher's
environment, provider credentials belong in provider settings (for example,
`apiKey: "{file:...}"`) rather than in exported variables.

### Launcher Verification

After installing `@opencode/cli`, the role reports every `opencode` and
`opencode2` launcher found on `PATH`. The V2 package publishes both names as
aliases for the same executable. If `opencode` does not resolve, the role removes
dangling launcher symlinks left by earlier installs and recreates `opencode` as a
symlink to `opencode2` when that alias resolves. When it still cannot resolve,
the play fails with the discovered paths instead of deploying a launcher that
cannot start.

### Cost Optimization (Paid Providers)

When using paid API providers, OpenCode sessions can burn tokens on tasks that don't
require the most capable model. The role supports three complementary strategies to
reduce cost, informed by the
[OpenCode Token Efficiency Configuration Guide](https://gist.github.com/jflowers/c54514358abf892df84d5e6b8e7d7772)
by [jflowers](https://github.com/jflowers).

**Agent model routing:**

The role assigns each OpenCode agent its own model variable, all defaulting to
`ai_model`. For three-tier routing (Opus / Sonnet / Haiku), override individual
agent variables:

```yaml
ai_model: "google-vertex/claude-opus-4-6@default"
ai_opencode_agent_explore_model: "google-vertex/claude-haiku-4-5@20251001"
ai_opencode_agent_plan_model: "google-vertex/claude-sonnet-4-6@default"
ai_opencode_agent_general_model: "google-vertex/claude-sonnet-4-6@default"
```

This routes build to Opus, plan/general to Sonnet, and explore to Haiku.

**Plugins (metrics opt-in):**

The [`@mburghardt/opencode-metrics`](https://github.com/marcusburghardt/opencode-metrics)
plugin is V2-compatible from `0.5.0`; `0.7.0` adds the permission-capture
contract version 1 used by `/session_retro`. Loading remains opt-in: list the
package in `ai_opencode_plugins`. The default is:

```yaml
ai_opencode_plugins: []
```

OpenCode installs npm plugins automatically at startup. Plugin-specific configuration
files (e.g., `dcp.jsonc`) are managed by the user outside this role.

**Local development of opencode-metrics:**

The role retains the local loader and configuration deployment for plugin
development. The local build must target the OpenCode V2 plugin API.

Workflow:

1. Make code changes in your local `opencode-metrics` repository
2. Build the plugin: `make build` (produces `dist/index.js`)
3. Set the role variables in your playbook:
   ```yaml
   ai_opencode_metrics_version: "local"
   ai_opencode_metrics_local_path: "~/GIT/me/opencode-metrics"
   ```
4. Run the playbook to deploy the loader file
5. OpenCode reloads configuration automatically; use `/reload` to force a reload

The role writes a TypeScript loader file at `~/.config/opencode/plugins/opencode-metrics.ts`
that imports the plugin from the local path. The default `plugins` list remains empty.
A leading `~` in the path is expanded to the target user's home directory.

**Switching back to npm mode:**

To switch back from local to npm-managed installation:

1. Set `ai_opencode_metrics_version` back to a semver string (e.g., `"0.7.0"`) or `"latest"`
2. Remove or leave `ai_opencode_metrics_local_path` as-is (it is ignored in npm mode)
3. Run the playbook -- the loader file is removed automatically. The default
   `plugins` list stays empty unless you add the package to it

**Metrics plugin configuration (optional):**

By default, the metrics plugin creates its own `config.yaml` with sensible defaults at
first run. To customize classification or budget rules, set `ai_opencode_metrics_config`
in your playbook:

```yaml
ai_opencode_metrics_config:
  version: 1
  classification_rules:
    - name: debugging
      conditions:
        - field: session_title
          operator: contains
          value: debug
  budget_rules:
    - period: monthly
      limit_usd: 300
```

When non-empty, the role deploys the config to `{{ ai_opencode_metrics_data_dir }}/config.yaml`.

**Compaction tuning:**

The role deploys compaction settings via the `ai_opencode_compaction` variable. The
defaults enable automatic compaction with a retained-context token budget:

```yaml
ai_opencode_compaction:
  auto: true
  keep:
    tokens: 15000    # recent context retained
  buffer: 10000     # reserved token buffer
```

Override to tune for your context window size or disable compaction entirely.

### MCP Servers

The role owns `opencode.json`, so a server added with `opencode mcp add` disappears
on the next playbook run. Declare servers in `ai_opencode_mcp_servers` instead and
they stay reviewable, versioned, and idempotent.

Each entry is a complete OpenCode V2 server object, rendered unchanged under
`mcp.servers`:

```yaml
ai_opencode_mcp_servers:
  playwright:
    type: local
    command: ["npx", "-y", "@playwright/mcp@latest", "--browser", "chrome"]
```

The deployed configuration places these entries under `mcp.servers`:

```json
"mcp": {
  "servers": {
    "playwright": {
      "type": "local",
      "command": ["npx", "-y", "@playwright/mcp@latest", "--browser", "chrome"]
    }
  }
}
```

The `mcp` block is always rendered. The default `{}` produces
`"mcp": {"servers": {}}`, which also clears any server left behind by a manual
`opencode mcp add`.

The role does not model individual server fields, so new OpenCode options pass
through without a role release. See the
[OpenCode MCP documentation](https://opencode.ai/docs/mcp-servers/) for the
available fields.

**Scope:** installing a server package (for example, the npm package behind
`npx -y @playwright/mcp`) and granting MCP tool permissions remain consumer
responsibilities. Installation belongs in your playbook, and tool permissions
belong in `ai_opencode_permissions`.

**Secrets:** the configuration file is mode `0600`, but values are stored in
plaintext. Prefer environment substitution such as `{env:MY_API_KEY}` or a
reference to a protected file over inline credentials.

### Migration to OpenCode V2

- The role removes the global V1 `opencode-ai` npm package before installing
  `@opencode/cli`. Version pins must target V2.
- `ai_small_model`, `ai_opencode_options`, and `ai_opencode_disabled_providers`
  have been removed. Use `ai_model` or individual agent model variables for routing.
- Provider overrides use `package` instead of `npm` (AI SDK packages require the
  `aisdk:` prefix) and `settings` instead of `options`. Replace
  `google-vertex-anthropic` with `google-vertex` in provider keys and model references.
- Compaction uses `keep.tokens` and `buffer`; replace `reserved` with `buffer`
  and remove `prune`.
- Permissions are ordered lists instead of nested dictionaries. Use `shell`
  instead of `bash`. User rules follow defaults, so the last matching rule wins:

  ```yaml
  ai_opencode_permissions:
    - { action: shell, resource: "poetry *", effect: allow }
    - { action: shell, resource: "git push *", effect: allow }
  ```

  Default credential-read and system-path denials remain in place. An explicit
  external-directory `ask` default preserves V1 approval behavior.
- Commands deploy to `~/.config/opencode/commands/`. Existing files in the old
  `command/` directory are left in place; V2 still discovers that directory.
- Move project instructions from `CLAUDE.md` to `AGENTS.md`.
- Metrics collection remains opt-in. Version `0.7.0` adds the
  permission-capture contract version 1; existing metrics data is retained.

For a Vertex-only setup:

```yaml
ai_model: "google-vertex/claude-opus-4-6@default"
ai_opencode_agent_explore_model: "anthropic/claude-sonnet-4-5"
ai_opencode_providers:
  google-vertex:
    settings:
      project: "{{ ai_gcp_project }}"
      location: "{{ ai_vertex_location }}"
ai_tasks:
  - { enabled: false, name: 'install_dependencies' }
  - { enabled: false, name: 'install_ollama' }
  - { enabled: false, name: 'configure_ollama' }
  - { enabled: true,  name: 'install_opencode' }
  - { enabled: true,  name: 'configure_opencode' }
  - { enabled: false, name: 'cleanup_opencode' }
  - { enabled: true,  name: 'install_openspec' }
  - { enabled: true,  name: 'install_speckit' }
```

### Trusted GitHub Organizations

The `checkout_pr`, `review_pr`, and `address_feedback` commands include a security guard that verifies the current
repository belongs to a trusted GitHub organization before interacting with remote PRs. Set
`ai_trusted_github_orgs` to your organization's GitHub login(s):

```yaml
ai_trusted_github_orgs:
  - "my-org"
  - "partner-org"
```

When the list is empty (default), the commands will always prompt for confirmation before
proceeding.

### Commands

Built-in commands (`.md` files in `files/commands/`) are **auto-discovered** and deployed
to `~/.config/opencode/commands/`. Adding or removing a command file from the role
requires no changes to task YAML -- it is picked up automatically.

**Disable specific built-in commands** by adding their name (without `.md`) to the blocklist:

```yaml
ai_opencode_commands_disabled:
  - checkout_pr       # skip deploying checkout_pr.md
```

**Deploy custom commands** from local paths (relative to the playbook or absolute):

```yaml
ai_opencode_commands_custom:
  - src: ../shared-commands/deploy_staging.md
  - src: /opt/team/audit.md
    name: security_audit.md    # optional: override deployed filename
```

The role will not touch command files it does not manage. If a custom command has the
same filename as a built-in, the custom version wins (custom deployment runs after
built-in deployment).

#### Workflow suggestions

`/workflow_next` inspects the current repository and prints the single most
logical next action. It is stateless and advisory: it does not execute the
suggestion. Checks run in priority order and stop at the first match:

1. **Uncommitted changes** -- suggest staging and committing, following
   `~/.config/opencode/commit.md` for the message format.
2. **Unpushed commits** -- suggest `git push`, or `git push -u origin <branch>`
   when the branch has no upstream.
3. **Squash opportunity** -- 3 or more commits ahead of the default branch that
   share a Conventional Commits type are flagged for an interactive rebase.
4. **Active spec-driven change with pending tasks** -- suggest continuing with
   `/opsx-apply` for OpenSpec, or the equivalent SpecKit workflow.
5. **Completed change not yet archived** -- suggest `/opsx-archive <name>`.
6. **Clean state** -- report that nothing needs attention and suggest starting
   new work (`/opsx-propose`, `/opsx-explore`) or reviewing a PR.

The command uses `git` and `openspec` output where present; it asks `gh` for the
default branch and falls back to `main`. Results are a point-in-time snapshot,
so run the command again after acting on a suggestion.

`checkout_pr`, `review_pr`, and `refresh_spec_frameworks` end with their own
context-aware `Next Steps` sections that point to the appropriate follow-up
command.

#### Portable PR workflows

`/review_pr [PR_NUMBER]` and `/address_feedback [PR_NUMBER]` are standalone GitHub
workflows maintained in this role. They require no project workflow framework,
plugins, custom agents, or todo tool. They discover project instructions,
specifications, conventions, and review-writing guidance when available.

- **Review:** immutable base/head snapshots, CI failure evidence, requirement and
  risk-focused file walkthroughs, per-criterion coverage, a CI/local verification
  matrix, attributed prior findings, and focused re-reviews. Snapshots retain
  draft/open/closed/merged status, GitHub's aggregate review decision, and paginated
  pending user/bot/team review requests. Optional GitHub reviews include an
  AI-assisted disclosure and validated inline locations. Confirmation uses the
  question tool with explicit Post/Edit/Cancel choices, never a required typed
  keyword; conversational confirmation is the fallback when the tool is unavailable.
- **Feedback:** complete unresolved threads, evidence-based assessment, explicit
  Accept/Modify/Reject/Ask triage, approved local fixes and commits, and separate
  confirmations for pushing, replies, and accepted-thread resolution.
- **Policy:** unavailable optional tools do not prevent starting useful work.
  A repository-mandated review/specification/test gate is still enforced at its actual
  boundary; the command preserves completed local work and reports what is blocked.
  Reports describe only the evidence, checks, and actions performed by these workflows.

`configure_opencode` also deploys `files/scripts/pr_workflow.py` to
`{{ ai_user_scripts_dir }}/pr_workflow.py` (default `~/bin/pr_workflow.py`), mode
`0750`. The commands look on PATH and then at that default path. Put a custom
`ai_user_scripts_dir` on PATH when overriding it. The helper requires **Python
3.10+**, **Git**, and authenticated **GitHub CLI (`gh`)**; it uses only Python's
standard library on Unix-like hosts. It never modifies Git or GitHub: it fetches
snapshots, saves journals, and prepares JSON payloads. The agent performs any
authorized mutations separately. Native OpenCode permissions still apply.

Private snapshots, diffs, reports, and action receipts live outside projects:

```text
${XDG_STATE_HOME:-~/.local/state}/opencode/pr-workflows/<host>/<repository-id>/pr-<number>/
```

Managed state directories use `0700`, files use `0600`, and writes are atomic.
Journals have revision checks to detect concurrent updates. Changed PR heads or
threads require reassessment; saved progress never restores mutation consent.
Stable comment markers allow reconciliation after an interrupted POST. This is
not an exactly-once GitHub transaction: after ambiguous failures the command must
refresh and reconcile, never blindly retry. No project workflow directory or
`.gitignore` change is required. State contains PR content; remove it when no
longer needed according to your retention policy.

Existing `~/.config/opencode/command/address-feedback.md` is intentionally left
untouched; use the new **underscore** command `/address_feedback`. Compare and
back up old customizations before manually retiring the legacy command. Also
check for legacy `command/review_pr.md` definitions before using the upgraded
`commands/review_pr.md`, to avoid conflicting same-name definitions. Project-local
commands with the same name override global commands; differently named project
commands are unaffected. OpenCode reloads commands automatically.

Validation (no GitHub mutations):

```bash
make test-pr-workflows  # offline unittest suite, fake GitHub inputs
make test-ansible      # deploy into isolated temporary homes with a fake OpenCode
make lint              # YAML lint and Ansible syntax check
```

#### Session retrospective

`/session_retro [--days N] [--project NAME] [--detail LEVEL]` measures session
friction and proposes configuration changes. It is local, read-only, and
advisory; it never grants a permission or edits a repository. The command needs
no project workflow framework and works from any directory.

`configure_opencode` also deploys `files/scripts/session_insights.py` to
`{{ ai_user_scripts_dir }}/session_insights.py` (default
`~/bin/session_insights.py`), mode `0750`, independent of
`ai_opencode_commands_disabled`. The helper requires **Python 3.10+** and uses
only the standard library and no network access. It opens the OpenCode and
`opencode-metrics` SQLite databases read-only (`mode=ro`) and supports both the
legacy `message`/`part` tables and the V2 `session_message`/`session_part`
tables. A missing source is reported and the remaining sources still produce a
scorecard.

The scorecard covers five classes:

1. **Permission friction** -- prompts, waits, saved grants, and repeated asks.
2. **Confirmation stalls** -- `question` calls and their wait distribution.
3. **Subagent and tool latency** -- `task` and tool durations, excluding
   sessions over 8 hours and spans that cross an idle event.
4. **Token and context waste** -- duplicate reads, repeated commands,
   compactions, and tokens per turn.
5. **Permission-policy drift** -- persisted grants that are broad or unusable.

Findings need at least 10 events across 3 sessions over 7 observed days to be
proposable. Confidence is high at 30+ events, medium at 10-29, and low
otherwise; low-confidence findings are reported but never proposed. When
permission capture is unavailable, prompt counts come from session-level metrics
and are labelled with reduced confidence.

**Privacy levels:**

| Level | What is emitted |
|---|---|
| `aggregate` (default) | counts, rates, durations, normalized classes only |
| `patterns` | adds canonical command heads such as `git push` and `make test` |
| `snippets` | requires `--allow-content`; adds bounded, redacted samples |

The helper never emits prompts, message text, file contents, absolute paths,
URLs, or command arguments at the default level. Secrets, tokens, headers,
private keys, and long encoded values are redacted at every level, including
`snippets`. Reports are written under
`${XDG_STATE_HOME:-~/.local/state}/opencode/retro/reports/` with `0700`
directories and `0600` files.

**Proposal targets:**

| Target | Meaning |
|---|---|
| `role` | a generic, safe default shipped by this role |
| `playbook` | an environment-specific override in the personal playbook |
| `repo` | a concrete `AGENTS.md`, test, Make target, or workflow change |
| `plugin` | a capture or data-quality change in `opencode-metrics` |

Every proposal shows its evidence, expected effect, risk, and a concrete diff or
snippet. Creating an OpenSpec change requires explicit approval and happens only
in the selected repository.

**Intervention ledger:** accepted changes can be recorded in
`${XDG_STATE_HOME:-~/.local/state}/opencode/retro/interventions.json` with a
baseline window, target metric, expected direction, and review date. The ledger
stores no consent and no raw session content. `/session_retro --verify --id
<id>` compares the current window with the baseline and recommends `keep`,
`revert`, or `extend`; when the follow-up window has too few sessions it reports
`insufficient-data` rather than claiming success or failure.

`/workflow_next` adds a `/session_retro --days 30` suggestion to its clean-state
output when no report exists or the newest report is older than 30 days. This is
advisory and does not change the command's priority ladder.

Permission capture is implemented by `@mburghardt/opencode-metrics` **0.7.0+**
through the `permission-capture` contract version 1 (`permission_contract`,
`permission_events`, and `v_permission_friction`). The role pins `0.7.0` by
default, and the helper's minimum supported contract version is **1**. The
helper tolerates an absent or older contract and falls back to session-level
metrics. Permission events are ephemeral and cannot be backfilled; history
starts when capture is enabled. The plugin backfills project, agent, and model
metadata when the session row is persisted after a prompt.

**Hardened permission rules:** implicit `gh api` writes using `-f`, `-F`,
`--field`, `--raw-field`, or `--input` now ask, as do the positioned forms after
the API path. `git config` allows only read-only forms (`--get*`, `--list*`,
`-l*`, `--show-*`); every other `git config` invocation asks, so hooks and
signing configuration cannot change without review. These rules follow the broad
`gh *` and read-only `git config` allow rules because the last matching rule
wins. Commit-hook bypasses (`--no-verify`, short `-n`, and `core.hooksPath`
overrides) are denied after the git write ask rules so they cannot be approved
into execution.

Validation:

```bash
make test-session-insights  # offline helper suite with synthetic databases
make test-ansible           # deploy and verify command, helper, and rule order
```

### Skills

Built-in skills (subdirectories in `files/skills/`) are auto-discovered and deployed
in the same way as commands. The role ships with no built-in skills initially, but the
infrastructure is ready.

By default, skills are deployed to the **agent-neutral** directory `~/.agents/skills/`.
OpenCode natively discovers skills from this path, and it is also compatible with
Claude Code and other agents that follow the `.agents/` convention. To deploy to
the OpenCode-specific directory instead, set:

```yaml
ai_skills_target: opencode    # deploys to ~/.config/opencode/skills/
```

Both directories are always created by the role regardless of the `ai_skills_target` setting.

**Disable specific built-in skills** or **deploy custom skills** the same way as commands:

```yaml
ai_opencode_skills_disabled:
  - some-built-in-skill

ai_opencode_skills_custom:
  - src: ../shared-skills/deploy-workflow
  - src: /opt/team/review-skill
    name: team-review          # optional: override deployed directory name
```

### Migrating to 0.6.0 (Cursor removed)

Cursor IDE installation is no longer part of this role. The `install_cursor`
task moved to the dedicated
[ansible-role-cursor](https://github.com/marcusburghardt/ansible-role-cursor),
which follows the same pattern as the VSCode-specific role.

Upgrading this role does not remove an existing Cursor installation, but a
playbook that lists `install_cursor` in `ai_tasks` will fail. Migrate by adding
the dedicated role and renaming the variables:

| Old (`ansible-role-ai`) | New (`ansible-role-cursor`) |
|-------------------------|-----------------------------|
| `ai_cursor_version` | `cursor_version` |
| `ai_cursor_install_method` | `cursor_install_method` |
| `ai_cursor_appimage_dir` | `cursor_appimage_dir` |
| `{ enabled: true, name: 'install_cursor' }` | `ansible-role-cursor` in `roles` |

### Metrics Visualization

The `configure_grafana_metrics` task deploys a helper script and Grafana provisioning files
for visualizing data from the [opencode-metrics](https://github.com/marcusburghardt/opencode-metrics)
plugin. It is **disabled by default** and must be explicitly enabled in `ai_tasks`.

**Prerequisites:**

- `podman` installed on the target host (the task does not install podman)
- The opencode-metrics plugin collecting data to `~/.local/share/opencode-metrics/metrics.db`

**Enable the task:**

```yaml
ai_tasks:
  # ... other tasks ...
  - { enabled: true, name: 'configure_grafana_metrics' }
```

After running the playbook, use the helper script to manage the Grafana container:

```bash
opencode-grafana start    # Start Grafana at http://localhost:3033
opencode-grafana stop     # Stop and remove the container (data preserved)
opencode-grafana status   # Check if the container is running
opencode-grafana logs     # Follow container logs
```

The container runs an ephemeral Grafana instance pre-configured with:

- A pinned Grafana image (`ai_grafana_metrics_image`) and a pinned
  [frser-sqlite-datasource](https://github.com/fr-ser/grafana-sqlite-datasource)
  version (`ai_grafana_metrics_sqlite_plugin_version`), so floating tags
  and plugin releases cannot change behavior silently
- A pre-built dashboard covering cost, sub-agent cost/time/speed, tokens, cache, classification, duration, and projects
- Anonymous admin access (no login required -- local-only, single-user tool)
- A named podman volume for persisting preferences and dashboard modifications across restarts

Port 3033 is used by default to avoid conflicts with other services on port 3000. Override
with `ai_grafana_metrics_port`.

The metrics directory (`ai_opencode_metrics_data_dir`) is bind-mounted read-write and is
created with mode `0775`. The metrics database uses SQLite WAL mode, and SQLite needs write
access to the directory to create or update the `-shm` shared-memory index even for read-only
connections. A read-only mount causes Grafana to fail every query with
`unable to open database file (14)`, which appears in the dashboard as "No data". The
datasource itself sets `queryOnly: true`, so Grafana still does not modify the database.

The launcher uses `--userns=keep-id:uid=472,gid=0` so Grafana-created SQLite WAL/SHM
files belong to the invoking host user. Without this mapping, rootless Podman creates
mode `0644` sidecars owned by a subordinate UID, preventing the host metrics collector
and backfill from writing (`attempt to write a readonly database`). The Grafana named
volume uses `:U` to migrate its ownership without discarding dashboards or settings;
host bind mounts are not recursively chowned.

### Cleanup

To remove specific commands or skills from the target host, enable the `cleanup_opencode`
task and provide names to remove:

```yaml
ai_tasks:
  # ... other tasks ...
  - { enabled: true, name: 'cleanup_opencode' }

ai_opencode_commands_cleanup:
  - old_command.md

ai_opencode_skills_cleanup:
  - deprecated-skill
```

The cleanup task is disabled by default and runs after `configure_opencode` in the
task order. It uses `state: absent`, so missing files are silently skipped.

### Commit and PR Standards

The role deploys two instruction files to `~/.config/opencode/`:

- `commit.md` — baseline commit standards
- `pr.md` — baseline pull request standards

`commit.md` establishes:

- **Conventional Commits** message format, including the standard type set
- **Signed-off-by** trailer on all commits (via `git commit -s`)
- **Assisted-by** trailer on AI-assisted commits (identifying tool and model)
- **Signing safeguards**: use the configured signing mechanism without adding
  overrides or weakening key security, and report signing blockers instead of
  bypassing them

`pr.md` establishes:

- Conventional Commit PR titles, at or below 72 characters
- Required PR-template discovery and use
- A concise fallback body when no template exists

Both files are loaded in the OpenCode instructions chain, after nothing and
before repository-relative paths. They are a **floor**, not a replacement for
repository policy: a repository may add stricter rules, but silence does not
opt out of the baseline.

### Git Commit Hook

Commit-message enforcement is owned by `ansible-role-git`, not this role. The
Git role deploys `~/bin/commit_lint.py` and can install a `commit-msg` hook in
new and managed repositories. See its `git_hooks_*` variables.

This role keeps only the written policy and the PR workflow validator:

```bash
python3 ~/bin/commit_lint.py --file .git/COMMIT_EDITMSG
python3 ~/bin/pr_workflow.py validate-pr-title --title "feat: add cache"
```

### Agent Operating Rules

The role also deploys `agent-operating-rules.md` to `~/.config/opencode/`. It sets
session-level guardrails that are independent of any repository:

- **Context budget**: continue authorized work without token/turn-count restart
  thresholds, use automatic compaction when available, and save recovery
  checkpoints without interrupting progress. Request a fresh session only when
  an observed context limitation prevents reliable continuation and compaction
  cannot resolve it; explain the limitation and preserve a resumable handoff.
- **Shell hygiene**: always set an explicit `timeout` (120s default, 600s max), and
  never use `--watch`, `tail -f`, `sleep` polling, or interactive commands.
- **Delegation**: one bounded unit of work per subagent call; ask for conclusions
  and file references rather than transcripts.
- **Autonomy contract**: continue authorized, reversible, in-scope work without
  asking; stop only for irreversible actions, remote mutations, spending, scope
  ambiguity, credentials, or an unavailable mandatory gate. Do not end a turn
  with a rhetorical confirmation, and batch independent decisions into one
  question with options.
- **Deliverables and scope**: establish the smallest requested deliverable
  before expanding implementation, and keep preparation or inspection separate
  from production adoption or execution. Partial results are acceptable only
  with explicit limitations.
- **External integrations**: validate a representative end-to-end path before
  building extensively, prefer documented read-only operations, and investigate
  lower-privilege access before requesting broader permissions.
- **Validation**: run focused tests while iterating and the required full suite
  at delivery boundaries; track which revision a result covers and report what
  was and was not validated.
- **Failure diagnosis**: inspect agent-added flags, wrappers, and environment
  overrides before blaming credentials or user configuration, and do not ask
  the user to repeat an intervention without new evidence.

The file is loaded after `coding-standards.md`, so repository-level rules still win
on conflicts. Override `ai_opencode_instructions` to reorder or remove it.

Dependencies
------------

None.

Example Playbook
----------------

**Minimal (all defaults):**

```yaml
---
- hosts: my_linux
  roles:
    - ansible-role-ai
```

**With system dependencies enabled (fresh machine):**

```yaml
---
- hosts: my_linux
  vars:
    ai_tasks:
      - { enabled: true,  name: 'install_dependencies' }
      - { enabled: true,  name: 'install_ollama' }
      - { enabled: true,  name: 'configure_ollama' }
      - { enabled: true,  name: 'install_opencode' }
      - { enabled: true,  name: 'configure_opencode' }
      - { enabled: false, name: 'cleanup_opencode' }
      - { enabled: true,  name: 'install_openspec' }
      - { enabled: true,  name: 'install_speckit' }
  roles:
    - ansible-role-ai
```

**With Vertex AI as primary provider (paid setup):**

```yaml
---
- hosts: my_linux
  vars:
    ai_model: "google-vertex/claude-opus-4-6@default"
    ai_opencode_agent_explore_model: "anthropic/claude-sonnet-4-5"
    ai_gcp_project: "my-gcp-project"
    ai_vertex_location: "us-east5"
  roles:
    - ansible-role-ai
```

**With larger Ollama models for beefy GPU:**

```yaml
---
- hosts: my_linux
  vars:
    ai_ollama_models:
      - { enabled: true, name: 'qwen3:8b' }
      - { enabled: true, name: 'qwen3:32b' }
    ai_opencode_ollama_models:
      qwen3:8b:
        name: "Qwen 3 8B (local)"
      qwen3:32b:
        name: "Qwen 3 32B (local)"
    ai_model: "ollama/qwen3:32b"
    ai_opencode_agent_explore_model: "ollama/qwen3:8b"
    ai_ollama_service_enabled: true
  roles:
    - ansible-role-ai
```

**With pinned versions:**

```yaml
---
- hosts: my_linux
  vars:
    ai_opencode_version: "2.0.0"
    ai_openspec_version: "1.0.0"
    ai_speckit_version: "v0.4.4"
  roles:
    - ansible-role-ai
```

**With selective tasks (OpenCode only, no SpecKit, no Ollama):**

```yaml
---
- hosts: my_linux
  vars:
    ai_tasks:
      - { enabled: false, name: 'install_dependencies' }
      - { enabled: false, name: 'install_ollama' }
      - { enabled: false, name: 'configure_ollama' }
      - { enabled: true,  name: 'install_opencode' }
      - { enabled: true,  name: 'configure_opencode' }
      - { enabled: false, name: 'cleanup_opencode' }
      - { enabled: true,  name: 'install_openspec' }
      - { enabled: false, name: 'install_speckit' }
  roles:
    - ansible-role-ai
```

**With custom commands and disabled built-ins:**

```yaml
---
- hosts: my_linux
  vars:
    ai_opencode_commands_disabled:
      - checkout_pr
    ai_opencode_commands_custom:
      - src: shared-commands/deploy_staging.md
      - src: shared-commands/run_migrations.md
        name: migrate.md
    ai_opencode_skills_custom:
      - src: shared-skills/deploy-workflow
  roles:
    - ansible-role-ai
```

Release Process
---------------

This role uses [release-please](https://github.com/googleapis/release-please) for
automated versioning based on
[Conventional Commits](https://www.conventionalcommits.org/).

**How it works:**

1. Push commits to `main` using conventional prefixes (`feat:`, `fix:`, `chore:`, etc.)
2. Release-please opens a PR with a version bump and changelog update
3. Review and merge the PR to create a git tag and GitHub Release
4. Ansible Galaxy imports the role automatically on each release

**Version bumps:**

| Commit prefix | Example | Version bump |
|---------------|---------|--------------|
| `fix:` | `fix: correct model pull check` | Patch (`0.1.0` → `0.1.1`) |
| `feat:` | `feat: add new provider` | Patch (`0.1.x` → `0.1.x+1`) |
| `BREAKING CHANGE` | footer in commit body | Minor (`0.1.x` → `0.2.0`) |

> **Note:** While the version is below `1.0.0`, breaking changes bump minor and features
> bump patch. After `1.0.0`, standard semver applies (breaking = major, feat = minor,
> fix = patch).

**Installing a specific version:**

```bash
ansible-galaxy role install marcusburghardt.ai,v0.1.0
```

License
-------

Apache-2.0

Author Information
------------------

Marcus Burghardt
- [https://github.com/marcusburghardt](https://github.com/marcusburghardt)
- [https://www.linkedin.com/in/marcusburghardt](https://www.linkedin.com/in/marcusburghardt)
