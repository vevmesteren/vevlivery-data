---
children_hash: 341aa9d8672d85d4b5e9d7e854a1323df63883d848bdffc0b271f840ad299961
compression_ratio: 0.7313915857605178
condensation_order: 2
covers: [environment_bridging_allowlist/_index.md]
covers_token_total: 309
summary_level: d2
token_count: 226
type: summary
---
# Environment Bridging Allowlist

## Overview
The **Environment Bridging Allowlist** outlines the shift from an inherit-scrub-inject pattern to a defined allowlist configuration to bolster security against unauthorized access to sensitive variables.

## Key Facts
- **Task**: Document changes to the Environment Bridging Allowlist.
- **Changes**:
  - Transition from the inherit-scrub-inject pattern in `_default_spawn` to an explicit allowlist.
  - Introduction of 13 new tests to ensure functionality and coverage.

## Flow
1. Identify the task.
2. Implement changes.
3. Verify tests.
4. Document changes.

## Dependencies
- Configuration adjustments are required to prevent off-list variables from leaking.

## Highlights
- 13 new tests added to validate the functionality of the new allowlist.

## Rules
- Secrets from the dispatcher environment must not leak to workers unless explicitly allowlisted.