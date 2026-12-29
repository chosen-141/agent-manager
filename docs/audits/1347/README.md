# Which commands and shortcuts can users trust?

[Agent Manager #1347](https://github.com/wainmann/agent-manager/issues/1347) · [7e0b9d3](https://github.com/wainmann/agent-manager/tree/7e0b9d3a6b4ff00eefd4672678af502195cf89ea) · 29 December 2026

Start with **unknown commands** and **export destinations**. A one-letter mistake can put terminal controls in a pipeline or leave a configuration file in the working directory. Both reproduce in an empty profile. The SSH footer has its own issue already.

[Design checklist](guide.md) · [Command results](commands.md) · [Keyboard and mouse](interface.md)

## Findings in order of user impact

| Rank | User-visible result | Next step |
|---|---|---|
| 1 | A typo at the top level starts terminal setup and can write control bytes to a pipe. | Reject unknown commands before starting the interface. |
| 2 | A misspelled export filter can become the filename and select the default export scope. | Require an explicit boundary for option-like paths. |
| 3 | Archived SSH shortcuts appear usable but do nothing. Shell shortcuts can be refused. | Verify the fix in [#1363](https://github.com/wainmann/agent-manager/issues/1363). Avoid a duplicate report. |
| 4 | The first saved-prompt operation fails until the configuration directory exists. | Give prompts the same first-run behavior as environment profiles. |
| 5 | Two bulk actions share their mouse targets with single-row actions. | Give the bulk actions distinct, clearly labeled targets, with confirmation. |
| 6 | Global help makes it difficult to find a first example or the headless server. | Add a small starting section and a route to focused help. |

These are separate follow-up candidates. No tickets were created. Rank reflects the likely consequence and ease of recovery, not measured incidence.

## Reproductions and acceptance checks

Use an empty temporary working directory and a disposable HOME. Leave `AGENT_MANAGER_CONFIG_DIR` unset or point it to a new directory under that HOME. Run each export in a separate empty directory. No real configuration or agent is needed.

### 1. Reject an unknown verb before choosing a UI

With tmux on PATH, no controlling terminal, `TERM=dumb` and `NO_COLOR=1`, capture stdout and stderr separately for `agent-manager sessinos` and `agent-manager --hepl`. Each exited 1 with a TTY error and **62 bytes of terminal controls on stdout** in this environment. Without tmux the same typos instead suggested installing it. Compare `agent-manager task cliam`, which identifies the unknown verb and lists alternatives.

[Top-level dispatch](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/main.go#L80) reaches [interactive startup](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/main.go#L126) after an unmatched token. [Grouped dispatch](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/cli/cli.go#L165) already has a useful fallback. An invalid verb should name the token on stderr, suggest help, return nonzero and leave stdout empty regardless of tmux. Preserve the current no-argument behavior for terminal users and for the noninteractive package check.

### 2. A filter typo can create an unexpected export

`agent-manager export --setings` exited 0, printed a success message and wrote a file literally named `--setings`. With synthetic settings and a saved prompt, the file contained both settings and presets. Mode was 0600 and a second write failed. The scope warning was on stderr. The concern is the destination and data selected by a typo, not file permissions.

The order mattered in separate clean directories. `export --groups --setings` failed with an unknown flag. `export --setings --groups` succeeded and created the file. The [shared parser](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/cli/cli.go#L229) accepts leading dashes in free text. [Transfer parsing](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/cli/transfer.go#L30) consumes one operand as a path and selects all sections if none are requested.

Check both orders, default export, explicit `-` and `export -- --setings`. An unknown long option before the boundary should fail without writing a file. Preserve literal filenames after the boundary, dash-prefixed prompt text, [exclusive creation](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/cli/transfer.go#L83) and clean JSON on stdout.

### 3. Keep SSH hints consistent with the current view

Select an archived SSH group. The footer offers Space and `t` even though the action filter consumes both. On an active SSH shell it also offers archive. See the [row checks](interface.md#ssh-rows) and existing [#1363](https://github.com/wainmann/agent-manager/issues/1363). Check the footer and its hit map together, including restore on archived agents, revive on exited active agents and close on active shells.

### 4. Make prompts usable before the first interactive launch

In separate empty homes, `agent-manager prompts list --json` and `agent-manager prompts add demo hello --json` exited 1 with a missing `state.db` parent directory. `env list --json` and `settings list --json` both worked. Creating only the profile directory changed prompt listing to `[]` and status 0. Adding, listing and removing then worked. The initial failures occurred with both the default Linux path and a missing custom configuration directory.

[The prompt store](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/cli/prompts.go#L111) opens the file directly. Test list, add and remove before first launch. An empty profile should list as an empty array, add should persist, and remove should report a missing name. Retain useful errors for a directory that cannot be written.

### 5. Separate single and bulk mouse actions

On the active local agent footer at 160 columns, `x/X kill / all` and `v/V revive / all` each produced one mouse target, for `x` and `v` respectively. The uppercase keys dispatch distinct intents. See [mouse evidence](interface.md#bulk-actions). Check with sessions in two groups. Confirm that the intended scope and target count are clear and cancel leaves all sessions untouched. A dedicated menu item would also work.

### 6. Make the first screen of help useful

The reference is generated from the command registry. In the tested configuration it occupied 164 lines before wrapping, with a longest line of 1,167 characters. `help sessions` repeated global help. `sessions --help` gave the short synopsis. `serve --help` worked even though `serve` was absent from the top-level list.

Put one safe example, the leaf-help convention and a documentation link near the top. Surface [serve](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/main.go#L186) for SSH users or link to its host instructions. Preserve the complete reference when piped and keep protocol helpers separate.

## Evidence and limits

- Built the pinned source on Linux amd64 with Go 1.27.5. Ran 433 command probes in the main matrix plus focused controls. [Command results](commands.md) explain which operations were intentionally stopped before execution.
- All **754 top-level tests** passed in a fresh `go test -count=1` run across `internal/cli`, `internal/keybind` and the following packages under `internal/ui` — connections, dialogs, focus, frame, help, notices, rail, review, session/dialogs, settings, statusbar and terminal. Subtests are excluded from the count.
- A separate root UI test selection was incomplete. Without tmux many tests skipped, and the modified-Enter test required it. With tmux 3.5a available the root harness could not open its Unix socket. The interface checks use source, existing tests and an isolated renderer fixture. They do not establish live session behavior on Linux, macOS, Windows, WSL or SSH.
- No production code, real configuration or external service was changed by the probes. OpenAI Codex assisted with source inspection, local tests and writing this report.
