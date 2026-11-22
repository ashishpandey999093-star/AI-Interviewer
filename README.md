# AI Interviewer (InterviewIQ.AI)

InterviewIQ.AI is a full-stack application for practicing job interviews. Choose a target role, experience level, and interview mode, optionally add a PDF resume, and answer AI-generated questions under a time limit. Review feedback after each answer and download a performance report when the interview ends.

## Features

- Technical and HR interviews tailored to a role and experience level.
- Optional resume analysis that extracts skills and projects from a text-based PDF of up to 5 MiB.
- A five-question interview prompt with progressive difficulty and per-question time limits.
- Browser speech synthesis, speech recognition, editable answers, and prerecorded interviewer avatars.
- Feedback and scores for correctness, communication, and confidence.
- Interview history, performance charts, and downloadable PDF reports.
- Google sign-in through Firebase, application JWT cookies, and session restoration.
- A credit balance with Razorpay checkout and profile details prefilled from the signed-in account.

## Application flow

```mermaid
flowchart TD
    A[Google sign-in] --> B[Load account and credits]
    B --> C[Choose role, experience, and mode]
    C --> D{Add a PDF resume?}
    D -->|Yes| E[Extract text and analyze skills with OpenRouter]
    D -->|Skip| F[Generate interview questions]
    E --> F
    F --> G[Answer timed questions by typing or dictation]
    G --> H[Receive feedback for each answer]
    H --> I[Finish and save average scores]
    I --> J[View history and export a PDF report]
```

New accounts receive 100 credits. Starting an interview deducts 50 credits through a conditional MongoDB update. The generation prompt requests five questions with difficulty levels of easy, easy, medium, medium, and hard, and the corresponding time limits are 60, 60, 90, 90, and 120 seconds.

Resume text is sent to OpenRouter for analysis and question generation. Submitted answer text is sent for evaluation. The interview document stores the resume context, questions, answers, and scores. Confidence and communication scores are AI evaluations of answer text.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 7, Tailwind CSS 4, Redux Toolkit, React Router, Axios, Motion |
| Backend | Node.js with ES modules, Express 5, MongoDB, Mongoose 9 |
| Authentication | Firebase Google sign-in and application JWT sessions |
| AI | OpenRouter with `openai/gpt-4o-mini` |
| Uploads and PDF extraction | Multer and PDF.js |
| Reports | Recharts, jsPDF, and jsPDF-AutoTable |
| Payments | Razorpay orders, checkout, and signature verification |

## Run locally

### Prerequisites

- Node.js 22.12 or newer and npm.
- A local MongoDB instance or a MongoDB Atlas connection.
- A Firebase project with Google authentication enabled.
- An OpenRouter API key with access to the configured model.
- Razorpay test credentials. The payment service initializes when the server starts.

### 1. Install dependencies

```bash
git clone https://github.com/ashishpandey999093-star/AI-Interviewer.git
cd AI-Interviewer
cd server
npm ci
cd ../client
npm ci
cd ..
```

### 2. Configure the server

Create `server/.env` and replace the placeholders.

```dotenv
PORT=8000
MONGODB_URL=mongodb://127.0.0.1:27017/interviewiq
JWT_SECRET=replace-with-a-long-random-secret
OPENROUTER_API_KEY=replace-with-your-openrouter-key
RAZORPAY_KEY_ID=replace-with-your-razorpay-test-key-id
RAZORPAY_KEY_SECRET=replace-with-your-razorpay-test-key-secret
```

For MongoDB Atlas, use your Atlas connection string and configure database credentials and network access. Set `PORT=8000` explicitly because the frontend's `ServerUrl` currently points to that port, while the server fallback is `6000`.

### 3. Configure the client

Create `client/.env` with the same Razorpay key ID used by the server.

```dotenv
VITE_RAZORPAY_KEY_ID=replace-with-your-razorpay-test-key-id
```

