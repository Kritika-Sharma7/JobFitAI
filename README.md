# JobFitAI

<div align="center">
<img src="docs/jobfit-banner.svg" width="100%" alt="JobFitAI — career intelligence" />
</div>

`React` · `Vite` · `Express` · `MongoDB` · `OpenAI SDK`

A full-stack project designed to help job seekers compare their résumé with a job description, identify skill gaps and receive actionable résumé suggestions.

**Status:** In development. Feature status below reflects existing project documentation; runtime behavior has not been independently tested.

## Features

| Documented as implemented | In progress |
| --- | --- |
| Résumé and job description analysis | Résumé upload and parsing |
| Job fit score | Improved scoring logic |
| Skills match and gap breakdown | Authentication and role-based access |
| Résumé bullet suggestions | Error handling and UI refinements |
| API-driven backend and results dashboard | Edge-case testing |

## Conceptual architecture

```mermaid
flowchart TD
 A[Resume and job description] --> B[React interface]
 B --> C[Express REST API]
 C --> D[Analysis services]
 D --> E[Job fit score]
 D --> F[Skills gap analysis]
 D --> G[Resume suggestions]
 E --> H[Results dashboard]
 F --> H
 G --> H
```

The diagram illustrates the documented analysis workflow, not a verified runtime trace.

## Technology stack

| Layer | Dependencies verified in package manifests |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, Axios |
| Visualization | Three.js, React Three Fiber, Framer Motion |
| Backend | Node.js, Express 5, Mongoose |
| AI and document tooling | OpenAI SDK, pdf-parse, Mammoth, Multer |

## Local development

Clone the repository:

```bash
git clone https://github.com/Kritika-Sharma7/JobFitAI.git
cd JobFitAI
```

Backend (first terminal):

```bash
cd backend
npm install
npm run dev
```

Frontend (second terminal, from repository root):

```bash
cd frontend
npm install
npm run dev
```

Configure the required backend environment variables before starting the server. Database and API credentials must remain private. The commands match the package scripts; complete environment configuration and startup have not been tested.

## Why JobFitAI?

The project explores role-specific résumé analysis rather than generic feedback, with an emphasis on practical improvements and clean full-stack architecture. Its fit score is an application estimate, not a guarantee of ATS results or hiring outcomes.

## Feedback

[Open an issue](https://github.com/Kritika-Sharma7/JobFitAI/issues)

---

<div align="center"><sub>KS / DIGITAL LAB · DESIGNED TO LEARN. BUILT TO CREATE.</sub></div>
