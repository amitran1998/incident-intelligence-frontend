# Incident Intelligence Frontend

Angular application for viewing service health, investigating incidents and reviewing AI-generated analysis.

## Responsibilities

- Display service health and incident summaries.
- Filter and paginate incidents.
- Show incident details, event timelines and trace IDs.
- Request AI analysis and present it as an unverified hypothesis.
- Provide demo controls for triggering simulator scenarios, if enabled by the backend.

The frontend must not implement incident detection rules or call the LLM directly. Those responsibilities belong to the backend.

## Technology

- Angular (use the version selected for this project)
- TypeScript
- RxJS and Angular signals where appropriate
- Angular Router
- Reactive Forms for filters and scenario controls
- HttpClient for backend communication

## Suggested structure

```text
src/app/
├── core/
│   ├── api/
│   ├── interceptors/
│   └── models/
├── features/
│   ├── dashboard/
│   ├── incidents/
│   ├── services/
│   └── simulator/
├── shared/
│   ├── components/
│   └── pipes/
└── app.routes.ts
```

## Main screens

1. **Overview:** service health, open incident count, error trend and latency trend.
2. **Incidents:** searchable/filterable incident table with severity and status.
3. **Incident detail:** summary, first/last seen, correlated events, trace IDs and AI analysis.
4. **Simulator:** local/demo-only scenario selector and run controls.

## API integration

Configure the backend base URL through Angular environment configuration. Do not hardcode production URLs.

Proposed endpoints:

| Method | Endpoint |
|---|---|
| GET | `/api/services/health` |
| GET | `/api/incidents` |
| GET | `/api/incidents/{id}` |
| PATCH | `/api/incidents/{id}/status` |
| POST | `/api/incidents/{id}/analysis` |
| POST | `/api/simulator/scenarios` |

Confirm the final endpoint ownership and payloads against the backend OpenAPI specification.

## Local setup

Prerequisites: Node.js and npm versions compatible with the selected Angular version.

```bash
npm install
npm start
```

If the generated Angular project uses a different script, check `package.json` and update this section.

## UI behaviour and quality

- Show loading, empty, success and error states.
- Use server-side pagination for incident lists.
- Format timestamps consistently in the user's local timezone while retaining UTC in API payloads.
- Make severity distinguishable without relying on colour alone.
- Keep AI output visually separate from confirmed telemetry.
- Do not expose secrets or provider credentials in browser code.

## Testing

```bash
npm test
```

Add tests for:
- Incident list filters and pagination.
- Loading and API error states.
- Incident status updates.
- Rendering of evidence and AI analysis.
- Scenario controls being unavailable when demo mode is disabled.

## MVP acceptance criteria

- Dashboard loads service health from the backend.
- Incident list supports basic filters.
- Incident detail shows related evidence.
- AI analysis is clearly labelled as advisory.
- The UI remains usable when the backend or AI provider is unavailable.
