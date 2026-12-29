# Keyboard, mouse and feedback

[Overview](README.md) · [Command results](commands.md) · [Guide](guide.md)

**Reading the table.** Each row maps an action family in the [session and list defaults](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/keybind/keybind.go#L285) to its input routes. “Mapped” means both routes are identifiable in code for the stated context. It does not certify every terminal, input mode or remapped binding. A toolbar entry is a route only when painted and not clipped. The guide addresses terminal output and messaging. The stronger two-input requirement comes from [this project](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/AGENTS.md#L29).

| Action | Keyboard | Pointer route and verdict |
|---|---|---|
| Select, focus, attach and fold | ↑/↓ or k/j, Enter, A | Mapped. [Row click and double-click](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/mouse.go#L51), preview and row menu. Check Enter/attach preference and split vs full screen. |
| Step in and out | → / ← when enabled | Mapped by effect. Fold or open a group and focus its child by click. Going back from focus also has mouse back. [Step policy](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/policy.go#L192) |
| Reorder | Shift+↑/↓ or K/J | Mapped. Drag a handle or use the available sibling moves in the [row menu](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu.go#L205). The [connection test](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/hosts_test.go#L538) exercises both. |
| Create session, terminal, group, connection | n, t, g, C | Mapped on the active view through the [view footer](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/legend.go#L145) and contextual menus. The archive hides the global terminal key. See the SSH exception below. |
| Prompt, fork, copy and review | Space, f, y, Ctrl+R | Mapped for a live local agent through [row actions](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu.go#L141). The [copy submenu](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu_copy_test.go#L87) adapts to available values. Shells lack agent conversations. |
| Mark idle/waiting, cancel deferred action | period, c | Mapped where status or an outstanding action permits it. [Pending action and mark tests](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu_policy_test.go#L79) check the labels and intents. |
| Rename, move, open editor | r, m, o | Mapped through [management actions](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu.go#L77). A remote shell cannot be moved to a group. |
| Restart, kill, revive | R, x, v | Mapped by state. Local row menu and [row footer](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/legend.go#L117). Confirmations depend on the selected target. |
| Kill all or revive all | X, V | **Gap.** Both default labels are combined with an individual action. See the scope check below. |
| Archive, restore, delete | a, u, d | Mapped locally. [Archived-row tests](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu_policy_test.go#L213) cover keys, menu and footer. Remote terminals are an exception. |
| Search, attention, archive view, empty groups, fold all | /, w, T, e, F | Mapped when the corresponding [view chips](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/legend.go#L184) fit. Empty groups and fold-all are active-view actions. Narrow layouts need a second check for alternative routes. |
| Resize, settings, messages, key map, quit | Ctrl+], s, M, ?, q | Mapped in the view tier. The root menu also offers settings. Messages get early placement. No divider in full layout. See [ordering](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/legend.go#L161) and [root actions](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu.go#L91). |
| Focused back, review, editor, resize, saved prompt | Ctrl+Q or Ctrl+backslash, Ctrl+R, F3, Ctrl+], F4 | [Focused footer](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/frame/footer.go#L83), list click or mouse back and [saved-prompt selection](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/focus/saved.go#L51). The full-layout footer may drop the saved shortcut. Verify its fallback at small sizes. |
| Attached pane prefix | User-configured tmux prefix | Host binding. The focused footer is absent in a fully attached pane. Verify in the native terminal. See [session help](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/help/catalog.go#L257). |

## Bulk actions

On a local agent at 160 columns, the footer rendered `x/X kill / all` and `v/V revive / all`. The associated targets emitted `x` and `v`. None of the 72 fixtures emitted `X` or `V`. [LegendKey](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/frame/keys.go#L15) falls back to the first token in a joined label. [Keyboard dispatch](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/policy.go#L231) distinguishes the two cases.

The root group is a poor substitute. Group actions select [a subtree](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/session/dialogs/dialogs.go#L96) with [a path predicate](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/model.go#L627). The all-session actions use the [whole live list](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/session/dialogs/dialogs.go#L247) or [whole dead list](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/session/dialogs/dialogs.go#L327). Clicking `?` opens reference text. Its [body click handler](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/help/state.go#L57) resumes search, not the displayed action. Preserve explicit confirmation for bulk operations.

## SSH rows

Evidence from active and archived SSH row fixtures at 160 columns. The [remote footer](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/legend.go#L278) and [remote menu](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/menu.go#L160) are separate paths. Compare the [archived-key filter](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/rail/policy.go#L169) with [session refusals](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/connections/call.go#L80).

| Row | Offered by footer | Actual constraint |
|---|---|---|
| Archived connection or group | Space and t | Consumed before dispatch. |
| Archived agent | Space and x, plus v on exit | Prompt, kill and revive are blocked. Restore remains meaningful. |
| Active shell | a, plus v on exit | Archive and revive are refused. Closing is a separate action. |
| Archived shell fixture | x, u and, on exit, v | The archive suppresses close and revive. Terminal restore is refused. This is a defensive fixture, not proof a host produces this state. |
| Exited agent or shell | Enter/A to attach | A dead session has no pane to attach to. |

## Help and other surfaces

The [catalog test](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/help/catalog_test.go#L26) checks every default list key. The next test checks remapping. A key appearing somewhere in the catalog does not prove that the current row accepts it.

| Surface | What was checked | Remaining check |
|---|---|---|
| Key map and quick prompt | [Search, scrolling and closing](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/help/state.go#L69) and [quick prompt choices](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/help/catalog.go#L164). | Exercise a long custom binding, mouse off and a narrow screen. |
| Settings and confirmations | [Settings hit routing](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/settings/click.go#L12) and [confirmation keys](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/dialogs/confirm.go#L50). | Compare focus, accept and cancel after resizing a card. |
| Review | [File and code clicks](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/review/navigation.go#L68), [commit selection](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/review/commits.go#L582) and [the key map](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/help/catalog.go#L319). | Use a disposable diff to check selection, scroll and return. |
| Errors and notices | [Success, warning and error states](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/statusbar_adapter.go#L21), [control-byte escaping](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/statusbar/bar_test.go#L21), [notice keys](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/notices/panel.go#L167) and [notice clicks](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/notices/panel.go#L237). | Check a long error, then a second notice. Verify the affected session and recovery action remain readable after resizing. |

## Renderer method

Combined one selected-row tier and the view tier with default list bindings, arrow stepping enabled, Enter focusing, mouse enabled and a read messages chip. Used the [frame renderer](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/frame/legend.go#L146) with separate layout references for each fixture. For each of the 12 rows below, ran both views at 42, 80 and 160 columns. A synthetic waiting agent and its exited variant exercise different actions. For each painted hit rectangle, queried [the stored hit map](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/frame/legend.go#L457) at its first, middle and last occupied column. **941 regions, 2,823 lookups, zero mismatches** against the recorded keys. This checks geometry. A correctly located target can still dispatch the wrong action or be ignored.

Counts at the end are clickable regions in both tiers, including repeated shortcuts. A small count can result from clipping. They measure these layouts, not all terminal dimensions.

The counts need not increase with width. In this fixture the active SSH agent at 42 columns used the worded, untitled layout with a 12-row budget. At 80 it switched to a titled layout with a fixed cap and lost later entries. See [layout selection](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/frame/legend.go#L158) and [the titled renderer](https://github.com/wainmann/agent-manager/blob/7e0b9d3a6b4ff00eefd4672678af502195cf89ea/internal/ui/frame/legend.go#L194). The application can choose a common layout across reference rows, so confirm any missing alternative on the full screen before filing an additional issue.

| Row | Active 42 | 80 | 160 | Archived 42 | 80 | 160 |
|---|---:|---:|---:|---:|---:|---:|
| Root | 4 | 8 | 18 | 5 | 10 | 12 |
| Group | 3 | 10 | 19 | 6 | 14 | 16 |
| Agent | 3 | 8 | 25 | 6 | 15 | 17 |
| Exited agent | 3 | 8 | 24 | 6 | 15 | 17 |
| Shell | 3 | 13 | 22 | 6 | 15 | 17 |
| Exited shell | 3 | 13 | 21 | 6 | 15 | 17 |
| SSH connection | 20 | 10 | 20 | 17 | 10 | 17 |
| SSH group | 5 | 10 | 20 | 5 | 14 | 16 |
| SSH agent | 22 | 12 | 22 | 19 | 12 | 19 |
| SSH exited agent | 23 | 13 | 23 | 20 | 13 | 20 |
| SSH shell | 4 | 14 | 19 | 4 | 14 | 16 |
| SSH exited shell | 4 | 10 | 20 | 4 | 10 | 17 |
