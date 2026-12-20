# Incident Compass

Incident Compass is a calm, local-first incident response workspace for small engineering teams. It helps responders capture facts in sequence, quantify SLO error-budget burn, assign follow-through, and export a blameless postmortem draft.

## Why it is useful

Incident response is cognitively expensive. The tool keeps the active room focused on four high-value jobs: describe the user impact, preserve the timeline, make the budget visible, and turn learning into owned actions.

## Features

- **Signal capture:** title, severity, start time, and user-visible summary.
- **SLO burn-rate math:** impact minutes divided by monthly error-budget minutes with safe/watch/act thresholds.
- **Factual timeline:** time-ordered events with safe DOM rendering and local persistence.
- **Action ownership:** track follow-up work by owner and completion state.
- **Postmortem export:** generate and download a Markdown draft without sending data anywhere.
- **Privacy by design:** no backend, analytics, cookies, or third-party APIs; data stays in `localStorage`.
- **Responsive, accessible UI:** semantic controls, labels, keyboard-friendly tabs, and mobile layout.

## Run locally

Open `index.html` directly, or serve the folder with any static server:

```bash
npx serve .
```

## Validation

The GitHub Actions workflow runs JavaScript syntax checks and verifies the required static assets on every push and pull request. GitHub Pages deployment runs from `main` after validation passes.

## Security notes

Incident notes may contain sensitive operational details. This app deliberately stores them only in the current browser profile. Do not use a shared device, and clear the workspace after exporting if the incident is confidential. User-entered text is escaped before being inserted into the DOM.

## License

MIT
