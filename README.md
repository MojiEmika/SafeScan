# SafeScan — Website Security Checker 🛡️

SafeScan is a web application that scans a website for common security problems and turns the results into an easy-to-read **A–F security grade**, mapped to the **OWASP Top 10 (2025)**, with recommendations on what to fix.

> Team project — Suranaree University of Technology (SUT)

## Features

- **Website scan** — enter a domain and SafeScan runs three security tools against it:
  - **Nmap** — open ports and exposed services
  - **SSLyze** — SSL/TLS configuration (expired or untrusted certificates, old TLS versions, known vulnerabilities)
  - **OWASP ZAP** (baseline scan, run in Docker) — web application alerts
- **A–F grading** — findings are mapped to OWASP Top 10 categories and scored with penalties (e.g. Injection −25, Authentication Failures −20); Broken Access Control is an automatic **F**
- **Quick public scan** — try a scan from the home page without an account
- **Dashboard** — overview statistics of your scans
- **Scan history & result pages** — detailed results per scan
- **Compare** two scans side by side to see what improved
- **My Websites** — save the sites you manage
- **Accounts** — register / login with JWT, change password

## Tech Stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS 4, React Router 7, Zustand, Axios, Lucide icons |
| Backend | Node.js, Express 5 (REST API) |
| Database | MySQL (`mysql2`, connection pool) |
| Auth | JWT, bcrypt |
| Security tools | Nmap, SSLyze, OWASP ZAP (Docker) |

## How it works

```
React (Vite)  ──HTTP/JSON──▶  Express API  ──▶  MySQL
                                  │
                                  ├─ nmap      (ports / services)
                                  ├─ sslyze    (SSL/TLS)
                                  └─ docker → OWASP ZAP baseline
                                  ▼
                     OWASP Top 10 mapping → score → A–F grade
```

Security notes in the code: the target domain is validated before it is passed to any command, and tools are started with `execFile` (no shell) with timeouts to prevent command injection and hanging scans.

## My Role

<!-- ตรวจ/แก้ให้ตรงกับงานที่ทำจริงก่อน push -->

I worked on the **software development** side of the team, while a teammate focused on the security side (scan criteria and OWASP mapping):

- _TODO: e.g. built the React pages (dashboard, scan, history, compare, …)_
- _TODO: e.g. built the Express API, MySQL integration and JWT login_
- _TODO: e.g. connected the frontend to the API with Axios and Zustand_

## Project Structure

```
.
├── backend/                 # Express API
│   └── src/
│       ├── App.js           # Server entry
│       ├── config/db.js     # MySQL connection pool
│       ├── controllers/     # authController, scanController (scan + grading logic)
│       └── routes/          # /api/auth, /api/scan
└── SafeScan/                # React + Vite frontend
    └── src/
        ├── pages/           # home, auth, dashboard pages
        ├── components/      # layout & shared components
        └── store/           # Zustand stores (auth, scan)
```

## Getting Started

### Prerequisites

- Node.js (LTS) and MySQL
- [Nmap](https://nmap.org), Python with `pip install sslyze`, and [Docker](https://www.docker.com) (for OWASP ZAP: `docker pull zaproxy/zap-stable`)

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env      # then fill in your MySQL and JWT values
npm run dev               # http://localhost:5000
```

### 2. Database

Create a MySQL database with the name you set in `DB_NAME` and import the schema.

### 3. Frontend

```bash
cd SafeScan
npm install
npm run dev               # open the URL Vite prints
```

## Disclaimer

Only scan websites you own or have permission to test.
