# Phase 26: Physical iOS Device Interaction

## Objective

Add physical iOS device interaction to agent-swift via three approaches:
1. **DTX Accessibility** — walk AX tree and press elements on real iOS devices via pymobiledevice3's AXAuditDaemon DTX service
2. **WDA Integration** — wrap WebDriverAgent HTTP API for tap/type/swipe/screenshot/alert-dismiss on physical devices
3. **Mirror Mode Improvements** — enhance existing iPhone Mirroring bridge with snapshot of actual iPhone content area

## Context

agent-swift currently supports: macOS AX (direct), iOS Simulator (SimAXBridge), iPhone Mirroring (MirrorBridge), vphone VMs (VphoneBridge). Physical iOS device interaction is missing — agents must fall back to pymobiledevice3 directly or use WDA manually.

lex confirmed: pymobiledevice3 `developer accessibility list-items` + `perform_press(element.identifier)` via AXAuditDaemon DTX works on iOS 26.0.1 (iPhone 12,1). Mac Mini has iPhone 12,1 connected via USB.

## Approach

### Transport: CLI wrapping over protocol reimplementation

agent-swift will shell out to `pymobiledevice3` for DTX and WDA operations rather than reimplementing the DTX/XPC protocol in Swift. Reasons:
- DTX is complex (TLS over lockdown, service multiplexing, binary plist encoding)
- pymobiledevice3 is actively maintained and handles iOS version quirks
- CLI wrapping follows the same pattern as SimAXBridge (shells out to `idb` as fallback)
- JSON output from pymobiledevice3 is parseable

### New module: `Sources/AgentSwiftLib/Device/`

```
DeviceBridge.swift    — physical device discovery, connection, element tree
DeviceWDA.swift       — WDA HTTP client (tap, type, swipe, screenshot, alert)
```

### Connect mode: `--device` / `--udid`

```bash
agent-swift connect --device                    # auto-detect first USB device
agent-swift connect --udid 00008030-001A...     # specific device
```

Session stores `connectionMode: "device"`, `udid: "..."`, `transport: "dtx"|"wda"|"auto"`.

### Commands that gain device support

| Command | DTX | WDA | Mirror | Notes |
|---------|-----|-----|--------|-------|
| snapshot | ✓ (accessibility list-items) | ✓ (list-items) | existing | DTX gives AX tree, WDA gives tappable elements |
| press | ✓ (perform_press by identifier) | ✓ (tap by selector) | existing | DTX is accessibility-native; WDA uses coordinate tap |
| click | — | ✓ (tap x y) | existing | WDA for coordinate-based tap |
| fill/type | — | ✓ (type text) | existing | WDA for text input |
| swipe | — | ✓ (swipe coords) | existing | WDA for gestures |
| screenshot | DVT (existing) | ✓ (WDA screenshot) | existing | DVT is fastest, WDA as fallback |
| dismiss | ✓ (press alert button) | ✓ (alert/accept) | — | Key use case: SpringBoard permission dialogs |
| find | ✓ (walk + filter) | ✓ (list + filter) | — | Search AX tree or WDA elements |

### New command: `dismiss`

```bash
agent-swift dismiss                     # accept/allow current alert
agent-swift dismiss --action cancel     # cancel/deny current alert  
agent-swift dismiss --check             # check if alert is present (exit 0/1)
```

Works via: (1) WDA `alert/accept` or `alert/dismiss`, (2) DTX accessibility tree walk to find alert buttons + press, (3) Mirror mode tap at known coordinates.

### Transport auto-selection

```
connect --device → try DTX accessibility first → fall back to WDA → fall back to mirror
```

Session records which transport succeeded. Subsequent commands use the recorded transport.

### Doctor enhancements

```bash
agent-swift doctor --device
```

Checks: (1) pymobiledevice3 installed and version ≥ 11.0, (2) USB device connected, (3) device unlocked, (4) Developer Mode enabled, (5) DTX accessibility reachable, (6) WDA installed and responding (optional), (7) tunneld/remoted status.

## Acceptance Criteria

### Must have (phase gate)

1. `connect --device` discovers USB device via `pymobiledevice3 usbmux list`, stores UDID in session
2. `connect --udid <UDID>` connects to specific device
3. `snapshot -i` on device mode returns accessibility tree via DTX `developer accessibility list-items`
4. `press @eN` on device mode presses element via DTX accessibility
5. `dismiss` command accepts/cancels SpringBoard alert via WDA
6. `dismiss --check` reports alert presence (exit 0 = alert present, exit 1 = no alert)
7. `screenshot` on device mode captures via DVT or WDA
8. `click X Y` on device mode taps coordinate via WDA
9. `type "text"` on device mode types via WDA
10. `swipe <direction>` on device mode swipes via WDA
11. `doctor --device` checks pymobiledevice3, USB connection, device unlock status
12. `find text "Allow" press` works in device mode (find + press in one command)
13. `schema` updated with new --device/--udid options and dismiss command
14. JSON output contract maintained for all new commands/modes
15. Exit code contract maintained (0=success, 1=assertion-false, 2=error)
16. All existing commands and tests still pass (backward compatible)
17. ≥ 20 new tests for device bridge, WDA client, dismiss command

### Nice to have

18. `fill @eN "text"` via WDA on device
19. `swipe` with custom from/to coordinates on device
20. Transport fallback chain: DTX → WDA → mirror (auto)
21. `connect --device --transport wda` to force specific transport
22. WDA auto-start via `--xctrunner` passthrough

## Version

0.15.0

## Files to create/modify

### New files
- `Sources/AgentSwiftLib/Device/DeviceBridge.swift`
- `Sources/AgentSwiftLib/Device/DeviceWDA.swift`
- `Tests/agent-swiftTests/DeviceBridgeTests.swift`

### Modified files
- `Sources/agent-swift/main.swift` — add --device/--udid to connect, add dismiss command, wire device transport into snapshot/press/click/type/swipe/screenshot/find
- `Sources/AgentSwiftLib/Session/SessionStore.swift` — add device connection fields
- `Sources/AgentSwiftLib/AX/AXClient.swift` — may need protocol extraction for device AX
- `Sources/AgentSwiftLib/Output/CommandSchema.swift` — add dismiss schema, update connect schema
