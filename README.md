# Stagy — Internship & Student Skill Matching Platform

Stagy is a web application designed to connect students with internship opportunities. It provides separate experiences for students and companies, including internship discovery, applications, profile management, and application tracking.

> **Project status:** This repository contains the application source code. The MySQL database schema and production deployment configuration are not currently included. See the setup notes below before running the project.

## Features

### Student
- Create an account and sign in.
- Browse internship opportunities and view internship details.
- Save internships and submit applications.
- View and track submitted applications.
- Manage a student profile and upload a CV (PDF, DOC, or DOCX; maximum 10 MB).
- View internship matches and dashboard statistics.
- Receive and manage notifications.

### Company
- Create a company account and manage its profile.
- Create and manage internship offers.
- View applicants and internship applications.
- Update internship and application statuses.
- Receive and manage notifications.

## Technology stack

- **Frontend:** React, Vite, React Router, Axios, Tailwind CSS
- **Backend:** Node.js, Express
- **Database:** MySQL (`mysql2`)
- **Authentication:** JSON Web Tokens (JWT) and bcryptjs
- **File uploads:** Multer

## Repository structure

```text
Stagy/
├── backend/
│   ├── config/          # MySQL and upload configuration
│   ├── controllers/     # API controllers
│   ├── middleware/      # Authentication middleware
│   ├── routes/          # Express API routes
│   ├── server.js
│   └── .env.example
└── frontend/
    ├── public/
    └── src/
        ├── components/
        ├── pages/
        ├── assets/
        ├── App.jsx
        └── api.js
```

## Requirements

- Node.js 22 or later
- npm
- MySQL server

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/TurkiBader/Stagy.git
cd Stagy
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Copy `.env.example` to `.env` and fill in your local MySQL credentials and a private JWT secret:

```env
PORT=5000
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=your_database_name
DB_PORT=3306
JWT_SECRET=replace_with_a_long_random_secret
```

The database must already contain the tables and columns expected by the backend. The current repository does **not** yet include a SQL schema or migration file. The application code references these tables: `users`, `student_profiles`, `companies`, `internships`, `applications`, `saved_internships`, and `notifications`.

Start the API:

```bash
npm start
```

The API listens on `http://localhost:5000` by default. A simple health response is available at `http://localhost:5000/`.

### 3. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Vite prints the local development URL in the terminal (normally `http://localhost:5173`). The current frontend API client is configured to call `http://localhost:5000/api`.

## API overview

The Express API currently exposes these route groups:

| Route | Purpose |
|---|---|
| `/api/auth` | Registration and login |
| `/api/internships` | Browse, view, create, update status, and delete internship offers; company/applicant views |
| `/api/users` | Student/company profiles, matches, statistics, and CV upload/removal |
| `/api/applications` | Apply, list, save, update status, and withdraw applications |
| `/api/notifications` | List notifications and mark them as read |

Most routes require a valid JWT bearer token. Registration and login are public.

## Important notes

- Do not commit `.env` files, passwords, JWT secrets, uploaded CVs, or `node_modules`.
- The frontend currently uses a local backend URL. Update the API base URL and CV links before deploying to a hosted environment.
- A database schema/migration and automated test suite should be added before presenting this as a production-ready application.

## Author

**Bader Turki**  
GitHub: [@TurkiBader](https://github.com/TurkiBader)
