# InterviewPrep AI

**Know your gaps. Get a plan. Walk in ready.**

[Live Demo](https://interview-prepai-saas.vercel.app)

![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=flat-square&logo=google&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-blue?style=flat-square)

InterviewPrep AI compares your profile against a job description and tells you where you fall short. It then generates a 30-day study roadmap, tailored technical and behavioral interview questions with model answers, and a single-page ATS-friendly PDF resume.

## What You Get

Submit your resume (PDF), a short self-description, and the job description. The app returns a report containing:

| Output | Details |
| :-- | :-- |
| **Match score** | A 0 to 100 score for how well your profile fits the role. |
| **Skill gaps** | Missing skills ranked by severity: high, medium, or low. |
| **30-day roadmap** | A day-by-day plan that targets each gap, from Day 1 to Day 30. |
| **Interview questions** | Technical and behavioral questions, each with the interviewer's intent and a model answer. |
| **ATS resume** | A single-page A4 PDF resume, ready to preview and download. |

## The 30-Day Roadmap

| Days | Focus |
| :-- | :-- |
| 1 to 7 | Core foundations and high-severity gaps |
| 8 to 15 | Medium-severity gaps and hands-on practice |
| 16 to 22 | Advanced architecture, system design, and mini-projects |
| 23 to 28 | Testing, low-severity gaps, and behavioral (STAR) preparation |
| 29 to 30 | Full mock interview and portfolio polish |

## How It Works

```mermaid
flowchart LR
    A["Resume PDF + self-description + job description"] --> B["Extract text and validate input"]
    B --> C["Gemini analysis"]
    C --> D["Match score, skill gaps, roadmap, questions"]
    D --> E[("MongoDB")]
    D --> F["Generate resume HTML"]
    F --> G["Puppeteer renders single-page PDF"]
    G --> H["Preview and download"]
```

1. **Ingest:** Multer receives the uploaded resume and `pdf-parse` extracts its text.
2. **Validate:** Zod schemas validate the input and the structured AI output.
3. **Analyze:** Google Gemini scores the match, ranks the gaps, and builds the roadmap and questions. If one model fails, the service falls back to the next (`gemini-3.5-flash-lite`, `gemini-flash-latest`, `gemini-2.5-flash`).
4. **Store:** Reports are saved in MongoDB under the signed-in user.
5. **Render:** Puppeteer prints the resume as a single A4 page (page range 1, 8mm margins) so it stays ATS-compliant.
6. **Deliver:** The PDF is sent as a Base64 data URL, so it can be previewed and downloaded without temporary files.

## Tech Stack

| Layer | Technology |
| :-- | :-- |
| Frontend | React 19, Vite, React Router v7, Axios, SCSS |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| AI | Google Gemini |
| PDF | Puppeteer (headless Chromium) |
| File handling | Multer, pdf-parse |
| Validation | Zod |
| Auth | JWT, bcrypt |
| Deployment | Vercel (frontend) |

## Project Structure

```
interview-prepAI-saas/
|-- backend/
|   |-- src/
|   |   |-- config/          # Runtime configuration
|   |   |-- controllers/     # auth.controller.js, interview.controller.js
|   |   |-- db/              # MongoDB connection
|   |   |-- middlewares/     # auth.middleware.js, file.middleware.js (Multer)
|   |   |-- models/          # user, interviewReport, blacklist
|   |   |-- routes/          # auth.routes.js, interview.routes.js
|   |   |-- services/        # ai.service.js (Gemini + Puppeteer)
|   |   +-- app.js           # Express app and middleware stack
|   |-- .env.example         # Environment template
|   |-- package.json
|   +-- server.js            # Server entry point (port 3001)
|-- frontend/
|   |-- public/              # Favicon and icons
|   |-- src/
|   |   |-- features/
|   |   |   |-- auth/        # Login, register, protected routes, useAuth hook
|   |   |   +-- interview/   # Dashboard, report viewer, useInterview hook, styles
|   |   |-- App.jsx
|   |   |-- app.routes.jsx   # Client-side routes
|   |   |-- main.jsx
|   |   +-- style.scss       # Global design system
|   |-- index.html
|   |-- package.json
|   +-- vite.config.js
|-- vercel.json
+-- README.md
```

## Getting Started

### Prerequisites

- Node.js 18 or higher
- MongoDB 6 or higher (local instance or MongoDB Atlas)
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

Puppeteer downloads Chromium automatically during `npm install`.

### 1. Clone the repository

```bash
git clone https://github.com/harinaathb/interview-prepAI-saas.git
cd interview-prepAI-saas
```

### 2. Start the backend

```bash
cd backend
npm install
cp .env.example .env
```

Fill in `.env`:

```ini
PORT=3001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

Then run:

```bash
npm start
```

The API runs at `http://localhost:3001`.

### 3. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Environment Variables

| Variable | Required | Description |
| :-- | :-: | :-- |
| `PORT` | Yes | Port for the Express server (default `3001`) |
| `MONGO_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret used to sign JWTs |
| `API_KEY` | Yes | Google Gemini API key |
| `GEMINI_MODEL` | Yes | Primary Gemini model to use |

## API Reference

All interview routes require authentication.

### Authentication

| Method | Endpoint | Description |
| :-: | :-- | :-- |
| `POST` | `/api/auth/register` | Create an account (password hashed with bcrypt) |
| `POST` | `/api/auth/login` | Sign in; returns a JWT in an HTTP-only cookie and in the response body |
| `GET` | `/api/auth/logout` | Clear the cookie and blacklist the token |
| `GET` | `/api/auth/get-me` | Return the signed-in user |

### Interview Reports

| Method | Endpoint | Description |
| :-: | :-- | :-- |
| `POST` | `/api/interview/` | Submit resume PDF, self-description, and job description; returns a full report |
| `GET` | `/api/interview/` | List all of your reports |
| `GET` | `/api/interview/report/:interviewId` | Get one report with its roadmap and question bank |

### Resume PDF

| Method | Endpoint | Description |
| :-: | :-- | :-- |
| `POST` | `/api/interview/resume/pdf/:interviewReportId` | Generate the single-page ATS resume |
| `GET` | `/api/interview/resume/pdf/:interviewReportId` | Stream the generated PDF for viewing or download |

## Security

- **Tokens:** JWTs are signed with HS256 and sent as secure HTTP-only cookies or in the Authorization header.
- **Logout:** Signing out stores the token in a `Blacklist` collection in MongoDB, with automatic expiry, so it cannot be reused.
- **Passwords:** Hashed with salted bcrypt before storage.
- **Data isolation:** Every query is scoped to the authenticated user (`req.user._id`), so users only see their own reports and resumes.
- **Secrets:** `.env` is git-ignored. Never commit API keys or database credentials.

## Troubleshooting

| Problem | Solution |
| :-- | :-- |
| Puppeteer fails to launch Chromium | Reinstall dependencies, or install the system libraries Chromium needs on your OS. |
| Cannot connect to MongoDB | Check `MONGO_URI`, and whitelist your IP address if you use Atlas. |
| AI requests fail | Verify `API_KEY` and confirm the model in `GEMINI_MODEL` is available to your key. |
| Frontend cannot reach the API | Make sure the backend is running on port 3001 and that CORS and cookie settings match your frontend URL. |
| Signed out unexpectedly | Your token may have expired or been blacklisted. Sign in again. |

## License

Distributed under the ISC License.