Firebase configuration currently lives in [client/src/utils/firebase.js](client/src/utils/firebase.js). Replace the configuration with your Firebase web app settings, enable the Google sign-in provider, and add `localhost` to the authorized domains.

### 4. Start the application

Run the backend from `server/` in one terminal.

```bash
cd server
npm run dev
```

Run the frontend from `client/` in another terminal.

```bash
cd client
npm run dev -- --strictPort
```

Open [http://localhost:5173](http://localhost:5173). Confirm the backend logs a successful MongoDB connection, sign in with Google, and select **Start Interview**. Use a browser with speech synthesis and speech-recognition support for the voice experience. Allow microphone access to dictate answers, or type them into the answer field.

## Project structure

```text
client/
  src/
    components/       Interview setup, voice interview, timer, PDF report
    pages/            Home, sign-in, history, pricing, report
    redux/            Account state
    utils/            Firebase initialization
server/
  config/             MongoDB connection and JWT creation
  controllers/        Authentication, interviews, reports, payments
  middlewares/        JWT/session checks and resume uploads
  models/             User, Interview, Payment
  routes/             Express API endpoints
  services/           OpenRouter and Razorpay integrations
  public/             Temporary resume uploads
```

## Data model

- **User** stores the name, unique email, credit balance, and token version.
- **Interview** references a user and embeds questions, answers, feedback, time limits, and individual scores. Completion saves the averaged scores.
- **Payment** references a user and stores the selected plan, amount, credits, Razorpay identifiers, and payment status.

A successful login increments the user's token version. Protected requests compare the JWT version against the stored version, which expires sessions from previous logins.

## API reference

Protected endpoints use the application `token` cookie. Axios requests include `withCredentials: true`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/google` | Find or create an account and issue its session cookie |
| GET | `/api/auth/logout` | Clear the session cookie |
| GET | `/api/user/current-user` | Restore the current account |
| POST | `/api/interview/resume` | Analyze multipart field `resume` containing a PDF |
| POST | `/api/interview/generate-questions` | Create an interview using role, experience, mode, and optional resume context |
| POST | `/api/interview/submit-answer` | Evaluate an answer using `interviewId`, `questionIndex`, `answer`, and `timeTaken` |
| POST | `/api/interview/finish` | Complete an interview and save its averaged scores |
| GET | `/api/interview/get-interview` | Retrieve the signed-in user's interview history |
| GET | `/api/interview/report/:id` | Retrieve an interview report |
| POST | `/api/payment/order` | Create a Razorpay order |
| POST | `/api/payment/verify` | Verify the checkout signature and apply purchased credits |

## Build and checks

Run these commands from `client/`.

```bash
npm run build
npm run lint
npm run preview
```

The build writes to `client/dist/`. Vite preview serves that build for local inspection. The backend can be started from `server/` with `node index.js`.

## Troubleshooting and configuration

- **API or CORS errors**. Run the client at exactly `http://localhost:5173` and the API at `http://localhost:8000`. The allowed origin is configured in `server/index.js`, and the frontend API URL is in `client/src/App.jsx`.
- **Google sign-in fails**. Check the Firebase configuration, authorized domains, Google provider settings, and popup permissions.
- **Resume analysis fails**. Use a text-based PDF within the upload limit and check the OpenRouter key and provider availability.
- **Dictation is unavailable**. Check microphone permissions and browser support. The answer field also accepts typed text.
- **Razorpay checkout fails**. Ensure both environments use the matching test key ID and that the server has the corresponding secret.
- **Lint reports errors**. The current code has outstanding hook-order, hook-dependency, and unused-variable findings. The lint command exposes them for follow-up.

For deployment, configure the public API URL, the exact allowed frontend origin, and session-cookie settings for your HTTPS domains. The backend login currently accepts the Google profile fields supplied by the frontend. Server-side Firebase ID-token verification and ownership checks on interview-ID endpoints are follow-up work before enabling public access to user data.
