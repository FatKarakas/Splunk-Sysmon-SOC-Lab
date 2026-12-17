# Splunk Enterprise & Sysmon – SOC Lab

[ Türkçe ](README_TR.md) | [ English ](README_EN.md)

## Project overview

This repository documents a learning/st internship lab using Splunk Enterprise and Sysmon. The work covers alert configuration, a basic review of Splunk internal events, and a manual review of a Sysmon process-creation event.

> **Status:** Learning project. The alert was configured, but the supplied evidence does not demonstrate a successful alert firing. The Sysmon search returned an event while Splunk displayed a search warning; the result therefore requires validation.

## What is demonstrated

- Configuration of a real-time alert named `Test_Internal_Alert` with a `Per-Result` trigger and an email action.
- Search of `index=_internal` over the displayed 60-minute window; the screenshot shows 4,805 events.
- A Sysmon process-creation search using `EventCode=1` and a Notepad image filter.
- Recognition of evidence limitations and the need to validate alert logic and event fields before drawing conclusions.

## Repository layout

- `docs/`: project notes and original internship report.
- `screenshots/`: copies of the supplied evidence with visible account/host identifiers obscured where practical.
- `queries/`: SPL searches shown in the supplied report/screenshots, plus validation templates clearly marked as templates.

## Key evidence and limitations

1. The alert page states that there are no fired events for `Test_Internal_Alert` at the time captured. This is not proof that the alert can successfully detect the intended event.
2. The `index=_internal` screenshot shows 4,805 results. This count alone does **not** prove that all data inputs are healthy or identify the reason the alert did not fire.
3. The Sysmon screenshot shows a matching event, but also displays a search warning. Treat the returned event as preliminary until the warning is resolved and the event's full fields are inspected.
4. A `notepad.exe` process-creation event is not inherently malicious. Parent process, command line, user, hashes, signer, host context, and surrounding events would be needed for a meaningful assessment.

## Reproduction notes

Run the observed searches in a lab with Splunk and Sysmon data available. Adjust the index, sourcetype, host, and time range to match your own environment. Do not copy environment-specific values blindly.

## Safety and privacy

This is an educational lab. No third-party target testing is documented. Do not add real credentials, private IPs, personal data, institutional logs, or screenshots without permission.

## Next steps to complete the lab

See [`docs/NEXT_STEPS.md`](docs/NEXT_STEPS.md) for a validation checklist. Do not mark the alert as operational until a controlled test event is observed in the alert history and the action is verified.
