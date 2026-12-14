---
name: verify_space_changes
description: Verify Muse Spaces in rendered form before reporting creation, redesign, or bulk edits complete.
---

# Verify Space Changes

## Set the verification scope

- Read `~/workspace/orchestration/REGISTRY.md` when it exists and confirm every target Space is active and in scope before issuing work.

- Exclude archived and out-of-scope Spaces from the batch and name any excluded Space that a broad request might otherwise have included.

- Put the rendered checks from this skill into each delegated handoff as completion conditions so source inspection alone cannot count as completion.

- Capture the displayed counts, totals, rates, dates, records, timers, and settings that the change could affect before editing begins.

## Check the rendered Space

- Open or probe each changed Space after publication and confirm the requested change is visibly present in the rendered result.

- Check a portrait phone width near 390 px, an intermediate or tablet width, and a landscape width for every created or redesigned Space.

- Confirm the portrait first viewport shows the primary content without an oversized header or control area pushing it out of view.

- Check every checked width for horizontal overflow, crushed tiles, clipped figure or SVG labels, and text that becomes unreadable against its background.

- Check light mode, dark mode, automatic appearance following, and the saved manual appearance choice whenever styling or figures changed.

- Exercise tabs, filters, segmented controls, layout switches, and reveal controls and confirm each control affects only its intended section.

- Confirm quiz answers, listening scripts, and other concealed material stay hidden until the user reveals them and that numbering still aligns after the edit.

## Reconcile data and side effects

- Reconcile every displayed count, total, rate, and date against the underlying data instead of trusting labels copied from an earlier version.

- Derive displayed counts from the data where the Space supports it so later additions and removals cannot leave stale totals behind.

- Compare records, timers, and settings after verification with the state captured before editing.

- Remove verification-only records and stop verification timers in the same run when they can be distinguished safely from genuine user data.

- Ask the user before deleting anything that might be genuine data and disclose the unresolved item instead of silently leaving it in the figures.

## Report only what was verified

- Report the rendered widths, appearance modes, controls, and data checks that passed for each Space.

- Name any surface that could not be rendered or exercised and do not call that Space or the batch complete while the gap remains material.

- Return each defect for repair and recheck the affected widths, modes, controls, and data after the repair.

- Aggregate the batch only after every in-scope Space passes or every unresolved item is explicitly named.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Recheck the same defect class across the remaining Spaces whenever one Space fails a rendered check.

- Use probe or screenshot evidence from the actual widths being claimed rather than relying on a worker completion message.

- Keep the verification result beside the batch report so a later patrol can distinguish checked surfaces from unchecked ones.
