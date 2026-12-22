<div align="center">

# NyaySetu

**Accessible Legal AI & Civic-Tech Platform for India**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-000000?style=for-the-badge&logo=github&logoColor=white)](https://pulkitsobti04-hash.github.io/codenakshatra-nyaysetu/)
[![Hackathon](https://img.shields.io/badge/Code%20Nakshatra%20II-Top%2010%20National-10b981?style=for-the-badge)](#overview)
[![Node.js](https://img.shields.io/badge/Backend-Express%20%2B%20SQLite-339933?style=for-the-badge&logo=node.js&logoColor=white)](#architecture)

*Built for **Code Nakshatra II (Top 10 Nationally)** — a multilingual civic-tech web platform bridging everyday citizens, law students, and verified advocates through plain-language legal guidance, document drafting, and case workflows.*

</div>

---

## Overview

Legal jargon, procedural complexity, and language barriers make basic legal awareness inaccessible for millions of citizens across India. **NyaySetu** addresses this gap with a clean multilingual web interface backed by a modular **Node.js + Express + SQLite** REST API.

---

## Key Features

- **Interactive Legal Q&A:** Guided legal query intake designed for everyday Indian statutory and civic questions.
- **Legal Text Simplification:** Converts dense legal notices, clauses, and agreements into plain, actionable language.
- **Document Generation Workflows:** Structured legal draft templates ready for citizen review and adaptation.
- **Multilingual Accessibility:** Client-side localization engine (`Frontend/assets/js/translations.js`) for inclusive access across languages.
- **Student Review & Lawyer Discovery:** Connects citizen queries with law-student review queues and a searchable advocate directory.

---

## Architecture

```text
codenakshatra-nyaysetu/
├── index.html                        # Root redirect entry point for GitHub Pages
├── Frontend/
│   ├── index.html                    # Main NyaySetu web application
│   └── assets/
│       ├── css/styles.css            # Responsive UI styling
│       └── js/
│           ├── app.js                # Core interactive workflows & API integration
│           └── translations.js       # Multilingual string catalog
├── backend/
│   ├── server.js                     # Express application entry point
│   ├── config/database.js            # SQLite connection configuration
│   ├── models/db.js                  # Database bootstrap & query helpers
│   ├── routes/                       # healthRoutes, userRoutes, lawyerRoutes, queryRoutes, reviewRoutes
│   └── controllers/                  # Modular request handlers & response helpers
├── database/
│   └── schema.sql                    # Relational schema for users, lawyers, queries & reviews
└── package.json
```

---

## Local Setup

```bash
git clone https://github.com/pulkitsobti04-hash/codenakshatra-nyaysetu.git
cd codenakshatra-nyaysetu

npm install
npm start
```

- **Backend API:** Starts via `node backend/server.js` with SQLite persistence initialized from `database/schema.sql`.
- **Static Frontend Demo:** Open `Frontend/index.html` locally or visit the live deployment at **[pulkitsobti04-hash.github.io/codenakshatra-nyaysetu](https://pulkitsobti04-hash.github.io/codenakshatra-nyaysetu/)**.

---

## Author

**Pulkit Sobti** · [Portfolio](https://pulkit-sobti.vercel.app) · [GitHub](https://github.com/pulkitsobti04-hash)
