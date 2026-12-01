# Omphalos

## Overview
Software that automatically transforms an alarm, incident, or field report into an actionable incident case file: timestamped timeline, attached evidence, decisions, PDF export, and audit log. It connects existing systems—video surveillance, access control, alarms, guard patrols, and visitor logs-without replacing them, supporting on-premise deployment with no mandatory cloud dependency.

## How It Works
1. **Trigger:** An alarm, suspicious access event, or field report triggers the creation of a case file.
2. **Collection:** The software collects events from systems linked to the affected zone within a configurable time window.
3. **Assembly:** It generates a timeline based on business rules, attaches available evidence, and computes a SHA-256 hash to verify data integrity.
4. **Case File:** It produces a bilingual French-Arabic PDF report, a timestamped audit log, corrective actions, and formal case closure.
