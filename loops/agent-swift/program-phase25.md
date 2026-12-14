# Phase 25: Overlay Press Fix + accessibilityHint Support

Fix 2 bugs reported by ivy during VoxBoard accessibility testing on macOS Tahoe + iOS Sim 26.2.

## R1: Press fires wrong button on SwiftUI .overlay() elements

**Problem:** `press @eN` on a gear button inside a SwiftUI `.overlay()` activates the underlying "Try Your Keyboard" button instead. `AXPress` traverses the AX hierarchy and activates the parent's default action, not the visually-top overlay element.

**Fix:** Change press command default behavior on desktop mode:
- When the target element has bounds, use coordinate-based click (CGEvent at center of bounds) as the primary method — coordinates respect visual z-order
- Fall back to `AXPress` only when bounds are unavailable
- Add `--prefer-ax` flag to force old `AXPress`-first behavior for cases where coordinate click doesn't work (e.g., invisible/off-screen elements)
- Report `method: "click"` or `method: "ax"` in JSON output so agents know which path was taken

This matches how `click @ref` already works — `press` should be equally reliable.

## R2: Missing accessibilityHint (AXHelp) in snapshot and get

**Problem:** SwiftUI `.accessibilityHint()` maps to `AXHelp` attribute, but agent-swift doesn't read or return it. Agents testing accessibility compliance can't verify hints.

**Fix:**
- Add `help` field to `AXNode` struct (read from `kAXHelpAttribute` in `walkTree`)
- Add `help` field to `SnapshotElement` and snapshot JSON output
- Add `help` field to `AttrsResult` in get command
- Add `help` as valid field in `--fields` masking
- Add `get help @eN` property getter
- Apply sanitization to help strings (same as labels)

## Acceptance Criteria

- Press on overlay elements hits the visually-top element, not the underlying one
- `snapshot --json` includes `help` field for elements with accessibilityHint
- `get attrs @eN` shows `help` when present
- `get help @eN` returns the hint text
- `--fields` accepts `help` as a valid field name
- Version bumped to 0.14.1
- `swift test` passes with >= 343 tests (337 + 6 new)
- All existing tests still pass
