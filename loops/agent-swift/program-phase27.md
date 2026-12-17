# Phase 27: Agent-Friendly Alert & Permission Handling

## Objective

Replace the single `dismiss` command with a proper `alert` command group and add a higher-level `permission` command for multi-dialog workflows. These are the most common agent operations on physical iOS devices — permission dialogs appear in chains (Bluetooth → Local Network → Notifications) and agents need reliable, discoverable commands to handle them.

## Context

Phase 26 added `dismiss` as a single command that wraps WDA alert/accept and alert/dismiss. Field testing on iPhone 11 (iOS 26.0.1) with OmiGlass whitelabel revealed:
- WDA `alert/accept` works WITHOUT UI Automation enabled (uses WDA's built-in handler)
- Agents need to: (1) read alert text before deciding, (2) accept/dismiss, (3) handle permission chains
- `find label "Allow"` is unreliable — substring matches "Don't Allow" first
- The `dismiss` command name is confusing — agents expect `alert accept` not `dismiss`

## Approach

### New command group: `alert`

```bash
agent-swift alert accept                    # Accept/allow current alert
agent-swift alert dismiss                   # Dismiss/cancel current alert
agent-swift alert text                      # Read alert message text
agent-swift alert check                     # Check if alert is present (exit 0/1)
agent-swift alert buttons                   # List alert button labels
```

### New command: `permission`

```bash
agent-swift permission grant                # Accept current + wait for next dialog (up to 3 chained)
agent-swift permission deny                 # Deny current permission dialog
agent-swift permission grant --count 2      # Accept exactly N dialogs in chain
agent-swift permission grant --timeout 3000 # Wait up to N ms for next dialog (default 2000)
```

### Backward compatibility

`dismiss` remains as an alias for `alert accept` / `alert dismiss --action cancel`. All existing dismiss tests continue to pass.

### Implementation in DeviceWDA.swift

Add:
- `getAlertText() throws -> String` — calls `pymobiledevice3 developer wda alert-text`
- `getAlertButtons() throws -> [String]` — parses alert button labels from WDA source tree

### Schema updates

Both `alert` and `permission` added to `allSchemas()`. `alert` subcommands documented with `schema alert`.

## Acceptance Criteria

### Must have (phase gate)

1. `alert accept` accepts current alert via WDA, JSON output: `{"accepted": true}`
2. `alert dismiss` dismisses current alert via WDA, JSON output: `{"dismissed": true}`
3. `alert text` returns alert message text, JSON output: `{"text": "..."}`
4. `alert check` exits 0 when alert present, exit 1 when no alert (like `is`)
5. `alert buttons` lists button labels, JSON output: `{"buttons": ["Allow", "Don't Allow"]}`
6. `permission grant` accepts current dialog + polls for next (up to 2s default)
7. `permission grant --count N` accepts exactly N chained dialogs
8. `permission deny` denies current permission dialog
9. `dismiss` backward compat — still works with same exit codes and JSON output
10. `alert` and `permission` in `--help` output
11. `alert` and `permission` in schema output (full command list)
12. `schema alert` returns JSON object with subcommands documented
13. JSON output contract maintained for all new commands
14. Exit code contract: 0=success, 1=assertion-false (check only), 2=error
15. All existing tests still pass (backward compatible)
16. ≥ 15 new tests for alert commands and permission handling
17. `getAlertText()` method in DeviceWDA.swift
18. `getAlertButtons()` method in DeviceWDA.swift

### Nice to have

19. `permission grant --app <bundle-id>` launches app then grants dialogs
20. `alert accept --button "Allow"` accept by specific button label
21. `permission status` shows what permissions the foreground app has requested

## Version

0.16.0

## Files to create/modify

### New files
- `Tests/agent-swiftTests/AlertTests.swift`

### Modified files
- `Sources/agent-swift/main.swift` — add AlertCommand group, PermissionCommand group, wire subcommands
- `Sources/AgentSwiftLib/Device/DeviceWDA.swift` — add getAlertText(), getAlertButtons()
- `Sources/AgentSwiftLib/Output/CommandSchema.swift` — add alert and permission schemas
