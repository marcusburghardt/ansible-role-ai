# Changelog

## Unreleased

### Features

* Enrich portable PR reviews with lifecycle/reviewer-request snapshots, risk-focused analysis, criterion and CI/local coverage tables, attribution of prior findings, and automatic AI-assisted disclosure. Preserve question-tool posting confirmation without typed keywords.
* Add standalone `/address_feedback` and upgrade `/review_pr` with immutable PR snapshots, evidence-based assessment, human mutation gates, and private resumable journals. Both workflows use an Ansible-managed Python helper and discover project standards without requiring a project workflow framework; repository-required gates remain enforced at their applicable boundaries.
* Add `ai_enmaas_key_file` to load `ENMAAS_KEY` from a protected target-host file at launcher runtime, with argument forwarding for `skynet --standalone`.
* Read EnMaaS API keys through OpenCode `{file:...}` provider substitution, so the shared background service authenticates without exported environment variables.
* Restart the shared OpenCode service after installation or configuration changes (`ai_opencode_restart_service`), passing `ai_opencode_server_env` so command security checks keep working. A stopped service stays stopped.
* Verify the `opencode` launcher after installation, remove dangling symlinks left by earlier installs, and recreate `opencode` from the `opencode2` alias when needed. `@opencode/cli` publishes both names for the same executable.
* Accept common read-only agent utilities in the default permission list (`base64`, `comm`, `command -v`, `uniq`, `buf lint*`, `git worktree`), and document agent execution and commit-type rules (exit-status capture, assignment-prefix avoidance, `TZ=UTC` parity, and repository-enforced type lists).

### Bug Fixes

* Avoid forced session restarts at token/turn-count thresholds. Prefer automatic compaction and nonblocking recovery checkpoints, requiring an observed context limitation before requesting a fresh session.

### Breaking Changes

* Migrate to OpenCode V2 (`@opencode/cli`), removing the V1 npm package before installation.
* Generate native V2 configuration keys and provider settings; use `google-vertex` in model references.
* Remove `ai_small_model`, `ai_opencode_options`, and `ai_opencode_disabled_providers`; all agent models default to `ai_model`.
* Change permission overrides to ordered `{action, resource, effect}` lists with `shell` actions and last-match precedence. Preserve existing rules and external-directory approvals.
* Use compaction `keep.tokens` and `buffer`, deploy commands to `commands/`, and remove `CLAUDE.md` from default instructions.
* Disable the metrics plugin by default pending its V2 API migration; retain local development infrastructure and metrics data.

## [0.9.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.8.1...v0.9.0) (2026-12-27)


### Features

