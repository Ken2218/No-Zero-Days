# No Zero Days! (NZD)
### A Process-Based, Point-and-Click Payroll Simulator for Grade 12 ABM Learners

[![React](https://img.shields.io/badge/Frontend-React%2019%20%7C%20TypeScript-61dafb?logo=react&logoColor=black)](https://nozerodays.vercel.app)
[![Spring Boot](https://img.shields.io/badge/Backend-Spring%20Boot%203.x%20%7C%20Java%2017%20LTS-6db33f?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Database](https://img.shields.io/badge/Database-MySQL%208.0%20%7C%20HikariCP-4479a1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Deployment](https://img.shields.io/badge/Deployed-Vercel%20%2B%20Railway-000000?logo=vercel&logoColor=white)](https://nozerodays.vercel.app)
[![Testing](https://img.shields.io/badge/QA-Playwright%20%7C%20Newman%20%7C%20k6-orange?logo=testinglibrary&logoColor=white)](qa/)
[![License](https://img.shields.io/badge/Academic-CIT--U%20Senior%20Capstone%202-maroon)](https://www.cit.edu/)

---

## 🏛️ Academic & Project Information
* **Institution:** Cebu Institute of Technology – University (CIT-U)
* **College:** College of Computer Studies (CCS)
* **Program:** Bachelor of Science in Information Technology (BSIT)
* **Course:** Senior Capstone Project 2 (IT332)
* **Team Code:** `2526-sem2-it332-23`
* **Team Members:**
  * **Maluto, John Lloyd**
  * **Belen, Gyrald Migel**
  * **Bargamento, Julius Jr.**
  * **Medil, Belden Jr.**
  * **Alicaba, Kenneth S.**
* **Adviser:** Faculty Research Adviser, College of Computer Studies

---

## 🌟 Live System Endpoints
| Component | Deployment Host / Access URL | Status | Network Protocol |
| :--- | :--- | :---: | :---: |
| **Production Web Application** | [https://nozerodays.vercel.app](https://nozerodays.vercel.app) | **Live / Stable** | HTTPS / TLS 1.3 |
| **Production REST API Gateway** | `https://no-zero-days-production.up.railway.app/api` | **Active** | HTTPS / JSON |
| **Local Development API** | `http://localhost:8080/api` | **Active** | HTTP / REST |
| **Public GitHub Repository** | [https://github.com/beldencmediljr/No-Zero-Days.git](https://github.com/beldencmediljr/No-Zero-Days.git) | **Public** | Git / HTTPS |

---

## 📖 Project Overview

### The Problem
In the Grade 12 Accountancy, Business, and Management (ABM) curriculum, mastering Philippine payroll computation is an essential competency. However, classroom instruction relies primarily on:
1. **Passive Paper Worksheets:** Static, repetitive exercises that fail to engage learners or simulate real-world document navigation.
2. **Pre-Automated Enterprise Software (e.g., QuickBooks):** Automatically computes outputs, depriving students of the **cognitive friction** needed to understand underlying mathematical and legal formulas.
3. **Multiple-Choice Quizzes:** Measure rote memorization rather than spatial artifact analysis and error detection.

### The Solution: No Zero Days! (NZD)
**No Zero Days!** is a browser-based, process-driven 2D point-and-click payroll simulation game. Assuming the role of a **Junior Payroll Auditor**, learners navigate an interactive office canvas to cross-reference noisy financial artifacts (biometric logs, employee contracts, holiday calendars, and contribution brackets).

```
                      COGNITIVE TASK ANALYSIS PIPELINE
 ┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
 │  1. EXTRACTION  │ ──► │ 2. NOISE FILTER  │ ──► │  3. CALCULATION  │ ──► │   4. SYNTHESIS   │
 │ Spatial Search  │     │ Trap Red Herring │     │ Interactive Math │     │ Master Boardroom │
 │ of Documents    │     │ Decoy Variables  │     │ Docked Keypad    │     │ Net Verification │
 └─────────────────┘     └──────────────────┘     └──────────────────┘     └──────────────────┘
```

### Core Pedagogical & Technical Mechanics
* **Sequential Locking:** Progress unlocks strictly phase-by-phase (Phases 1–7), eliminating cognitive overload.
* **Contextual Red Herring Filtering:** Embeds realistic distractor variables (e.g., Uniform Allowance, Early Arrival minutes, Spouse Loans) forcing learners to evaluate labor rules rather than blind number-crunching.
* **Infinite Drill Remedial Engine:** Incurring 3 strikes on an atomic step triggers a scenario reset with newly randomized seed parameters, preventing peer answer-sharing.
* **Re-Audit Practice Runs & Speed Rankings:** Allows completed learners to replay fresh payroll scenarios with automated timers to demonstrate procedural fluency ($\ge 40\%$ speed reduction).
* **Anti-Tampering `ScenarioSnapshot`:** Submissions evaluate solely against server-locked database records; DOM or memory alterations are nullified.
* **Responsive Viewport Reflow (`FR-UI-01`):** Automatically collapses viewports $< 768\text{px}$ into a single-column layout with docked bottom-sheet calculator drawers for Android tablets and smartphones.

---

## 🔑 Pre-Seeded Evaluation Credentials

The database has been seeded with verified evaluation personas (`qa/seeds/seed_test_data.sql`):

| Role | Username / Identifier | Password | Access / Permissions |
| :--- | :--- | :--- | :--- |
| **O&M Teacher / Instructor** | `teacher.test@gmail.com` | `FacultySecure#2026` | Room creation, waiting lobby launch, live class matrix, Excel grade export |
| **Student Persona 1** | `20-101` | `StudentPassword@123` | Room join, 7-phase simulation, calculator, mission log |
| **Student Persona 2** | `2022-10492` | `StudentPassword@123` | Multi-student concurrency testing & classroom leaderboard |
| **Student Persona 3** | `2022-10493` | `StudentPassword@123` | Multi-student concurrency testing |
| **Active Test Room** | Code: **`NZD784`** | — | Cohort: *12-ABM-DIAMOND Senior Payroll Simulation* |

---

## 🎮 Step-by-Step Evaluator Walkthrough

1. **Teacher Room Orchestration:**
   * Open [https://nozerodays.vercel.app](https://nozerodays.vercel.app) in **Browser Tab 1**.
   * Click **Teacher Portal**, log in with `teacher.test@gmail.com` / `FacultySecure#2026`.
   * On the dashboard, view active room `NZD784` (or create a new room).
2. **Student Simulation Run:**
   * Open an Incognito window or **Browser Tab 2**.
   * Click **Student Login**, authenticate with Student Number `20-101` and password `StudentPassword@123`.
   * Enter Room Code `NZD784` and click **Join Room** (student enters the waiting lobby).
3. **Session Synchronization:**
   * In Tab 1 (Teacher), click **Start Room Session**.
   * Tab 2 (Student) automatically transitions into **Phase 1: Basic Gross Pay**.
4. **Interactive Audit & Red Herring Trap:**
   * In Phase 1, extract Daily Rate (₱650.00) and Days Present (12).
   * Notice that submitting the ₱2,000.00 Rice Subsidy triggers the **Red Herring Trap** and re-rolls problem variables.
   * Progress sequentially through Tardiness (Phase 2), Overtime (Phase 3), Holiday Pay (Phase 4), SSS (Phase 5), PhilHealth (Phase 6), and Master Tribunal (Phase 7).
5. **Classroom Analytics & Report Export:**
   * Return to Tab 1 (Teacher) and click **Export Classroom Grade Sheet (.xlsx)**.
   * Open the downloaded Excel workbook generated by Apache POI to inspect student completion times, strikes, and scores.

---

## 🧮 7-Phase Statutory Payroll Calculation Matrix

| Phase | Payroll Module | Governing Legal Standard | Key Formula & Scaffolding | Red Herring Decoy Trap |
| :---: | :--- | :--- | :--- | :--- |
| **P1** | **Basic Gross Pay** | Standard Wage Formula | $\text{Gross} = \text{Daily Rate} \times \text{Days Worked}$ | Rice Subsidy / Uniform Allowance |
| **P2** | **Biometric Tardiness** | Per-Minute Deduction | $\text{Rate/min} = \frac{\text{Daily Rate}}{8 \times 60}$ | 15-min early arrival (no late offsetting) |
| **P3** | **Overtime Computation** | DOLE Labor Code Art. 85 & 87 | $\text{Hourly} \times 1.25 \times \text{OT Hours}$ | Mandatory 1-hr unpaid meal deduction |
| **P4** | **Holiday Premium Pay** | DOLE Holiday Pay Standard | $\text{Daily Rate} \times 2.0$ (Regular Holiday) | 1.30× Special Non-Working Day multiplier |
| **P5** | **SSS Contributions** | RA 11199 (Social Security Act) | 5% Employee Share bracket lookup | 10% Employer Share & Spouse Loan |
| **P6** | **PhilHealth Deductions**| RA 11223 (Universal Health Care)| 2.5% Employee Share (Base Salary) | Non-taxable Rice Subsidy in wage base |
| **P7** | **Master Tribunal Synthesis**| RA 9504 Minimum Wage Exemption| $\text{Net} = \text{Gross} - \text{Total Deductions}$ | Pre-tax deduction confusion |

---

## 🛠️ System Architecture & Tech Stack

```text
No-Zero-Days/
├── backend/                              # Spring Boot 3 (Java 17 LTS) REST API
│   ├── src/main/java/com/NoZeroDays/backend/
│   │   ├── common/
│   │   │   ├── auth/                     # PasswordHasher (PBKDF2) & AuthInterceptor
│   │   │   ├── controller/               # RoomController, ValidationController, AuthController
│   │   │   ├── dto/                      # ValidationRequest, ValidationResponse, LoginRequest
│   │   │   ├── model/                    # ScenarioSnapshot, AttemptLog, StudentProfile, Room
│   │   │   └── service/                  # AuthService, ValidationService, EmailReportService
│   │   ├── phase1/ through phase7/       # Statutory Payroll Validation Services (Phases 1–7)
│   │   └── BackendApplication.java       # Spring Boot Application Entry Point
│   └── src/main/resources/
│       └── application.properties        # HikariCP pool=20, MySQL connection, Port 8080
├── frontend/                             # React TypeScript Single-Page Application
│   ├── src/
│   │   ├── components/                   # Guided Ledgers, Office Canvas, Calculator, Modals
│   │   ├── config.ts                     # Dynamic API Base URL resolver
│   │   └── styles/room-base.css          # Responsive viewport reflow & docked drawer styles
│   └── package.json                      # react-scripts 5.0.1, TypeScript 4.9+
├── qa/                                   # Automated Quality Assurance Suite
│   ├── postman/                          # Postman v2.1 Collection & Newman test harness
│   ├── seeds/                            # seed_test_data.sql (PBKDF2 pre-seeded test personas)
│   ├── e2e/                              # Playwright automated student journey test scripts
│   └── load-testing/                     # k6 concurrency scripts & Apache JMeter (.jmx) plans
└── README.md                             # Complete Engineering & Setup Manual
```

### Core Technologies
* **Frontend:** React 19, TypeScript, Scoped Modular CSS, Create React App (`react-scripts 5.0.1`).
* **Backend:** Java 17 LTS, Spring Boot 3.x, Spring Data JPA / Hibernate.
* **Security:** PBKDF2 with HMAC-SHA256 (100,000 iterations), 256-bit Hex Session Tokens, Constant-Time Hash Verification.
* **Reporting:** Apache POI 5.x for styled binary spreadsheet generation (`.xlsx`).
* **Database:** MySQL 8.0 with HikariCP Connection Pooling (`max-pool-size=20`).
* **Testing:** Newman (Postman API), Playwright (E2E Journey), k6 (50-VU Concurrency), Apache JMeter (11,000 Samples).

---

## 💻 Local Installation & Setup Guide

### Prerequisites
* **Java Development Kit (JDK):** Version 17 LTS ([Eclipse Temurin / OpenJDK](https://adoptium.net/))
* **Node.js & npm:** Node.js v18.x or v20.x ([Node.js Downloads](https://nodejs.org/))
* **Database:** MySQL Server 8.0+ running on port `3306`
* **Git:** Git CLI

---

### Step 1: Clone Repository
```bash
git clone https://github.com/beldencmediljr/No-Zero-Days.git
cd No-Zero-Days
```

### Step 2: Database Provisioning
Log in to your local MySQL instance and execute:
```bash
# Create database
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS nozerodays_db;"

# Seed pre-configured evaluation accounts and reference scenarios
mysql -u root -p nozerodays_db < qa/seeds/seed_test_data.sql
```
*(Note: Spring Boot's `application.properties` includes `createDatabaseIfNotExist=true` and Hibernate `ddl-auto=update` for automated provisioning).*

### Step 3: Run Backend Service (Terminal 1)
```bash
cd backend
./mvnw spring-boot:run
```
*Backend initializes on `http://localhost:8080/api` with HikariCP connection pool.*

### Step 4: Run Frontend Client (Terminal 2)
```bash
cd ../frontend
npm install
npm start
```
*Client compiles and mounts automatically on `http://localhost:3000`.*

---

## 🧪 Automated Testing & Verification Suite

To run the automated verification suites:

### 1. Newman API Integration Suite (11 Test Cases)
```bash
newman run "qa/postman/NoZeroDays_API_Collection.json" -e "qa/postman/staging_env.json"
```

### 2. Playwright E2E Full Student Journey (All 7 Phases)
```bash
cd frontend
npx playwright test ../qa/e2e/e2e-student-journey.spec.ts --headed
```

### 3. k6 Concurrency Harness (50 Virtual Users)
```bash
k6 run qa/load-testing/k6-load-test.js
```

---

## 👥 Contributors & Git Refactoring Log

This repository reflects rigorous architectural refactoring to eliminate technical debt and ensure sub-200ms latency:
* `e1bff62` — fix(dashboard): resolve NonUniqueResultException dropping re-audit students
* `80c66a0` — fix: count completed re-audits in room dashboard student completion status
* `7617cc7` — fix: allow public and authenticated access to reaudit rankings leaderboard
* `74568a6` — fix(frontend): move useEffect to top level of MissionLog to satisfy react-hooks
* `98dfc6c` — fix: resolve Phase 3 Step 6 submission lock, scenario mismatch bug, auto-scroll
* `84e76a4` — fix: resolve excel export crash with safe phase indexing, headless fonts
* `ccc7022` — feat: token auth, student credential upgrade, and room-join progress reset
* `230ece1` — fix: drill barrier completion, validation hardening, session authority

---

## 📄 License & Declaration
This software is developed for the **Senior Capstone 2 Project (IT332)** at **Cebu Institute of Technology – University (CIT-U)**.  
All Philippine labor formulas conform to the **DOLE Labor Code of the Philippines** and **BIR / SSS / PhilHealth** statutory schedules.  
© 2026 Group No Zero Days. All Rights Reserved.
