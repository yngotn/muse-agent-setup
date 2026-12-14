---
name: guard_memory_rotation
description: Verify the agreed daily-note retention value before any memory rotation, retention change, or memory meter audit so a drifted setting cannot archive notes early.
---

# Guard Memory Rotation Settings

## Establish the agreed value first

- Read the canonical retention decision from `~/MEMORY.md` and the latest explicit user decision before reading any meter or job setting.

- Treat the meter setting and the scheduled job default as values to verify, never as proof of what the user agreed.

- Stop and ask the user when no canonical agreed value can be found or when two canonical records disagree.

## Compare every setting source before moving files

- Read the memory meter settings through its settings action when a meter Space exists and record the retention days and the automatic rotation switch.

- Read the nightly rotation job with `cron.list` and record the retention value written into its instructions.

- Compare the meter value, the job value, and the canonical agreed value before listing or moving any daily note.

- Stop without moving any file when any source disagrees with the canonical value, and report each value with its source so the user can choose the correction.

- Continue only after the sources agree or after the user explicitly approves a new canonical value.

## Preview the exact effect

- List the daily notes that the agreed retention would move, with each date and byte count, before the first move of a run.

- Confirm that no note inside the agreed retention window appears in the move list.

- Stop and report instead of moving files when the move list is unexpectedly large for one night or when the oldest remaining note would be newer than the agreed window allows.

- Follow the existing memory rotation method for carrying open items forward and for byte count verification after each move, and find it with `muse.skill_search` when it is not already loaded.

## Verify changes and report the setting used

- Read back the meter setting and the nightly job after every retention change and confirm both match the new canonical value before reporting the change complete.

- Record a user approved retention change in `~/MEMORY.md` in the same conversation so the canonical value never lags behind the machinery.

- Name the retention value, its source, and the number of notes moved in every rotation report, including a report that a mismatch stopped the run.

- Restore early archived notes only after the user asks, verify restored byte counts against the archive copies, and confirm the local daily note dates match the agreed window.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Audit the meter, job, and canonical values together after any Space rebuild or bulk edit that could have touched stored settings.

- Prefer a stopped run with a clear mismatch report over a completed run that archived notes under an unverified setting, because archived notes leave the loaded memory folder even though the files survive.