* **agents:** add delivery and signing guardrails ([10539df](https://github.com/marcusburghardt/ansible-role-ai/commit/10539dfb47905b2c073340dedbbc8d7ae02cd3f0))
* **ai:** deny OpenCode commit-hook bypasses ([3efbc6b](https://github.com/marcusburghardt/ansible-role-ai/commit/3efbc6bce2483eac316b60e6be576f36186c90c3))


### Miscellaneous

* **deps:** Bump googleapis/release-please-action from 5.0.0 to 5.0.4 ([e469b1d](https://github.com/marcusburghardt/ansible-role-ai/commit/e469b1d57d5976b38e6533c00dfdc124557e559d))
* **deps:** Bump googleapis/release-please-action from 5.0.0 to 5.0.4 ([6159667](https://github.com/marcusburghardt/ansible-role-ai/commit/61596670795bcbdaf289e4a557d06dd02ae8053c))
* **openspec:** archive agent-delivery-guardrails ([36fddc2](https://github.com/marcusburghardt/ansible-role-ai/commit/36fddc2a82b9198868e9709f3d1bdde96db207c9))


### Documentation

* **openspec:** scope release out of delivery guardrails ([8e05347](https://github.com/marcusburghardt/ansible-role-ai/commit/8e05347416b1111a723c65b0b63b341baf840b05))

## [0.8.1](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.8.0...v0.8.1) (2026-12-01)


### Bug Fixes

* **agents:** avoid forced session restarts ([a7b495e](https://github.com/marcusburghardt/ansible-role-ai/commit/a7b495e74d4642012b443a7358289f36340ba217))

## [0.8.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.7.0...v0.8.0) (2026-11-27)


### Features

* add session retrospective loop ([287aac1](https://github.com/marcusburghardt/ansible-role-ai/commit/287aac1446e89135d6fca5ac84588673dc0ab23d))
* **opencode:** add MCP server configuration variable ([db10d35](https://github.com/marcusburghardt/ansible-role-ai/commit/db10d35dc7d76cb207096b6f94c53974c7266f26))
* **openspec:** propose session retrospective loop ([448fead](https://github.com/marcusburghardt/ansible-role-ai/commit/448fead8effc21fa80be7668576099764046f920))


### Miscellaneous

* **openspec:** archive add-mcp-server-config ([7e140cd](https://github.com/marcusburghardt/ansible-role-ai/commit/7e140cdccf54a39c862d67dd4daa8299d661db31))
* **openspec:** record confirmation intervention ([01b9177](https://github.com/marcusburghardt/ansible-role-ai/commit/01b9177d81b32e6a19980718b76b56a0da9618e3))
* **openspec:** record upstream repository proposal ([8bd3434](https://github.com/marcusburghardt/ansible-role-ai/commit/8bd3434bd629f926ffeff8d57f59eede10546440))


### Documentation

* document workflow_next command ([2200769](https://github.com/marcusburghardt/ansible-role-ai/commit/22007696d9f993452e406dc69d537c7cc0e94e5e))
* **openspec:** propose MCP server configuration support ([8d378c4](https://github.com/marcusburghardt/ansible-role-ai/commit/8d378c435a7d1269f4a86c05c6edce965a45c236))

## [0.7.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.6.0...v0.7.0) (2026-11-26)


### Features

* **permissions:** accept read-only agent utilities ([fd1979a](https://github.com/marcusburghardt/ansible-role-ai/commit/fd1979a45db96e80bdd8932686594dacfda583e8))
* **standards:** enforce commit and PR policy ([575095b](https://github.com/marcusburghardt/ansible-role-ai/commit/575095b7aed9d139146038b4341cb4e7aeb03292))


### Bug Fixes

* **openspec:** restore valid structure in archived main specs ([34ad849](https://github.com/marcusburghardt/ansible-role-ai/commit/34ad849881459e73b9f5b4459edfff6310cffe64))
* **openspec:** split over-length requirements for strict validation ([d8f6b7b](https://github.com/marcusburghardt/ansible-role-ai/commit/d8f6b7b93ef423645043952e4ffa50428c7e5ed0))


### Miscellaneous

* **openspec:** archive commit-pr-standards change ([dfb30f9](https://github.com/marcusburghardt/ansible-role-ai/commit/dfb30f95f5ebd592c47788c64032db2c346bba03))


### Documentation

* document commit and PR enforcement ([44ebcf5](https://github.com/marcusburghardt/ansible-role-ai/commit/44ebcf569811c357484a1db7d3b69f53b2ce474c))

## [0.6.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.5.0...v0.6.0) (2026-11-11)


### ⚠ BREAKING CHANGES

* **cursor:** the install_cursor task no longer exists. Consumers that list it in ai_tasks must install ansible-role-cursor and rename ai_cursor_version, ai_cursor_install_method, and ai_cursor_appimage_dir to cursor_version, cursor_install_method, and cursor_appimage_dir.

### Features

* add portable PR review workflows ([15effae](https://github.com/marcusburghardt/ansible-role-ai/commit/15effaea97bfc4019b79d86dd1a910e295c199ac))
* **cursor:** move Cursor IDE installation to its own role ([6a240cb](https://github.com/marcusburghardt/ansible-role-ai/commit/6a240cb57d381c00b97e48da7fe622ab3bd0b3fd))
* enrich portable PR review context ([e0fc673](https://github.com/marcusburghardt/ansible-role-ai/commit/e0fc673a61b5e77ec048f16d261c21baa92d3587))
* **grafana:** pin image and plugin versions ([32b5108](https://github.com/marcusburghardt/ansible-role-ai/commit/32b510819dc75d50ddba9aa56a544589d8c403ef))
* **review-pr:** add value summary and concrete example ([6a9454c](https://github.com/marcusburghardt/ansible-role-ai/commit/6a9454c43048382e645218154235af84ca4a4c51))


### Bug Fixes

* **grafana:** mount metrics dir writable for WAL ([60685a2](https://github.com/marcusburghardt/ansible-role-ai/commit/60685a254803af9197622e177a1fe75ba983f149))
* **grafana:** preserve SQLite sidecar ownership ([f52fc33](https://github.com/marcusburghardt/ansible-role-ai/commit/f52fc336d5a4237cc05f03ed184bd952a38ad10c))
* **opencode:** export metrics loader by default ([1f85e6e](https://github.com/marcusburghardt/ansible-role-ai/commit/1f85e6e749bbad91ebfa5a3f37bb7a6e3441596a))


### Miscellaneous

* **openspec:** archive remove-cursor-installation ([30b5a5a](https://github.com/marcusburghardt/ansible-role-ai/commit/30b5a5ad5f05a04077524bbc7031c3cc5bc14984))

## [0.5.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.4.0...v0.5.0) (2026-11-06)


### Features

* add agent operating rules instruction ([155d7b5](https://github.com/marcusburghardt/ansible-role-ai/commit/155d7b566ff0b75504199745b464a4fb745ae7a6))
* add sub-agent performance dashboard panels ([d1d6ff7](https://github.com/marcusburghardt/ansible-role-ai/commit/d1d6ff79a25777375f2ed9ea521d929432d24e32))


### Miscellaneous

* refine permissions based on history assessment ([81f124d](https://github.com/marcusburghardt/ansible-role-ai/commit/81f124dbf2d97a8321c56989e488c3cacfc2ef33))


### Documentation

* enforce commit message line length ([8c3d2bb](https://github.com/marcusburghardt/ansible-role-ai/commit/8c3d2bb9d91d3d62d1ade0f56beb588cd0db2667))

## [0.4.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.3.2...v0.4.0) (2026-10-30)


### ⚠ BREAKING CHANGES

* **opencode:** The configuration format, permission overrides, and provider variables follow the OpenCode V2 schema. ai_small_model, ai_opencode_options, and ai_opencode_disabled_providers are removed.

### Features

* make permission block variable-driven with configurable overrides ([86dd17d](https://github.com/marcusburghardt/ansible-role-ai/commit/86dd17d483367a21e8d75d9c50b6ab3810d47057))
* **opencode:** add vertex credentials file support ([4ecc631](https://github.com/marcusburghardt/ansible-role-ai/commit/4ecc631d9a19c10cc536aabc2b000bc3751f057f))
* **opencode:** migrate role to OpenCode V2 ([1eb2c20](https://github.com/marcusburghardt/ansible-role-ai/commit/1eb2c2032a572edefc850cb1d2d689a9e5cb2f33))


### Miscellaneous

* allow known lint commands by default ([c2ad84f](https://github.com/marcusburghardt/ansible-role-ai/commit/c2ad84f71ea0b53c9f2627c27fb697c60d9c7a37))
* **deps:** Bump actions/setup-python from 7.0.0 to 7.1.0 ([da92200](https://github.com/marcusburghardt/ansible-role-ai/commit/da92200db5c20d25a959d8d7aa7f91e9e19f6922))
* **deps:** Bump actions/setup-python from 7.0.0 to 7.1.0 ([b2d3729](https://github.com/marcusburghardt/ansible-role-ai/commit/b2d3729b38ea24443a8369e6bee742af6916b67b))
* include date command often used by agents ([501f198](https://github.com/marcusburghardt/ansible-role-ai/commit/501f198d450a7a1416872c5dad70536a057329d3))
* **openspec:** archive completed opencode changes ([3c9511f](https://github.com/marcusburghardt/ansible-role-ai/commit/3c9511f8b568f1f88d5148a926f1126926679e9f))


### Documentation

* **openspec:** propose OpenCode V2 migration ([f006192](https://github.com/marcusburghardt/ansible-role-ai/commit/f0061922f849e44604676b93f78b76085faeb1a4))

## [0.3.2](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.3.1...v0.3.2) (2026-10-05)


### Bug Fixes

* correct weekly cost query off-by-one on Mondays ([7b8a19f](https://github.com/marcusburghardt/ansible-role-ai/commit/7b8a19f085247b3df03a3a4fd7dad7aa0b0d6a7f))
* normalize unknown project name in Top Sessions panel ([df65d43](https://github.com/marcusburghardt/ansible-role-ai/commit/df65d4335f36a8d24c743ca152f4feda94b7553c))
* remove tracked symlink from .ansible/roles/ ([6fc8f50](https://github.com/marcusburghardt/ansible-role-ai/commit/6fc8f504e362b7f7d2f96c46c0bee67d7672532a))

## [0.3.1](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.3.0...v0.3.1) (2026-09-22)


### Bug Fixes

* enable release-please auto-tagging and inline Galaxy publish ([9581570](https://github.com/marcusburghardt/ansible-role-ai/commit/95815702651865620fd8a5296c49c4188ed2d08e))
* filter 'unknown' project names from dashboard panels ([1c2dbd8](https://github.com/marcusburghardt/ansible-role-ai/commit/1c2dbd889076ef8eee88da26c627a58f33c2af3f))
* metrics plugin loader missing named export ([66b5bd8](https://github.com/marcusburghardt/ansible-role-ai/commit/66b5bd8c7bf08649f64b1c8d71f218d53fb54ede))


### Miscellaneous

* **main:** release 0.3.0 ([c801a32](https://github.com/marcusburghardt/ansible-role-ai/commit/c801a32f132676871e3db9de9ccdfe19f586ae9b))

## [0.3.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.2.0...v0.3.0) (2026-09-18)


### ⚠ BREAKING CHANGES

* ai_grafana_metrics_data_dir renamed to ai_opencode_metrics_data_dir. Playbooks referencing the old variable name must be updated.

### Features

* add local install mode for opencode-metrics plugin ([5ad71a6](https://github.com/marcusburghardt/ansible-role-ai/commit/5ad71a6df261f3ecd50c156a0608698049585fb7))
* add openspec change for default metrics plugin ([9ab606f](https://github.com/marcusburghardt/ansible-role-ai/commit/9ab606fa0ba1b27d694474984cbfcfe44ac67893))
* restructure dashboard with sub-agent analytics and question-based rows ([6f3f4c2](https://github.com/marcusburghardt/ansible-role-ai/commit/6f3f4c239ba7980881ab453b7a4c77a27a72985a))
* restructure dashboard with sub-agent analytics and question-based rows ([3144b28](https://github.com/marcusburghardt/ansible-role-ai/commit/3144b281613d3d24cc7273fdb844041873011137))
* ship opencode-metrics plugin as default with optional config ([366f353](https://github.com/marcusburghardt/ansible-role-ai/commit/366f353c9bf9fab73df14b9fe23eddf40112b34f))


### Miscellaneous

* archive default-metrics-plugin change and sync specs ([fd3b272](https://github.com/marcusburghardt/ansible-role-ai/commit/fd3b27209a4402f1e7d06bd9cf89f9b3d6a8052f))
* bump opencode-metrics default version to 0.3.0 ([e91f6f7](https://github.com/marcusburghardt/ansible-role-ai/commit/e91f6f74bb9b0921f5207777738d9c3540af2e7a))
* **main:** release 0.2.0 ([dc98b4d](https://github.com/marcusburghardt/ansible-role-ai/commit/dc98b4d8747c41ceb691cabd4280fbe881b8d7e8))


### Documentation

* add openspec proposal for metrics local install mode ([03d69a6](https://github.com/marcusburghardt/ansible-role-ai/commit/03d69a611f1db5cf891ea0f02b49158d91f4b462))
* archive metrics-local-install-mode and sync specs ([76abc0b](https://github.com/marcusburghardt/ansible-role-ai/commit/76abc0bc25f58854bb5d9850dc2ee4af2fb68c33))

## [0.2.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.1.1...v0.2.0) (2026-09-16)


### Features

* add agent model routing, plugin support, and data-driven compaction ([4e34a33](https://github.com/marcusburghardt/ansible-role-ai/commit/4e34a33db078c72082b7a494d329b85d585c1d88))
* add configure_grafana_metrics task for metrics visualization ([808dd79](https://github.com/marcusburghardt/ansible-role-ai/commit/808dd79b8e9d46a91797f82011314ef83ce4730e))
* add PR & Issue Analytics row to Grafana dashboard ([c849f19](https://github.com/marcusburghardt/ansible-role-ai/commit/c849f19147ba6feff17274663325f1a149cbea0d))
* add PR template instruction file for OpenCode ([f07271b](https://github.com/marcusburghardt/ansible-role-ai/commit/f07271b84a9922a337dd9dc1a2b23a48bbf5e714))
* introduce options section for opencode.json template ([9a817fe](https://github.com/marcusburghardt/ansible-role-ai/commit/9a817fe328ebc605ba479cd62dbf619cbd4f0e23))
* overhaul Grafana metrics dashboard with ~30 panels and budget thresholds ([7731e2c](https://github.com/marcusburghardt/ansible-role-ai/commit/7731e2cbb462086c30647a61fa18d76884a60a9e))


### Miscellaneous

* allow minor version bumps for feat commits pre-1.0 ([75ab0e5](https://github.com/marcusburghardt/ansible-role-ai/commit/75ab0e5c09f28cd7770ce24ce8031a9353231057))
* archive 7 completed changes and sync delta specs ([e3f7ac6](https://github.com/marcusburghardt/ansible-role-ai/commit/e3f7ac66508502b27b6873ea6a6a0bbcc49509fc))
* archive dashboard-pr-analytics (16/16 tasks complete) ([899154f](https://github.com/marcusburghardt/ansible-role-ai/commit/899154f83b10a84499a53a82c155733a7cfddaec))
* **deps:** Bump actions/checkout from 6.0.2 to 6.0.3 ([33f1836](https://github.com/marcusburghardt/ansible-role-ai/commit/33f1836e42f66b8d086a8b7077c6ac294e849e67))
* **deps:** Bump actions/checkout from 6.0.2 to 6.0.3 ([b21cdd0](https://github.com/marcusburghardt/ansible-role-ai/commit/b21cdd0184d70274852735025ba1d2fb34c3785c))
* **deps:** Bump actions/checkout from 6.0.3 to 7.0.1 ([6077f0d](https://github.com/marcusburghardt/ansible-role-ai/commit/6077f0d6f49d25abd87061ef4e6a5879141b567a))
* **deps:** Bump actions/checkout from 6.0.3 to 7.0.1 ([9594a77](https://github.com/marcusburghardt/ansible-role-ai/commit/9594a77fca4c9a6d3bc67e54c3ae609f809398e0))
* **deps:** Bump actions/setup-python from 6.2.0 to 7.0.0 ([72be8f3](https://github.com/marcusburghardt/ansible-role-ai/commit/72be8f3f2776dfb966b6635b29a2cbcecca7f06c))
* **deps:** Bump actions/setup-python from 6.2.0 to 7.0.0 ([74d8da8](https://github.com/marcusburghardt/ansible-role-ai/commit/74d8da8f68d0deb81cec6287c32c3079f9ee8118))
* **deps:** Bump googleapis/release-please-action from 4.4.1 to 5.0.0 ([17e8993](https://github.com/marcusburghardt/ansible-role-ai/commit/17e89937f5336db0b4a49bfe9ba50ba8505635ca))
* **deps:** Bump googleapis/release-please-action from 4.4.1 to 5.0.0 ([8a52393](https://github.com/marcusburghardt/ansible-role-ai/commit/8a523935d043603095942222c846bb203c560d96))
* unbound-force as trusted org in github ([6ce2f64](https://github.com/marcusburghardt/ansible-role-ai/commit/6ce2f64d9d05bafad73ab6473219282a8bfdfc68))


### Documentation

* add openspec change artifacts for dashboard-pr-analytics ([87688bf](https://github.com/marcusburghardt/ansible-role-ai/commit/87688bfe51e5636a130d0f86b71beb91595044bb))
* add openspec change artifacts for dashboard-visual-overhaul ([ff500a5](https://github.com/marcusburghardt/ansible-role-ai/commit/ff500a54fee39766613dbf85e439b8017a0ccbfe))
* spec for grafana dashboard used for metrics ([e820c92](https://github.com/marcusburghardt/ansible-role-ai/commit/e820c92f4d3d2ca012bc77eda12930127f8c8979))

## [0.1.1](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.1.0...v0.1.1) (2026-04-17)


### Features

* add declarative model removal via 'removed' flag in ai_ollama_models ([db772d3](https://github.com/marcusburghardt/ansible-role-ai/commit/db772d3624efba575e008d6f095b16bab3938e45))


### Bug Fixes

* allow ollama_t to exec its own binary for model runners ([b7dcc2c](https://github.com/marcusburghardt/ansible-role-ai/commit/b7dcc2c7d362c6e4c203ce8bd8bb46ab8a631519))


### Documentation

* add release process documentation to README ([06d11b7](https://github.com/marcusburghardt/ansible-role-ai/commit/06d11b7615bd92a7d8d681d39785d3c71e51cf26))

## [0.2.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.1.0...v0.2.0) (2026-04-16)


### ⚠ BREAKING CHANGES

* ai_model and ai_small_model now default to ollama/qwen3:8b. The provider block in opencode.json is now rendered from ai_opencode_providers instead of being hardcoded. See README migration section for details.

### Features

* add Ollama support with data-driven provider configuration ([455f1f6](https://github.com/marcusburghardt/ansible-role-ai/commit/455f1f66bb9a9d736390276f55b4e4e42fcb552d))
* add optional Cursor IDE installation task with multi-format support ([cdb1b31](https://github.com/marcusburghardt/ansible-role-ai/commit/cdb1b3103e75e4310763d7bd47b91f13af5e6889))
* add optional SELinux confined policy for Ollama ([91edb29](https://github.com/marcusburghardt/ansible-role-ai/commit/91edb29ac5c90f20e2f2e05e20f0200c2f0e4465))
* add release-please workflow and gate Galaxy on releases ([3690167](https://github.com/marcusburghardt/ansible-role-ai/commit/36901670042ecafc31b54cc88b23b5f4475e5d7c))
* add security remediation command for GitHub alert triage and fix ([501a20a](https://github.com/marcusburghardt/ansible-role-ai/commit/501a20a9ce97e53e3bd9d2704a5e8758f6fd02c3))
* add workflow_next command and Next Steps to existing commands ([8d0c1f2](https://github.com/marcusburghardt/ansible-role-ai/commit/8d0c1f2f5386819a0e7289f00ff90a2cdc953758))
* auto-discover commands/skills with blocklist and custom source support ([28d0d45](https://github.com/marcusburghardt/ansible-role-ai/commit/28d0d45d8c5e091e4fc17e53b5aeba1529503993))
* deploy global coding standards as baseline OpenCode instruction file ([7e8994e](https://github.com/marcusburghardt/ansible-role-ai/commit/7e8994e5f7ccfe6a9bcbccb01afd9e86a6bfc07f))
* implement ansible-role-ai for AI developer tools management ([5be65a2](https://github.com/marcusburghardt/ansible-role-ai/commit/5be65a24f4ca24e65a53aefb093d8b5b8bd9061c))
* prefer native package manager for Ollama installation ([f1681e9](https://github.com/marcusburghardt/ansible-role-ai/commit/f1681e9d4894b608e3ab637212843a8a6b8121ae))


### Bug Fixes

* deploy systemd unit and ensure server responds for package installs ([b29729c](https://github.com/marcusburghardt/ansible-role-ai/commit/b29729c419f5ca900854a521a5f72142b82fd2e3))
* keep version in 0.x by enabling pre-major bump guards ([c8a227d](https://github.com/marcusburghardt/ansible-role-ai/commit/c8a227db77d6e8e11de8c37973850f4a8d6f846c))
* reset manifest to 0.1.0 for correct initial release ([c63c245](https://github.com/marcusburghardt/ansible-role-ai/commit/c63c245f80c78fc15ccea03b1ac167cdf9ef2b30))
* use declared service state instead of runtime check for model pulls ([bdf9d51](https://github.com/marcusburghardt/ansible-role-ai/commit/bdf9d5188416018e49eecd2644d17ac38c1ab450))


### Miscellaneous

* allow yamllint in OpenCode permissions ([6e93170](https://github.com/marcusburghardt/ansible-role-ai/commit/6e9317000e2808550fdcd442d1e5f19d3e3efb72))
* archive completed changes and sync specs to main ([37b6614](https://github.com/marcusburghardt/ansible-role-ai/commit/37b6614bec9db532c8a0ccef381efa51b3fb89ab))
* archive global-coding-constitution and sync specs ([31f6e7f](https://github.com/marcusburghardt/ansible-role-ai/commit/31f6e7f9a3983ad4f490f9b8015524602aea99c8))
* **deps:** Bump actions/checkout from 4.2.2 to 6.0.2 ([9ee9dc3](https://github.com/marcusburghardt/ansible-role-ai/commit/9ee9dc3212bc2b4f2c3dccaec57fa6c78cd825a5))
* **deps:** Bump actions/checkout from 4.2.2 to 6.0.2 ([d2ad1a7](https://github.com/marcusburghardt/ansible-role-ai/commit/d2ad1a770fd9c94bf99cfe1de8c3b89329989660))
* **deps:** Bump actions/setup-python from 5.6.0 to 6.2.0 ([7aadde4](https://github.com/marcusburghardt/ansible-role-ai/commit/7aadde4da8df37008a4ebb1597831cfd3b6c508e))
* **deps:** Bump actions/setup-python from 5.6.0 to 6.2.0 ([7af6476](https://github.com/marcusburghardt/ansible-role-ai/commit/7af64763e3f5d602446a0d2ffc47f76a7fed8c9c))
* disable release-please PR labeling ([ef08e88](https://github.com/marcusburghardt/ansible-role-ai/commit/ef08e88d080e7e6e0341e4c90d4282d7b09eb666))
* include more common bash commands ([2df0e63](https://github.com/marcusburghardt/ansible-role-ai/commit/2df0e637750ef0886c9907b85034c0fe46a5cce5))
* include new common commands ([82eaa27](https://github.com/marcusburghardt/ansible-role-ai/commit/82eaa272117b66f823765eca391bed20af6c3ca8))
* **main:** release 0.1.0 ([2d5a28f](https://github.com/marcusburghardt/ansible-role-ai/commit/2d5a28f47145f34a3c9eec86dbef62cfa6b931f0))
* **main:** release 0.2.0 ([8af4317](https://github.com/marcusburghardt/ansible-role-ai/commit/8af4317d96a57194b3fd2368bf4aad328d08794a))

## [0.2.0](https://github.com/marcusburghardt/ansible-role-ai/compare/v0.1.0...v0.2.0) (2026-04-16)


### ⚠ BREAKING CHANGES

* ai_model and ai_small_model now default to ollama/qwen3:8b. The provider block in opencode.json is now rendered from ai_opencode_providers instead of being hardcoded. See README migration section for details.

### Features

* add Ollama support with data-driven provider configuration ([455f1f6](https://github.com/marcusburghardt/ansible-role-ai/commit/455f1f66bb9a9d736390276f55b4e4e42fcb552d))
* add optional Cursor IDE installation task with multi-format support ([cdb1b31](https://github.com/marcusburghardt/ansible-role-ai/commit/cdb1b3103e75e4310763d7bd47b91f13af5e6889))
* add optional SELinux confined policy for Ollama ([91edb29](https://github.com/marcusburghardt/ansible-role-ai/commit/91edb29ac5c90f20e2f2e05e20f0200c2f0e4465))
* add release-please workflow and gate Galaxy on releases ([3690167](https://github.com/marcusburghardt/ansible-role-ai/commit/36901670042ecafc31b54cc88b23b5f4475e5d7c))
* add security remediation command for GitHub alert triage and fix ([501a20a](https://github.com/marcusburghardt/ansible-role-ai/commit/501a20a9ce97e53e3bd9d2704a5e8758f6fd02c3))
* add workflow_next command and Next Steps to existing commands ([8d0c1f2](https://github.com/marcusburghardt/ansible-role-ai/commit/8d0c1f2f5386819a0e7289f00ff90a2cdc953758))
* auto-discover commands/skills with blocklist and custom source support ([28d0d45](https://github.com/marcusburghardt/ansible-role-ai/commit/28d0d45d8c5e091e4fc17e53b5aeba1529503993))
* deploy global coding standards as baseline OpenCode instruction file ([7e8994e](https://github.com/marcusburghardt/ansible-role-ai/commit/7e8994e5f7ccfe6a9bcbccb01afd9e86a6bfc07f))
* implement ansible-role-ai for AI developer tools management ([5be65a2](https://github.com/marcusburghardt/ansible-role-ai/commit/5be65a24f4ca24e65a53aefb093d8b5b8bd9061c))
* prefer native package manager for Ollama installation ([f1681e9](https://github.com/marcusburghardt/ansible-role-ai/commit/f1681e9d4894b608e3ab637212843a8a6b8121ae))


### Bug Fixes

* deploy systemd unit and ensure server responds for package installs ([b29729c](https://github.com/marcusburghardt/ansible-role-ai/commit/b29729c419f5ca900854a521a5f72142b82fd2e3))
* keep version in 0.x by enabling pre-major bump guards ([c8a227d](https://github.com/marcusburghardt/ansible-role-ai/commit/c8a227db77d6e8e11de8c37973850f4a8d6f846c))
* use declared service state instead of runtime check for model pulls ([bdf9d51](https://github.com/marcusburghardt/ansible-role-ai/commit/bdf9d5188416018e49eecd2644d17ac38c1ab450))


### Miscellaneous

* allow yamllint in OpenCode permissions ([6e93170](https://github.com/marcusburghardt/ansible-role-ai/commit/6e9317000e2808550fdcd442d1e5f19d3e3efb72))
* archive completed changes and sync specs to main ([37b6614](https://github.com/marcusburghardt/ansible-role-ai/commit/37b6614bec9db532c8a0ccef381efa51b3fb89ab))
* archive global-coding-constitution and sync specs ([31f6e7f](https://github.com/marcusburghardt/ansible-role-ai/commit/31f6e7f9a3983ad4f490f9b8015524602aea99c8))
* **deps:** Bump actions/checkout from 4.2.2 to 6.0.2 ([9ee9dc3](https://github.com/marcusburghardt/ansible-role-ai/commit/9ee9dc3212bc2b4f2c3dccaec57fa6c78cd825a5))
* **deps:** Bump actions/checkout from 4.2.2 to 6.0.2 ([d2ad1a7](https://github.com/marcusburghardt/ansible-role-ai/commit/d2ad1a770fd9c94bf99cfe1de8c3b89329989660))
* **deps:** Bump actions/setup-python from 5.6.0 to 6.2.0 ([7aadde4](https://github.com/marcusburghardt/ansible-role-ai/commit/7aadde4da8df37008a4ebb1597831cfd3b6c508e))
* **deps:** Bump actions/setup-python from 5.6.0 to 6.2.0 ([7af6476](https://github.com/marcusburghardt/ansible-role-ai/commit/7af64763e3f5d602446a0d2ffc47f76a7fed8c9c))
* disable release-please PR labeling ([ef08e88](https://github.com/marcusburghardt/ansible-role-ai/commit/ef08e88d080e7e6e0341e4c90d4282d7b09eb666))
* include more common bash commands ([2df0e63](https://github.com/marcusburghardt/ansible-role-ai/commit/2df0e637750ef0886c9907b85034c0fe46a5cce5))
* include new common commands ([82eaa27](https://github.com/marcusburghardt/ansible-role-ai/commit/82eaa272117b66f823765eca391bed20af6c3ca8))
