---
name: dr-report-updater
description: Update the colocated disaster-recovery HTML report after a migration script or DR scenario run, including DR navigation and scenario-run tabs. Use for DR-1 through DR-13 report updates; preserve the established report content and styling.
---

# DR Report Updater

Update `../index.html`, the published disaster-recovery report page colocated with this skill.

## Report structure

- Keep one horizontal top-level tab for every report from `DR-1` through `DR-13`, in numeric order.
- A DR tab is active only when its report has content. Keep report tabs without content visible but disabled/inactive.
- Selecting an active DR shows only that DR's vertically aligned scenario-run tabs on the left and its report panel on the right.
- Add a scenario tab only under the matching DR number. A new DR-13 run must never change another DR's scenario list.
- Preserve existing scenario runs; append each newly completed or in-progress run as a new left-side tab unless the user explicitly asks to correct an existing run.

## Scenario naming

Every scenario tab must visibly identify, in this order:

1. the DR branch name;
2. the migration version;
3. the run date and time, including timezone when known.

Use the actual evidence supplied by the migration or scenario run. Do not invent a branch, migration version, timestamp, metric, or outcome. If required identity data is missing, ask for it; report measurements that are not yet available as pending.

## Updating a run

Match the run to its `DR-N` number before editing. Reuse that DR's existing report panel as the template, clone the panel for the new run, assign unique tab/panel IDs, and wire the tab with `aria-controls` and `aria-labelledby`. Implement scenario switching so exactly one scenario tab and panel are selected and visible at a time.

For DR-13, keep the current template, sections, visual language, dark/light theme behavior, baseline evidence, and source links. Update only the new scenario's facts, measurements, timeline, status, and insights from the evidence provided.

After editing, verify the HTML structure, tab relationships, disabled DR tabs, responsive layout, theme toggle, and that the newest matching scenario can be selected without hiding or overwriting earlier runs.
