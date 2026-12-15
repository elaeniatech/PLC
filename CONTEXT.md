<!-- organization-workspace:begin -->
# PLC - working contract

One job: Arduino Opta PLC project for compressor alternation

## Inputs
- Working/reference: `README.md`.
- Working/reference: `motor_alternation/motor_alternation.plcprj`.

Load the selected task inputs, not the entire repository.

## Process
1. Inspect the task and existing diff; identify the source owner.
2. Edit the authoritative source, then generate only the affected outputs.
3. Run applicable checks and record actual results and source revisions.
4. Hand off affected consumers; distinguish local changes, publication, and any applicable approval.

### Configured commands
- Select the task's documented command; no build command has been configured here.

Commands are documented, never executed by the workspace generator.

## Outputs
- `motor_alternation/`.

## Check
Build in Arduino PLC IDE and verify behavior on the Opta or in simulation; record the result.

An automated check writes a task-local `check.md` inside `tmp/` or beside its deliverable beginning with `pass` or `fail: <reason>`; a failure stops the next handoff.

Root files follow the [shared convention](../workspace/ROOT_FILES.md).
<!-- organization-workspace:end -->
