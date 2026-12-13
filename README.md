<p align="center">
  <img src="docs/banner.svg" alt="FairShift" width="100%">
</p>

<p align="center">
  <a href="https://fairshift-smoky.vercel.app"><img alt="Live demo" src="https://img.shields.io/badge/Live_demo-fairshift--smoky.vercel.app-F2A900?style=for-the-badge&logo=vercel&logoColor=1B2A3A&labelColor=F7F8F5"></a>
</p>

<p align="center">
  <img alt="Node.js 22" src="https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white">
  <img alt="Gemini" src="https://img.shields.io/badge/Gemini-optional-1B2A3A?logo=googlegemini&logoColor=white">
  <img alt="Tests" src="https://img.shields.io/badge/tests-49_passing-0F6E64">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-4A5A6A">
</p>

FairShift is a workforce platform for shift-based industries such as construction, healthcare and campus facilities. Workers get an accurate record of their hours and pay, a safe channel to report hazards, and a way to give feedback without being identified. Employers get a single view of attendance, open safety issues, fatigue and attrition risk across their sites.

The worker app is built for the conditions these workers actually have: basic Android phones, unreliable 2G connections and limited reading time. It runs in English, Hindi, Tamil and Bengali, and every screen can be read aloud.

**Live demo:** [fairshift-smoky.vercel.app](https://fairshift-smoky.vercel.app). Sign in with any demo account on the login page (workers use PIN `1234`, employers use password `demo1234`).

| Worker home | Payslip | Anonymous feedback (Hindi) |
| :---: | :---: | :---: |
| <img src="docs/worker-home.png" width="250" alt="Worker home screen with shift button and fatigue warning"> | <img src="docs/worker-pay.png" width="250" alt="Itemised payslip"> | <img src="docs/worker-voice-hindi.png" width="250" alt="Anonymous feedback form in Hindi"> |

<img src="docs/employer-dashboard.png" alt="Employer dashboard">

## Features

### For workers

- **Shift check-in.** Workers scan a QR code displayed at the site, or enter its six-digit code. The code changes every minute and is signed by the server, so attendance cannot be marked from a forwarded photo.
- **Itemised payslips.** Overtime is calculated automatically (beyond 8 hours a day or 48 hours a week, paid at twice the hourly rate), and PF, ESI and advances are deducted. Each line shows hours and rate so it can be checked by hand. A worker can raise a pay query directly from the payslip.
- **Safety reporting.** Workers pick a hazard type and describe it by voice or text in their own language. Reports can be sent anonymously; the worker keeps a reference code to follow the status.
- **Anonymous feedback.** A weekly four-question survey on respect, safety, pay and workload. Responses are stored without any link to the worker, and results are shown to the employer only once at least three people have answered.
- **Skill passport.** Training and certifications verified by the employer, together with verified days and hours worked, available as a shareable link the worker can show a future employer.
- **Fatigue alerts.** Warnings for shifts longer than 10 hours, more than 48 hours in 7 days, less than 11 hours of rest between shifts, or 7 days without a day off.

### For employers

- **Report queue** ordered by status, severity and age. Critical reports with no response after 2 hours are marked overdue. Status updates and notes reach the worker in their own language.
- **Workforce overview** with hours, overtime and fatigue for each worker, and an attrition risk score that always lists the factors behind it (attendance decline, unresolved complaints, heavy overtime, fatigue, short tenure, low team morale).
- **Attendance trend** for the last 14 days and aggregated feedback scores with comments.
- **Weekly brief** summarising the three most important actions for the week.
- **Site check-in display** showing the current QR code and fallback code.

### Sector profiles

The same platform serves different workplaces. A sector profile sets the hazard categories a worker can report; pay, fatigue, feedback and skill records work the same way everywhere. The demo includes three organisations.

| | Construction | Hospital | Campus | Factory |
| --- | --- | --- | --- | --- |
| Demo organisation | Skyline Constructions | CityCare Hospital | Greenfield College | Profile only |
| Typical roles | Mason, bar bender, electrician | Sanitation, ward assistant, security | Housekeeping, electrician, gardener | Line operator |
| Hazard categories | Falls, electrical, machinery, heat, fire | Needle injury, infectious waste, violence, chemicals, wet floors | Electrical, wet floors, fire, chemicals | Machinery, chemicals, noise, fire |

## Architecture

```mermaid
flowchart LR
  W["Worker app"] -- "JSON over HTTPS" --> S
  A["Employer dashboard"] -- "JSON over HTTPS" --> S
  S["Node.js server<br/>routes.js"] --> D["Domain rules<br/>pay, fatigue, risk,<br/>feedback, check-in, issues"]
  S --> M[("Data store")]
  S -. "optional" .-> G["Gemini API"]
```

- Pay, fatigue and safety decisions are made by deterministic, unit-tested rules. Gemini is an optional layer that classifies free-text reports, translates supervisor notes and writes the weekly brief. If no API key is set or the model is unavailable, the application falls back to the rules and continues to work.
- The frontend uses no framework or build step. The complete worker app, including all four languages, is about 21 KB gzipped, and each screen loads with a single API request.
- The only runtime dependency is `qrcode`. Voice input, read-aloud, in-app QR scanning and dialogs use native browser APIs.
- Data is held in memory and seeded with demo organisations on start. The store is isolated in `src/store.js` so it can be replaced with a database.

## Security and privacy

- Secrets (`SESSION_SECRET`, `GEMINI_API_KEY`) are read from the environment; see `.env.example`.
- PINs and passwords are stored as salted scrypt hashes and compared in constant time. Accounts lock after five failed attempts.
- Sessions are HMAC-signed, HttpOnly, SameSite=Strict cookies that expire after 12 hours.
- State-changing requests must be JSON, which together with SameSite cookies prevents cross-site request forgery.
- A strict Content Security Policy, `nosniff`, `no-referrer` and HSTS headers are set on every response. The UI renders user text with `textContent` only.
- Every input has a length limit, request bodies are capped at 16 KB, and static file paths are checked against traversal.
- Workers cannot call employer endpoints, and employers can only read or change data in their own organisation.
- Text sent to Gemini is passed as quoted data, the response must match a fixed schema, and model output can never lower a severity set by the rules. Only anonymous aggregates are used for the weekly brief.

## Accessibility

Semantic HTML with labelled form controls, a skip link, visible focus states and full keyboard support. Status messages use `aria-live`, charts have screen-reader text, colour contrast meets WCAG AA, reduced-motion preferences are respected, and the page language updates with the selected language so screen readers pronounce it correctly.

## Getting started

Requires Node.js 22 or later.

```bash
npm install
SESSION_SECRET=any-long-random-string npm start
```

Open `http://localhost:8080`. Set `GEMINI_API_KEY` (from Google AI Studio) to enable AI classification, translation and briefs.

### Tests

```bash
npm test
```

The suite uses the built-in `node:test` runner and covers payroll and overtime rules, fatigue limits, attrition scoring, feedback anonymity, check-in token expiry and tampering, multilingual report triage, translation completeness, the Gemini integration against a mocked API, and end-to-end API behaviour including authentication, authorisation and input validation.

## Deployment

**Vercel.** Import the repository and add `SESSION_SECRET` (and optionally `GEMINI_API_KEY`) as environment variables. `vercel.json` routes all requests to the serverless handler in `api/index.js`.

**Docker or Google Cloud Run.** The included `Dockerfile` runs the server on port 8080.

```bash
gcloud run deploy fairshift --source . --region asia-south1 --allow-unauthenticated \
  --max-instances 1 --set-env-vars SESSION_SECRET=$(openssl rand -hex 32)
```

Because demo data is held in memory, run a single instance, or connect a database before scaling out.

## Project structure

```
api/index.js       serverless entry point
src/
  server.js        HTTP server, security headers, static files
  routes.js        API handlers
  security.js      hashing, sessions, login lockout
  store.js         in-memory data and demo seed
  ai.js            optional Gemini integration
  domain/          business rules (pay, fatigue, risk, feedback, check-in, issues)
public/            worker app, employer dashboard, skill passport page
test/              test suites
```

## Alignment with UN SDG 8

FairShift supports Sustainable Development Goal 8, Decent Work and Economic Growth, in particular target 8.5 (equal pay for work of equal value) through transparent payslips and statutory overtime, and target 8.8 (safe and secure working environments for all workers, including migrant workers) through hazard reporting, fatigue limits and anonymous feedback in workers' own languages.

## Roadmap

- Reporting by phone call (IVR) for workers without smartphones
- Offline queueing for sites without network coverage
- Persistent database storage
- Proof of wage payment on payslips
- Additional languages

## License

MIT
