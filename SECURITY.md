# Security policy

## Scope

Incident Compass is a static, browser-only application. It has no server, database, analytics, or network API. Notes are stored in the browser's `localStorage` and should be treated as sensitive operational data.

## Reporting a concern

Please open a private security advisory on the GitHub repository for vulnerabilities that could expose user-entered incident notes. For general bugs, open a public issue with reproduction steps and avoid including confidential incident details.

## Safe usage

- Use a trusted, personal browser profile for sensitive incidents.
- Clear the workspace after exporting a postmortem from a shared device.
- Verify exported Markdown before sharing it outside the response team.
- Keep the app served over HTTPS when hosted publicly.
