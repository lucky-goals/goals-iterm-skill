# Coding CLI Playbooks

Use this reference when launching, continuing, resuming, falling back, or normally exiting a Coding CLI in iTerm2 through `goals-iterm-mcp`. It maps user or host scenario rules (such as `<cli-or-alias> + <model> + <effort> + <permission/bypass>`) onto each CLI's actual flags, environment variables, session-persistence behavior, and clean-exit commands so user rules stay concise without repeating per-CLI startup boilerplate.

## 1. Scenario shorthand, shell wrappers, quoting, and fallbacks

1. **Translate shorthand per CLI family—never invent cross-CLI flags:** Host rules and user prompts commonly express scenario routing as `<cli-or-alias> + <model> + <effort> + <permission/bypass>` (plus optional fallback chains). Look up the target CLI family below instead of passing `--model`, `--effort`, or `--dangerously-skip-permissions` blindly to CLIs that do not accept them.
2. **Launch inside a login shell so aliases and wrappers resolve:** Always omit `command` on `create_window` / `create_tab` so `~/.zshrc` loads before launching the CLI. Shell aliases or provider wrappers (for example `ccds` or `ccgw` wrapping Claude Code with custom endpoints/models) then work natively. If an unfamiliar wrapper is requested, verify its CLI family read-only (`<alias> --help`, never printing secret environment variables or tokens) before constructing flags; `goals-iterm-mcp` process inspection will report the underlying executable (for example `"claude"`).
3. **Single-quote bracketed or parameterized model specs in `zsh`:** Square brackets in model specs (such as `'deepseek-flash[1m]'` or `'claude-opus-4-8[context=1m,effort=high]'`) trigger `zsh: no matches found` globbing failures when unquoted. Always single-quote them, and normalize human-readable shorthand (for example `sonnet 5.5` or `opus 5.5`) to a single quoted slug/alias supported by that CLI (checking `--list-models` / `--help` / `/model` read-only if needed) so spaces never split into unexpected prompt arguments.
4. **Apply permission / `bypass` flags only within active authorization:** Map `bypass` to a CLI's unattended/full-permission flags **only** when the user prompt or active host/project rules explicitly authorize `bypass`. Otherwise use workspace-scoped or interactive approval modes. Never paste API keys or credentials into terminal commands, decision files, registry state, or audit ledgers.
5. **Execute declared fallback chains (`fallback to ...` / `故障可降级为 ...`) cleanly:** Switch to a fallback CLI + model only after observing a concrete startup, authentication, quota/rate-limit, model-availability, or unrecoverable transport failure. Before starting the fallback CLI in the same pane, confirm the failed CLI has exited back to the shell, update `session_registry.py` with a generation advance (`cli`, cleared stale `chat_uuid`) per [session-lifecycle.md](session-lifecycle.md), and record both the failure evidence and fallback target in the audit ledger.

## 2. Quick comparison across supported Coding CLIs

