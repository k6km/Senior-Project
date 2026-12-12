# DotDecoy — Graduation Project

DotDecoy is a proposed system for managing and monitoring the Cowrie honeypot in a controlled laboratory. Routine tasks such as checking whether Cowrie is running, changing a service port, and investigating recorded activity often require switching between terminal commands, configuration files, and logs. DotDecoy brings these tasks into a web dashboard that authorized students and administrators can use from a browser.

## Project Status

DotDecoy is in the design phase. The Graduation Project 1 (GP1) report describes the proposed architecture, use cases, interface mockups, and validation plan. Implementation and integration testing are planned for the next phase.

## How It Works

The dashboard sends requests to a backend API that checks user permissions and validates settings. For example, when an administrator changes a service port, the backend checks the requested value, applies the supported change through a dedicated Cowrie connector, and reads back the effective setting. The dashboard then shows whether the change took effect.

Cowrie also writes logs when it records activity. The backend converts these logs into a consistent format and stores them in a searchable database while retaining references to the original entries. The dashboard uses the stored records for event searches, alert review, and report exports. Access to the management dashboard is kept separate from access to Cowrie’s decoy services.

## Proposed Features

- **Service management** — Start or stop Cowrie, check its operational status, and see when that status was last verified.
- **Configuration management** — Edit supported settings, such as service ports, and see whether each change took effect.
- **Event investigation** — Search by time, source address, or service and trace an event back to its source log.
- **Alert tracking** — Review the latest available delivery status and open the event that triggered the alert.
- **Report export** — Download an activity summary that uses the same records and filters as the event view.
- **Optional AI assistance** — Explain selected events or draft summaries for an operator to review.

## Proposed Technology

| Component | Technology | Role |
| --- | --- | --- |
| Web dashboard | React and Tailwind CSS | Provides controls, event views, and reports in the browser |
| Backend API | Python and FastAPI | Validates requests, coordinates service actions, and processes event data |
| Event storage | SQLite | Stores searchable events and references to source records |
| Honeypot | Cowrie | Runs the decoy services and records activity |

## Planned Validation

Integration tests will check whether the dashboard reflects Cowrie’s actual service state, rejects invalid settings, and collects events without importing the same records twice. Tests will also check whether notification failures are shown correctly and whether exported reports match the event view for the same filters. A separate usability evaluation will compare routine tasks in the dashboard and terminal using completion time, errors, and participant feedback.

## Project Documents

- [Honeypot Dashboard Proposal](./Honeypot%20Dashboard%20Proposal.pdf)
- [Honeypot Limitations Assessment](./Honeypot%20Limitations%20Assessment.pdf)
- [Initial Project Abstract](./Adaptive%20AI%20Honeypot%20Abstract.pdf)
