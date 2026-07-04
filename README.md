# Institutional Workflow System

A public-safe, adaptable framework for turning scattered institutional work into structured action using AI-native workflows.

This project is based on real institutional knowledge-work patterns, but every example here uses synthetic data. It does not include private institutional documents, internal records, or confidential material from any organization.

## Why This Exists

Institutional work often begins as scattered context:

- rough notes
- meeting minutes
- task updates
- schedules
- guidelines
- reports
- feedback
- follow-ups

The goal of this project is to show a reusable structure for converting that context into:

- summaries
- action trackers
- responsibility maps
- checklists
- weekly reports
- dashboards
- follow-up paths

## Core Model

```text
Input -> Context -> Structure -> Responsibility -> Output -> Follow-up
```

This is not a finished product or a private institutional system. It is a public-safe structural model that other people can adapt for education teams, public offices, small organizations, NGOs, labs, departments, and knowledge-heavy operations.

## Modules

| Module | Purpose |
| --- | --- |
| `00-system-map` | Explains the overall workflow model and adaptation pattern. |
| `01-weekly-operations-report` | Converts scattered weekly updates into a structured operations report. |
| `02-meeting-minutes-to-action` | Converts rough meeting minutes into decisions, owners, deadlines, and follow-ups. |
| `03-notes-to-context` | Converts rough notes into reusable context cards. |
| `04-guideline-to-checklist` | Converts a guideline or policy note into an actionable checklist. |
| `05-workflow-tracker` | Tracks workstreams, status, blockers, and next actions. |
| `06-feedback-to-action` | Converts feedback or issues into triage summaries and action routing. |

## Example Transformation

```text
Raw note:
"Course material upload delayed. Faculty confirmation pending. Report needed Friday."

Structured action:
- Workstream: Course operations
- Issue: Upload delayed
- Owner: Academic coordination team
- Deadline: Friday
- Output: Weekly report update
- Follow-up: Confirm upload status and faculty approval
```

## Working Demo

Open [`demo/demo.html`](demo/demo.html) in a browser to see a small working dashboard that converts synthetic rough operations notes into structured actions, owners, deadlines, and status cards.

The demo uses:

- [`demo/sample-input.json`](demo/sample-input.json)
- [`demo/sample-output.json`](demo/sample-output.json)

It is intentionally lightweight: no backend, no external services, no private data.

## Privacy Boundary

This repository uses public-safe, synthetic examples only. It is intended to show workflow structure, not private institutional content.

See [PRIVACY.md](PRIVACY.md) for the data boundary used by this project.

## Adaptation

Use [ADAPTATION_GUIDE.md](ADAPTATION_GUIDE.md) to adapt this framework to your own team or institution.
