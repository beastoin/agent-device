# Phase 24: Agent-Friendly CLI Completeness

Close the 4 remaining gaps from the Poehnelt agent-friendly CLI audit.

## R1: Dry-Run Mode

Add `--dry-run` flag to all mutating commands: `press`, `fill`, `click`, `type`, `swipe`, `scroll`.

When `--dry-run` is set:
- Resolve the ref / validate input as normal
- Report what **would** happen (element found, action type, coordinates) without performing the action
- JSON output includes `"dryRun": true`
- Exit 0 on success, 2 on validation error (same contract)
- Human output prefixed with `[dry-run]`

Schema must include `--dry-run` flag for each mutating command.

## R2: Field Masking on Snapshot

Add `--fields <comma-separated>` option to `snapshot` command.

Valid field names: `ref`, `type`, `label`, `role`, `identifier`, `enabled`, `focused`, `bounds`.
- Default (no `--fields`): all fields (backwards compatible)
- `--fields ref,label,role`: only include those fields in JSON output
- `ref` is always included even if not listed (it's the addressing key)
- Invalid field names produce structured error with valid field list in hint
- Human output: filter columns accordingly

Schema must include `--fields` in snapshot flags.

## R3: Response Sanitization

Sanitize AX-sourced strings (labels, titles, values, identifiers) before including in output:
- Strip ASCII control characters (0x00-0x1F except \n \t, and 0x7F)
- Truncate individual label/title/value strings to 500 characters (append "…" if truncated)
- Add `AGENT_SWIFT_RAW=1` env var to disable sanitization (for debugging)

Apply to: snapshot output, get output, find output, is output, wait output.

## R4: NDJSON Streaming for Snapshot

Add `--ndjson` flag to `snapshot` command.

When set:
- Output one JSON object per line (newline-delimited JSON)
- Each line is one element: `{"ref":"e1","type":"button","label":"OK",...}`
- No wrapper array, no `method` envelope
- Compatible with `--fields` (field masking applies to each line)
- Incompatible with human output (--ndjson implies JSON mode)

Schema must include `--ndjson` in snapshot flags.

## Acceptance Criteria

- All 4 features implemented and tested
- Version bumped to 0.14.0
- `swift test` passes with >= 335 tests (323 existing + 12 new)
- `swift build` clean
- Schema updated for all new flags
- All existing tests still pass (no regressions)