| CLI family | Launch command | Model selection | Reasoning effort | Authorized `bypass` mapping | Canonical MCP resume | Passive MCP identity (`cli_recovery`) | Normal exit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Claude Code](#claude-code)** (`claude`, plus wrappers e.g. `ccds`, `ccgw`) | `claude` (or wrapper alias) | `--model '<model>'` | `--effort <low\|medium\|high\|xhigh\|max>` | `--dangerously-skip-permissions` (or `--permission-mode bypassPermissions`) | `<alias> --resume <uuid>` (or `claude [--settings <path.json>] --resume <uuid>`) | Open `~/.claude/projects/.../<uuid>.jsonl` (preserves absolute `--settings <path.json>` in receipt `resume.argv`) | `/exit` or `/quit`, then shell `exit` |
| **[Codex CLI](#codex-cli)** (`codex`) | `codex` (TUI) or `codex exec` (one-shot) | `-m '<model>'` (`--model`) | `-c 'model_reasoning_effort="<low\|medium\|high\|xhigh>"'` (or `/effort` in TUI) | `--dangerously-bypass-approvals-and-sandbox` (or `-s workspace-write -a never`) | `codex resume <uuid>` | Open `~/.codex/sessions/.../rollout-<uuid>.jsonl[.zst]` | `/exit` or `/quit` (TUI); `codex exec` returns to shell |
| **[Cursor Agent](#cursor-agent)** (`cursor-agent` / `agent`; rule shorthand `cursor`) | `cursor-agent` (never bare GUI `cursor`) | `--model '<model>'` (supports `'slug[effort=high,...]'`) | Encoded in `--model` slug (e.g. `...-xhigh`) or bracket override (`effort=...`); no `--effort` flag | `--yolo` (or `-f`) + `--trust` (`--approve-mcps` if MCP needed) | `cursor-agent --resume <uuid>` | Open `cursor-agent-logs-.../session-*.log` (`conversationClassification.init`) | `/exit` or `/quit`, then shell `exit` |
| **[Kiro CLI](#kiro-cli)** (`kiro-cli` / `kiro`) | `kiro-cli chat` | `--model '<model>'` | `--effort <low\|medium\|high\|xhigh\|max>` | `-a` (`--trust-all-tools`) + `--trust-workspace` | `kiro-cli chat --resume-id <sess_id\|uuid>` | Active `~/.kiro/session-leases/sess_<uuid>.lease` bound to live Kiro process tree (V3; legacy V1/V2 or `--cloud` without local lease reports `CLI_IDENTITY_MISSING` / `CLI_IDENTITY_STARTUP_ONLY`) | `/quit` or `/exit`, then shell `exit` |
| **[Antigravity CLI](#antigravity-cli)** (`agy` TUI) | `agy` (never desktop `Antigravity` GUI) | `--model '<model>'` (discover via `agy models`) | `--effort <low\|medium\|high\|xhigh\|max>` | `--dangerously-skip-permissions` (or `--mode auto\|accept-edits`) | `agy --conversation <uuid>` (`-r`/`--resume` on `v1.5.16+`) | Open `.gemini/antigravity-cli/presence/<uuid>.lock` (preferred) or `conversations/<uuid>.db` | `/exit` or `/quit` (or `Ctrl+D Ctrl+D`), then shell `exit` |
| **[Antigravity CLI Print](#antigravity-cli)** (`agy -p`) | `agy -p '<instruction>' --output-format json\|stream-json` | `--model '<model>'` | `--effort <low\|medium\|high\|xhigh\|max>` | `--dangerously-skip-permissions` (`--add-dir <dir>`) | `agy --conversation <uuid>` (or `agy --conversation <uuid> -p ...`) | JSON `conversation_id` + open `conversations/<uuid>.db` while running (argv ID alone is `startup_only`) | Returns directly to shell; run shell `exit` |
| **[Grok CLI](#grok-cli)** (`grok` TUI) | `grok` | `-m '<model>'` (`--model`; `grok models` may fail under API-key-only auth—see known slugs below) | `--effort <low\|medium\|high\|xhigh\|max>` (alias `--reasoning-effort`) | `--yolo` (alias `--always-approve`) | `grok --resume <uuid>` (`-r <uuid>`) | Open `.grok/sessions/<encoded-cwd>/<uuid>/` lock, stream (`updates.jsonl` / `chat_history.jsonl`), or metadata (subagents excluded) | `/exit` or `/quit` (or `Ctrl+D Ctrl+D` / `Ctrl+Q Ctrl+Q`), then shell `exit` |
| **[Grok CLI Print](#grok-cli)** (`grok -p`) | `grok -m '<model>' -p '<instruction>' --output-format json\|streaming-json` | `-m '<model>'` (`--model`) | `--effort <low\|medium\|high\|xhigh\|max>` | `--yolo` (alias `--always-approve`) | `grok --resume <uuid>` (or `grok --resume <uuid> -p ...`) | JSON `.sessionId` + open `.grok/sessions/<encoded-cwd>/<uuid>/` file while running (argv ID alone is `startup_only`) | Returns directly to shell; run shell `exit` |
| **[DSH TUI](#dsh-and-dsh-tui)** (`dsh-tui` / `dst` / `dsh --profile dsh-tui`) | `dsh-tui` or `dst` | `--patch <overlay.yml>` (`agent-default-model`) or `/model` in TUI (no `--model` flag) | `--patch <overlay.yml>` (`off\|low\|high\|max`) or `/effort` in TUI (no `--effort` flag) | Prefix `DSH_PERMISSION_MODE=danger-full-access` | `dsh-tui --resume <id>` (or `dsh --profile <p> --resume <id>`) | Open root `$DSH_HOME/sessions/<proj>/<id>/session.lock` (subagent locks excluded) | `/exit`, `/quit`, or `/q`, then shell `exit` |
| **[DSH Headless](#dsh-and-dsh-tui)** (`dsh headless`) | `dsh headless --json ...` | `--patch <overlay.yml>` (`agent-default-model`; no `--model` flag) | `--patch <overlay.yml>` (`off\|low\|high\|max`; no `--effort` flag) | `--permission-mode danger-full-access --approval-policy never` (`--add-dir <dir>`) | `dsh headless --session-id <id>` (same `cwd`) | Line-1 JSON `sessionId` + open root `session.lock` while running | Returns directly to shell; run shell `exit` |

---

## 3. Per-CLI operational playbooks

<a id="claude-code"></a>
### 3.1 Claude Code (`claude` and wrappers such as `ccds`, `ccgw`)

- **Startup & flags:**
  - Interactive launch template: `<claude-or-alias> --model '<model>' --effort <low|medium|high|xhigh|max> [--dangerously-skip-permissions] [--add-dir <dir>]`.
  - When narrower permissions are authorized instead of full `bypass`, prefer `--permission-mode acceptEdits` or `--permission-mode auto`.
  - Do **not** pass `--no-session-persistence` (disables history saving) or `--bare` (skips `CLAUDE.md` discovery, keychain/OAuth, hooks, and MCP sync) unless the user explicitly requests an isolated ephemeral run.
  - Always single-quote bracketed model names such as `'deepseek-flash[1m]'`.
- **Continuation, identity & recovery:**
  - Interactive TUI stays open across rounds; send complex prompts via [file dispatch](dispatch.md) (granting `--add-dir` if the decision file sits outside allowed roots under strict sandbox settings).
  - `goals-iterm-mcp` verifies the active UUID from the open `~/.claude/projects/.../<uuid>.jsonl` file; a fresh empty session has no transcript until its first turn (`CLI_IDENTITY_MISSING`), and `--resume` / `--session-id` on argv alone before file open reports `CLI_IDENTITY_STARTUP_ONLY`.
  - When launching via a provider wrapper function or script (such as `ccds`, `ccgw`, `ccglm`, or `ccll`), record canonical `cli="claude"` together with `cli_wrapper="<alias>"` (and `resume={"executable": "<alias>", "argv": ["--resume", "<uuid>"]}` once the UUID is observed) in `session_registry.py` and the audit ledger so subsequent MCP observations (`cli="claude"`) do not trigger a spurious generation reset.
  - On `goals-iterm-mcp` servers supporting Claude wrapper settings detection, MCP recovery receipts keep `resume.executable = "claude"` while automatically preserving any absolute `--settings <path.json>` gateway file passed by the wrapper in `resume.argv` (`claude --settings /abs/path/gatewayds.json --resume <uuid>`, never retaining inline JSON or secret tokens). When restoring a closed wrapper session, prefer `<cli_wrapper> --resume <uuid>` inside a login shell when `cli_wrapper` is recorded in the registry/ledger so wrapper defaults also apply; otherwise run the MCP receipt's `resume.executable` + `resume.argv` (which already carries `--settings <path.json>`).
- **Normal exit:** Send `/exit` or `/quit`, confirm return to the idle shell, then run shell `exit` when terminal cleanup is authorized.

<a id="codex-cli"></a>
### 3.2 Codex CLI (`codex`)

- **Startup & flags:**
  - Interactive TUI template: `codex -m '<model>' [-c 'model_reasoning_effort="<low|medium|high|xhigh>"'] [--dangerously-bypass-approvals-and-sandbox] [--add-dir <dir>]`.
  - If full sandbox bypass is **not** authorized, use `-s workspace-write -a on-request` (or `-s workspace-write -a never` for unattended workspace-bounded execution).
  - Non-interactive one-shot mode (`codex exec ...`) prints output and exits back to the shell after the turn; prefer interactive `codex` when coordinating multi-round tasks unless one-shot execution was requested.
- **Continuation, identity & recovery:**
  - `goals-iterm-mcp` verifies the active UUID from an open `rollout-<uuid>.jsonl` / `rollout-<uuid>.jsonl.zst` file under `~/.codex/sessions/...`.
  - Resume a closed session in the project `cwd` via `codex resume <uuid>`.
- **Normal exit:** Send `/exit` or `/quit` in interactive TUI mode, confirm shell return, then exit the authorized idle shell (`exit`). For `codex exec`, verify shell return directly without sending slash commands to zsh/bash.

<a id="cursor-agent"></a>
### 3.3 Cursor Agent (`cursor-agent` / `agent`, rule shorthand `cursor`)

- **Critical binary disambiguation (`cursor-agent` vs `cursor`):**
  - When user or IDE rules specify `cursor` for a terminal task (for example `cursor + grok-4.7-xhigh + xhigh effort + bypass`), launch **`cursor-agent`** (or `cursor agent` / `agent`). Never run bare `cursor <flags>`, which targets the desktop GUI editor and either opens a GUI window or exits with `No Cursor IDE installation found. Use 'cursor agent' or 'agent' to run the agent`.
- **Startup, model, effort & `bypass` flags:**
  - Interactive launch template: `cursor-agent --model '<model>' [--yolo] [--trust] [--approve-mcps] [--add-dir <dir>]`.
  - **No standalone `--effort` flag:** Cursor Agent encodes effort either in the model slug itself (for example `grok-4.7-xhigh`, `sonnet-4-thinking`) or via quoted bracket overrides on `--model` (for example `--model 'claude-opus-4-8[context=1m,effort=high,fast=false]'`). If a requested model + effort combination is uncertain, run `cursor-agent --list-models` read-only in the ready shell first.
  - **Authorized `bypass` mapping:** Pass `--yolo` (alias of `-f` / `--force`) plus `--trust` so unattended runs do not stall on workspace-trust prompts; add `--approve-mcps` when MCP servers in that project are authorized for unattended use.
  - For read-only research/planning subtasks where edits are forbidden, consider `--plan` (`--mode plan`) or `--mode ask`.
- **Continuation, identity & recovery:**
  - `goals-iterm-mcp` passively verifies the active conversation UUID only when the PID holds an open log file under `cursor-agent-logs-.../session-*.log` containing `conversationClassification.init`; `--resume <uuid>` on argv alone stays `CLI_IDENTITY_STARTUP_ONLY`.
  - Resume a closed conversation via `cursor-agent --resume <uuid>`.
- **Normal exit:** Send `/exit` or `/quit`, confirm return to the shell, then run shell `exit` when authorized.

<a id="kiro-cli"></a>
### 3.4 Kiro CLI (`kiro-cli` / `kiro`)

- **Startup, model, effort & `bypass` flags:**
  - Interactive launch template: `kiro-cli chat --model '<model>' --effort <low|medium|high|xhigh|max> [-a] [--trust-workspace]`.
  - Normalize multi-word model descriptions in user rules (such as `sonnet 5.5` or `opus 5.5`) to the exact model identifier accepted by the installed `kiro-cli` (check `kiro-cli chat --list-models`, `/model`, or `kiro-cli chat --help` read-only if uncertain; note Kiro uses dot slugs such as `claude-opus-5.5` / `claude-sonnet-5.5`, and never pass unquoted spaces after `--model`, or the second word becomes an unintended initial prompt!).
  - **Authorized `bypass` mapping:** Pass `-a` (`--trust-all-tools`) together with `--trust-workspace` (skips the V3 `"Trust this workspace?"` interactive gate for this launch). When narrower tool permissions apply, use `--trust-tools=<tool1,tool2>`.
- **Continuation, identity & recovery:**
  - **Kiro V3 (`sess_<uuid>`):** `goals-iterm-mcp` passively verifies an active local V3 conversation ID (`sess_<uuid>`) from `~/.kiro/session-leases/sess_<uuid>.lease` bound to the live `kiro-cli` → `bun` → `node` process tree (`identity_source="kiro_session_lease"`), checking `~/.kiro/sessions/*/<sess_id>/` metadata for persistence without reading chat transcripts or lease tokens. `--resume-id` on argv alone before lease acquisition stays `CLI_IDENTITY_STARTUP_ONLY`; `--cloud` runs remotely without local lease binding; and non-chat commands/flags (`kiro-cli chat --list-models`, `--list-sessions`, `kiro-cli login`, `kiro-cli mcp`, `-V`) stay unverified (`CLI_IDENTITY_MISSING`).
  - **Unleased / legacy V1–V2 fallback:** `kiro-cli chat --list-sessions` alone does **not** bind a candidate to a live PID, so unleased or older MCP/Kiro runs report `CLI_IDENTITY_MISSING` (or `CLI_IDENTITY_STARTUP_ONLY`) and refuse signal-based `close_session`. After acceptance, always prefer [normal exit](natural-exit.md) (`/quit` or `/exit`, capturing any printed `sess_<uuid>` / `<uuid>` resume hint in the registry and ledger, then exiting the idle shell via `exit`), regardless of whether passive lease verification was available.
  - When a known session ID (`sess_<uuid>` on V3 or `<uuid>` on V1/V2) is available for restoration, resume via `kiro-cli chat --resume-id <id>`.

<a id="dsh-and-dsh-tui"></a>
### 3.5 DeepSeek Harness (`dsh-tui` / `dst` and `dsh headless`)

- **Packages & modes:**
  - `dsh-tui` / `dst` (from `@deepseek-harness-tui/dsh-tui`, distinct from the unrelated unscoped `dsh-tui` web-client package; also bootable via `dsh --profile dsh-tui` once initialized): persistent interactive TUI in the pane.
  - `dsh headless` (from `@deepseek-ai/dsh`): one-shot execution per turn that prints output/events and exits back to the login shell upon completion.
  - `dsh web`, `dsh sdk`, `dsh sdk-minimal`, `dsh plugin`, `dsh setup`: server or utility subcommands—never drive or close them as single interactive chat sessions.
- **Startup, auth, model, effort & `bypass` mapping:**
  - **Forbidden flags:** Neither interactive `dsh-tui` nor `dsh headless` accepts `--model`, `--effort`, or `--dangerously-skip-permissions` on the command line (note: only `dst run` supports `--provider ID --model ID`). Never pass unsupported flags.
  - **Auth readiness:** Shipped `dsh headless` disables interactive OAuth/keyring auth plugins (`credentials`, `authorization`, `deepseek-account`) by default; verify `DEEPSEEK_API_KEY` (via shell environment, project `.env`, or `$DSH_HOME/.env`) or customized profile auth works before dispatching. Interactive `dsh-tui` additionally supports `/auth` and `/provider`.
  - **Authorized `bypass` mapping:**
    - For `dsh-tui` / `dst`: prefix the launch command in the login shell with `DSH_PERMISSION_MODE=danger-full-access` (inherited by `dsh-base` to set `sandbox-policy` to `danger-full-access` and `approval` to `never`), e.g. `DSH_PERMISSION_MODE=danger-full-access dsh-tui --patch <overlay.yml>`.
    - For `dsh headless`: pass `--permission-mode danger-full-access --approval-policy never` (or `--permission-mode workspace-write --approval-policy never` for workspace-only writes), plus `--add-dir <dir>` whenever the task must read host state files (such as decision files under `~/.local/state/goals-iterm-skill/`) or extra directories outside `cwd`.
  - **Model & `reasoningEffort` mapping:**
    - Built-in official DeepSeek model IDs are `deepseek-flash` (1M context, default) and `deepseek-v4-pro` (1M context); valid `reasoningEffort` values are `off`, `low`, `high`, and `max` (`dsh-tui` already defaults DeepSeek `thinking: enabled` + `reasoningEffort: max`).
    - When a rule or user prompt specifies a model and/or effort, write a small YAML overlay in private host state (never inside the project repository) and pass `--patch <overlay.yml>` at launch (`dsh-tui --patch <overlay.yml>` or `dsh headless --patch <overlay.yml> ...`), or switch inside a live `dsh-tui` session via `/model` and `/effort`:
      ```yaml
      - id: agent-default-model
        config:
          provider: deepseek-official
          model: deepseek-flash
          reasoningEffort: max
      ```
  - **Workspace instruction note:** DSH `@deepseek-ai/dsh-agent-instructions` automatically loads `$DSH_HOME/AGENTS.md`, `~/.agents/AGENTS.md`, and `AGENTS.md` / `CLAUDE.md` (plus `.local.md` overlays) along the project directory chain; it ignores paths containing `/` (such as `.trae/rules/...`).
- **Launching, capturing `sessionId`, and continuing rounds:**
  - **`dsh-tui` / `dst`:** Launch in the login shell, wait for the TUI input box (or Launchpad input) to settle, and dispatch multi-condition tasks via [file dispatch](dispatch.md). Only default DSH storage writes `$DSH_HOME/sessions/` (starting with `--backend claude` or `--backend codex` uses external backends).
  - **`dsh headless`:**
    - Always pass `--json` so line 1 deterministically emits `{"type":"session","sessionId":"..."}` (`session-<uuid>`, `<uuid>`, or safe custom ID). Immediately record `sessionId`, exact `cwd`, `cli="dsh"`, and resume spec (`dsh headless --session-id <id>`) in `session_registry.py` and the audit ledger.
    - Wait until `dsh headless` finishes and returns to an idle shell prompt before evaluating completion or sending `C02+`; never send bare follow-up prose to zsh/bash.
    - On round `C02+`, re-invoke `dsh headless --patch <overlay.yml> --session-id <sessionId> --json --permission-mode ... --approval-policy ...` from the **exact same `cwd`** (DSH scopes `--session-id` lookup by project `cwd` bucket and does not carry CLI policy flags across process invocations).
- **Recovery metadata, subagent locks & normal exit:**
  - `goals-iterm-mcp` detects Node-launched `dsh` / `dsh-tui` / `dst` without exposing command arguments, collapses single linear `dsh-tui` → `dsh` wrapper chains while keeping all wrapper PIDs in exit verification scope, and reads only line 1 of `$DSH_HOME/sessions/<proj>/<id>/session[.vN].jsonl[.zstd]` to ignore `origin: "subagent"` child locks while failing closed (`CLI_IDENTITY_AMBIGUOUS`) if multiple root sessions are open.
  - Between `dsh headless` turns, the pane hosts an idle shell (`cli_sessions=[]` in MCP diagnostics); rely on the `sessionId` and `cwd` recorded in the registry and ledger.
  - **Normal exit:** For `dsh-tui` / `dst`, send `/exit`, `/quit`, or `/q`, confirm return to the shell, then run shell `exit` when authorized. For `dsh headless`, the CLI has already returned to the shell—**never** send `/exit` to zsh/bash; verify no stray jobs remain and run shell `exit`.

<a id="antigravity-cli"></a>
### 3.6 Antigravity CLI (`agy`)

- **Binary & subcommand boundaries:**
  - Launch **`agy`** in the login shell (never the desktop `Antigravity` GUI app or `agy-desktop-*` helpers).
  - Non-chat subcommands (`agy acp`, `agy mcp`, `agy plugin` / `plugins`, `agy remote-control`, `agy mic-serve`, `agy install`, `agy update`, `agy models`, `agy agent` / `agents`, `agy changelog`, `agy help`) and background updater processes (`agy --bg-updater ...`) are utility or daemon processes—never drive or close them as interactive chat sessions.
- **Startup, model, effort & `bypass` flags:**
  - Interactive TUI template: `agy --model '<model>' --effort <low|medium|high|xhigh|max> [--dangerously-skip-permissions] [--add-dir <dir>]`.
  - When a requested model slug is uncertain, run `agy models` read-only in the ready shell first (examples: `gemini-4-neon-high`, `gemini-4-neon-xhigh`, `gemini-3.8-flash-high`).
  - **Authorized `bypass` mapping:** Pass `--dangerously-skip-permissions` only when `bypass` is explicitly authorized. When narrower permissions apply, use `--mode accept-edits`, `--mode auto`, or `--mode plan` (read-only planning/audit), and `--sandbox` if terminal sandboxing is requested.
  - Pass `--add-dir <dir>` (repeatable) whenever decision files in private host state (such as `~/.local/state/goals-iterm-skill/`) or additional workspaces must be readable outside `cwd`. Use `--settings '<json-or-path>'` for ephemeral per-session overrides without modifying `~/.gemini/antigravity-cli/settings.json`.
- **Interactive vs. one-shot print mode (`agy -p` / `--print`):**
  - Prefer interactive `agy` TUI for multi-round coordination, sending complex tasks via [file dispatch](dispatch.md) after the TUI prompt settles.
  - For one-shot non-interactive turns (`agy -p '<instruction>' --output-format json|stream-json [--print-timeout <duration>]`), note that `-p` / `--print` / `--prompt` takes the instruction as its value argument and exits back to the login shell upon completion. Prefer `--output-format json` (prints `conversation_id` and `status` in the final JSON envelope) or `--output-format stream-json` (emits `conversation_id` on the initial `init` NDJSON line and a terminal `result` event) so you can capture and record `conversation_id` deterministically in `session_registry.py` and the audit ledger. Wait for shell return before evaluating results or launching follow-up rounds.
  - **Headless soft-deny caveat:** Without `--dangerously-skip-permissions`, `agy -p` runs under the configured `agentMode` (defaulting to `auto` on `v1.5.7+` where available, or `default` otherwise). Any tool action requiring unavailable interactive approval is **soft-denied while still exiting with code `0`** (printing a permission notice on `stderr`); never treat exit code `0` alone as proof that requested edits or tests ran—check `stdout`/`stderr`, JSON `status`, and repository diffs.
  - Never use `-c` / `--continue` across parallel sessions (it targets the most recent conversation globally); always pass explicit `--conversation <uuid>` (or `-r` / `--resume <uuid>` on `agy v1.5.16+`) for targeted continuation (`agy --conversation <uuid>` in TUI or `agy --conversation <uuid> -p '<instruction>'` in print mode).
- **Continuation, identity, compliance & recovery:**
  - `goals-iterm-mcp` passively verifies an active local `agy` conversation UUID from process-opened `~/.gemini/antigravity-cli/presence/<uuid>.lock` (preferred active foreground lock, ignoring background subagent conversation DB handles when one presence lock is held) or `~/.gemini/antigravity-cli/conversations/<uuid>.db` (`-wal`/`-shm` sidecars supported; `conversation_summaries.db` ignored).
  - A fresh empty TUI before its first message holds no presence lock or conversation DB (`CLI_IDENTITY_MISSING`); recheck after the first real response. `--conversation <uuid>`, `-r <uuid>`, or `--resume <uuid>` on argv alone stays `CLI_IDENTITY_STARTUP_ONLY`. Under `--remote-agent`, conversations run remotely without local DB binding (`CLI_IDENTITY_STARTUP_ONLY` with an explicit ID, or `CLI_IDENTITY_MISSING`). Non-chat subcommands and `--bg-updater` stay unverified (`CLI_IDENTITY_MISSING`).
  - Canonical resume: `agy --conversation <uuid>` (compatible across both `<1.5.16` and `1.5.16+`, where `-r` / `--resume` are aliases).
  - **Official Terms boundary:** Always invoke the unmodified official `agy` harness under the user's own authenticated account as a delegated coding subagent/CLI (permitted under Google Antigravity Terms of Service). Never extract or reuse Antigravity OAuth tokens outside the official runtime, repurpose `agy` as a raw model proxy for an external agent loop, or share/pool individual entitlements across users.
- **Normal exit:** In interactive `agy` TUI, send `/exit` or `/quit` (prefer `/exit` or `/quit`; `Ctrl+D Ctrl+D` is also supported when verified), confirm return to the idle shell, then run shell `exit` when authorized. For one-shot `agy -p` / `--print`, verify direct shell return without sending slash commands to zsh/bash, then run shell `exit`.

<a id="grok-cli"></a>
### 3.7 Grok CLI (`grok`)

- **Binary, auth & subcommand boundaries:**
  - Launch **`grok`** (xAI Grok Build CLI, typically `~/.local/bin/grok` → `~/.grok/bin/grok`) inside the login shell so `XAI_API_KEY`, custom gateway endpoints, and `PATH` load cleanly. When user or host rules specify `grok` (as opposed to `cursor` / `cursor-agent`), launch `grok` directly rather than substituting `cursor-agent`.
  - Non-chat subcommands (`grok models`, `grok sessions`, `grok agent stdio`, `grok mcp`, `grok login`, `grok logout`, `grok inspect`, `grok export`, `grok import`, `grok plugin`, `grok worktree`, `grok dashboard`, `grok update`, `grok version`, `grok completions`, `grok help`) are utility or protocol-server commands—never drive or close them as single interactive chat sessions.
  - **API-key caveat for `grok models`:** On hosts authenticated solely via `XAI_API_KEY` (or a custom API-key gateway), running `grok models` may fail or be unsupported even though `grok -m '<model>' ...` works normally. Do **not** block task startup on `grok models` failing; pass a verified model slug directly with `-m '<model>'` and confirm readiness on launch.
- **Startup, model, effort & `bypass` flags:**
  - Interactive TUI template: `grok -m '<model>' --effort <low|medium|high|xhigh|max> [--yolo] [--sandbox <profile>]` (for example `grok -m grok-4.6 --effort high`).
  - **Model & effort separation (distinct from Cursor Agent):** Pass the bare model slug to `-m` (`--model`) and pass reasoning effort separately via `--effort <level>` (alias `--reasoning-effort`, e.g., `low`, `medium`, `high`, `xhigh`, `max`). Do **not** pass Cursor-style effort-suffixed slugs such as `grok-4.7-xhigh` to `grok -m`; split them into `-m grok-4.7 --effort xhigh`. Inside a live TUI session, models can also be switched with `/model <model>` (`/m`) or `Ctrl+M`.
  - **Known model slugs (verified via `grok models` on multi-model `XAI_API_KEY` gateways; actual availability depends on account/endpoint):**
    - Default / Grok: `default`, `grok-4.7`, `grok-4.6`, `grok-4.5`
    - Claude (hyphenated slugs, unlike Kiro's dot slugs): `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-fable-5-2`, `claude-fable-5-1`, `claude-fable-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-sonnet-4`, `claude-haiku-5-5`, `claude-haiku-4-5`
    - GPT / Codex: `gpt-6.3-astra`, `gpt-6.2-astra`, `gpt-6-astra`, `gpt-6.2-sol`, `gpt-6.1-sol`, `gpt-6-sol`, `gpt-5.6-sol`, `gpt-6.1-terra`, `gpt-5.6-terra`, `gpt-6-luna`, `gpt-5.6-luna`, `gpt-5.5`, `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano`, `gpt-5.3-codex`, `gpt-5.2`, `gpt-5.1`
    - Gemini: `gemini-4-neon`, `gemini-4-carbon`, `gemini-helium`, `gemini-4-hydrogen`, `gemini-4-argon`, `gemini-3.8-flash`, `gemini-3.5-flash`, `gemini-3.1-pro`, `gemini-3-flash`, `gemini-2.5-flash`
    - Other supported slugs: `composer-2.5`, `muse-spark-1.3`, `muse-wonder-1.0`, `muse-ember-1.1`, `kimi-k3`, `kimi-k2.7-code`, `glm-5.2`, `glm-5p3`, `glm-5p3-flash`, `aws-bedrock-ergo-1-0`, `deepseek-v41-flash-1017`
  - **Authorized `bypass` mapping:** Pass `--yolo` (alias `--always-approve`) **only** when `bypass` is explicitly authorized (explicit deny rules and pre-tool hooks still apply). When narrower permissions or isolation apply, prefer `--sandbox workspace` / `--sandbox read-only` / `--sandbox strict` or `--permission-mode acceptEdits|plan|default`. Do **not** pass `--no-persist` unless an ephemeral non-resumable run was explicitly requested.
- **Interactive vs. one-shot print mode (`grok -p` / `--print` / `--single`):**
  - Prefer interactive `grok` TUI for multi-round coordination, sending complex tasks via [file dispatch](dispatch.md) after the TUI prompt settles.
  - For one-shot non-interactive turns (`grok -m '<model>' [--effort <level>] [--yolo] -p '<instruction>' [--output-format json|streaming-json]`, for example `grok -m grok-4.6 -p "检查 src/ 目录下的内存泄漏风险"`), `-p` (`--print` / `--single`) runs the prompt and exits directly back to the login shell. Prefer `--output-format json` (emits `.sessionId` and `.text`) or `--output-format streaming-json` when you need deterministic `sessionId` capture for `session_registry.py` and the audit ledger. Always wait for shell return before evaluating results or launching follow-up rounds.
  - **Parallel continuation guardrail:** Never use `-c` / `--continue` or bare `--resume` (without an ID) across parallel sessions, as both select the most recent session in `cwd`. Always pass explicit `--resume <uuid>` (`-r <uuid>`) for targeted continuation (`grok --resume <uuid>` in TUI or `grok --resume <uuid> -m '<model>' -p '<instruction>'` in print mode). Avoid `--fork-session` when continuing a tracked conversation unless intentionally branching into a new session UUID.
- **Continuation, identity & recovery:**
  - Local sessions persist under `~/.grok/sessions/<encoded-cwd>/<uuid>/` (`updates.jsonl`, `chat_history.jsonl`, `summary.json`, etc.).
  - `goals-iterm-mcp` passively verifies an active local `grok` UUID when the live PID holds an open session lock, transcript stream (`updates.jsonl` / `chat_history.jsonl`), or metadata file under `.grok/sessions/<encoded-cwd>/<uuid>/` (preferring lock → stream → metadata, and ignoring `subagents/` handles, subagent-tagged sessions, and `session_search.sqlite`).
  - A fresh empty TUI before its first turn—or a running process that does not keep session files open between turns—reports `CLI_IDENTITY_MISSING` (or `CLI_IDENTITY_STARTUP_ONLY` if `--resume <uuid>` / `--session-id <uuid>` appears only on argv). `--fork-session` does not bind the parent `--resume` UUID as current identity; `--no-persist` skips local storage binding; and non-chat subcommands stay unverified (`CLI_IDENTITY_MISSING`).
  - Canonical resume: `grok --resume <uuid>`. When MCP cannot passively observe an open file handle on a running `grok` session, record any known `sessionId` (from `--output-format json` or explicit `-s <uuid>` at launch) in `session_registry.py` and the audit ledger, and prefer [normal exit](natural-exit.md) after acceptance.
- **Normal exit:** In interactive `grok` TUI, send `/exit` or `/quit` (prefer `/exit` or `/quit`; `Ctrl+D Ctrl+D` or `Ctrl+Q Ctrl+Q` is also supported when verified), confirm return to the idle shell, then run shell `exit` when authorized. For one-shot `grok -p` / `--single`, verify direct shell return without sending slash commands to zsh/bash, then run shell `exit`.
