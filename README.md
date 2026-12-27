# HostelCare

**A simpler way to report hostel problems and keep track of what happens next.**

## Why I Started This Project

Small hostel problems can become frustrating when students don't know whom to contact or whether their complaint has been noticed. A leaking tap, a faulty switch or a cleaning issue may require multiple follow-ups before anything gets done.

I am building HostelCare to bring this process into one place. The idea is simple: students should be able to report a problem without confusion, and hostel wardens should have a clearer way to manage and resolve it.

## What I'm Building

- **Raise a complaint:** Students can describe an issue and submit it through the application.
- **Keep track:** Every complaint will have a status — Pending, In Progress or Resolved.
- **Manage complaints:** Wardens will be able to view complaints and update their progress.
- **AI-assisted support:** I plan to integrate Gemini API to suggest complaint categories and priority levels, helping make complaint management more organised.

## Technology I'm Working With

| Part | Technology |
|---|---|
| Frontend | React |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI Integration | Gemini API |
| Authentication | JWT |

## Project Structure

```text
HostelCare/
│
├── frontend/     # Student-facing application
├── backend/      # Server-side logic and APIs
├── .gitignore
└── README.md
```

## Getting Started

### Requirements

- Node.js (LTS version)
- npm
- Git
- Visual Studio Code

### Clone the project

```bash
git clone https://github.com/jatin-pathak01/HostelCare.git
cd HostelCare
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Backend

Open a separate terminal:

```bash
cd backend
npm install
npm run dev
```

*Note: These commands will be ready to use once the frontend and backend application files and their package configurations have been added.*

### Environment Variables

A `.env` file will be required in the backend directory for configuration:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=your_secret_key
```

Use your own credentials. Keep `.env` private and never push it to GitHub.

## Current Progress

This project is currently in its initial development stage. I am setting up the project structure and will gradually build the frontend, backend, database connection and AI-assisted features.

## What's Next

1. Build the complaint submission interface.
2. Create backend APIs for managing complaints.
3. Connect MongoDB.
4. Add student and warden authentication.
5. Integrate AI-assisted categorisation and priority suggestions.

---

*Built as part of the TBI-GEU Winter Internship Program 2026 — AI-Assisted Full Stack Web Development.*