# FlowSync HR
## Product Requirements Document
**Enterprise-grade HR Management Platform — Zero-Cost Production Architecture**

### Document Information
| Field | Value |
| --- | --- |
| **Document Version** | v2.0 |
| **Release Date** | April 2026 |
| **Status** | Final Draft |
| **Industry** | Technology / SaaS |
| **Prepared By** | Product Team |
| **Reviewed By** | Engineering Lead |
| **Classification** | Confidential |
| **Pages** | ~55 |

---

## 01 Executive Summary
FlowSync HR is a cloud-native, enterprise-grade Human Resource Management System (HRMS) designed to digitize and automate the complete employee lifecycle within technology-sector organizations. The platform consolidates attendance tracking, leave management, payroll processing, field staff monitoring, and HR analytics into a single, unified interface — accessible from any device, anywhere in the world.

Built on a zero-cost, production-ready technology stack (SvelteKit, Hono.js, Supabase PostgreSQL, Cloudflare Workers), FlowSync HR eliminates the operational overhead of traditional HR software while delivering enterprise-level security, multi-tenancy, and real-time capabilities. The system is designed to serve organizations ranging from 50 to 10,000+ employees without infrastructure cost escalation in early growth stages.

### 1.1 Problem Statement
Organizations in the technology sector face significant challenges with fragmented HR tooling: attendance tracked in spreadsheets, leave requests managed via email, and payroll calculated with manual overrides. These inefficiencies lead to payroll errors (industry average: 1-8% error rate), compliance risks, and employee dissatisfaction. FlowSync HR addresses this by providing a fully automated, compliant, and integrated platform.

### 1.2 Product Vision
To be the leading zero-cost, open-architecture HR platform for growing technology companies — where every HR operation from hire to retire is automated, auditable, and accessible.

**Strategic Goal**: Reduce HR administrative overhead by 70% and payroll processing time by 85% within the first 6 months of deployment, while achieving 99.9% attendance data accuracy.

---

## 02 Project Scope

### 2.1 In Scope

| Module | Description |
| --- | --- |
| **Employee Management** | Digital profiles, org hierarchy, document vault, onboarding/offboarding workflows |
| **Attendance & Time Tracking** | GPS geo-fencing, biometric integration webhooks, photo capture, real-time dashboards |
| **Leave Management** | Multi-type leave, configurable approval hierarchies, balance tracking, holiday calendars |
| **Payroll & Compensation** | Automated salary calculations, PF/ESI compliance, digital payslip generation & delivery |
| **Field Staff Monitoring** | Hourly GPS location pings, route visualization, proximity alerts, site check-ins |
| **Task Management** | Task creation with deadlines, assignment to employees, priority levels, status tracking, Kanban & list views, overdue alerts |
| **Reports & Analytics** | HR dashboards, KPI metrics, custom report builder, CSV/Excel export |
| **Multi-Tenant Architecture** | Isolated organization data, RBAC (Super Admin, Admin, Employee), audit logging |
| **Mobile PWA** | Cross-platform progressive web app with native GPS and camera access via Capacitor.js |
| **CI/CD & DevOps** | GitHub Actions automated pipelines, preview environments, database migrations |

### 2.2 Out of Scope
The following areas are explicitly excluded from the v1.0 release:
* Performance management, OKR tracking, and employee review workflows (planned for v2.0)
* Native iOS / Android App Store applications (PWA covers mobile; native apps in roadmap)
* Third-party payroll provider integrations (e.g., Razorpay Payroll, QuickBooks)
* Recruitment / Applicant Tracking System (ATS) functionality
* Learning Management System (LMS) and training module
* Time-zone management for globally distributed teams (single timezone per org in v1)
* Automated bank transfer / direct deposit payment initiation
* Advanced AI/ML features such as attrition prediction or sentiment analysis

*Version Note: Out-of-scope items are logged in the product backlog and scheduled for FlowSync HR v2.0 (Q3 2026) and v3.0 (Q1 2027) releases respectively.*

---

## 03 Objectives & Success Metrics
Objectives are defined using the SMART framework (Specific, Measurable, Achievable, Relevant, Time-bound). Each objective is accompanied by a Key Performance Indicator (KPI) and a target measurement timeline.

| # | Objective | KPI | Target | Timeline |
| --- | --- | --- | --- | --- |
| **O1** | Reduce HR administrative overhead through automation | Hours spent on manual HR tasks per month | 70% reduction | Month 6 |
| **O2** | Achieve near-perfect attendance data accuracy | Attendance record error rate | < 0.5% | Month 3 |
| **O3** | Accelerate payroll processing cycle | Time from month-end to payslip delivery | < 4 hours | Month 4 |
| **O4** | Drive employee self-service adoption | % of leave requests submitted digitally | > 90% | Month 2 |
| **O5** | Ensure platform availability and reliability | System uptime (SLA) | 99.9% | Ongoing |
| **O6** | Maintain statutory compliance | PF/ESI filing accuracy rate | 100% | Month 4 |
| **O7** | Achieve fast user onboarding | Time for new employee first login post-invite | < 5 minutes | Month 2 |
| **O8** | Scale to multi-tenant production load | Response time at 500 concurrent users | < 300ms p95 | Month 5 |

---

## 04 User Personas
FlowSync HR serves four distinct user types. Each persona is defined by their role, daily workflows, pain points, and primary interactions with the system.

### Persona 1 — Super Admin (Platform Owner)
* **Role**: Platform Administrator / Founder / CTO
* **Age**: 32–50
* **Tech Proficiency**: High — comfortable with dashboards and configuration panels
* **Primary Goal**: Manage multiple client organizations, configure platform-level settings, monitor cross-tenant health
* **Pain Points**: Lack of centralized visibility, manual org provisioning, no cross-company reporting
* **Key Actions**: Create/suspend organizations, manage billing status, view platform-wide analytics, configure global settings
* **Access Level**: Full platform control — bypasses all org-level RLS policies

### Persona 2 — HR Admin (Company Manager)
* **Role**: HR Manager / Operations Lead / Department Head
* **Age**: 28–45
* **Tech Proficiency**: Medium-High — uses HR software daily, comfortable with reports
* **Primary Goal**: Efficiently manage employee records, process leave approvals, run payroll, and generate compliance reports
* **Pain Points**: Manual payroll errors, inability to track field staff, no real-time attendance visibility, email-based leave chaos
* **Key Actions**: Onboard employees, approve/reject leave, run monthly payroll, export statutory reports, monitor live attendance
* **Access Level**: Full control within their organization; cannot access other orgs or platform settings

### Persona 3 — Employee (Self-Service User)
* **Role**: Software Engineer / Field Technician / Operations Staff
* **Age**: 22–40
* **Tech Proficiency**: Medium — comfortable with mobile apps and basic web portals
* **Primary Goal**: Mark attendance easily, apply for leave, view payslips, and track leave balances without contacting HR
* **Pain Points**: Uncertainty about leave balances, delayed payslip access, manual punch-in processes, no visibility into approval status
* **Key Actions**: Mark GPS attendance, apply for leave, view payslip, update personal info, view holiday calendar
* **Access Level**: Read/write access to own data only; cannot view other employees

### Persona 4 — Field Staff (Mobile-First User)
* **Role**: Field Engineer / Sales Rep / On-site Technician
* **Age**: 22–38
* **Tech Proficiency**: Low-Medium — primarily mobile users, limited laptop access
* **Primary Goal**: Check in/out from client locations, share live location with manager, log daily activity from the field
* **Pain Points**: No way to prove attendance from client sites, poor connectivity, manager distrust of remote attendance
* **Key Actions**: GPS punch-in at geo-fenced sites, hourly location broadcast, photo verification, site check-ins on map
* **Access Level**: Mobile PWA only; same as Employee with additional location tracking consent

---

## 05 Functional Requirements
Requirements are identified with unique IDs (FR-XX-YY) where XX is the module code and YY is the sequence number. Priority levels: P0 = Must Have (launch blocker), P1 = Should Have, P2 = Nice to Have.

### 5.1 Employee Management (FR-EM)
| Req ID | Description | Priority | Actor(s) |
| --- | --- | --- | --- |
| FR-EM-01 | Create, read, update, archive digital employee profiles with full personal, professional, and emergency contact data | P0 | Super Admin, Admin |
| FR-EM-02 | Automated multi-step onboarding workflow: invite email → credential setup → document upload → admin review → activation | P0 | Admin, Employee |
| FR-EM-03 | Offboarding workflow with exit checklist, access revocation, final settlement trigger, and document download | P1 | Admin |
| FR-EM-04 | Org hierarchy builder: departments, reporting lines, manager assignments | P0 | Admin |
| FR-EM-05 | Secure document vault per employee (ID, contracts, certificates) with versioned storage and signed URL access | P1 | Admin, Employee |
| FR-EM-06 | Bulk employee import via CSV with field mapping, validation, and error reporting | P1 | Admin |

### 5.2 Attendance & Time Tracking (FR-AT)
| Req ID | Description | Priority | Actor(s) |
| --- | --- | --- | --- |
| FR-AT-01 | GPS-based punch-in/punch-out from mobile PWA with coordinate, timestamp, and device ID capture | P0 | Employee |
| FR-AT-02 | Geo-fence polygon definition per work site; server-side validation using Turf.js with configurable tolerance | P0 | Admin |
| FR-AT-03 | Optional photo capture during attendance marking to prevent buddy punching (stored in Supabase Storage) | P1 | Employee |
| FR-AT-04 | Biometric device integration via webhook endpoint; accept punch data from third-party hardware systems | P1 | Admin |
| FR-AT-05 | Real-time admin dashboard showing live punch status, present/absent/late counts per department | P0 | Admin |
| FR-AT-06 | Admin manual override of attendance records with mandatory reason and full audit trail | P0 | Admin |
| FR-AT-07 | Automated daily cron job to mark absent employees, calculate worked hours, and update monthly summaries | P0 | System |
| FR-AT-08 | Shift management: define shift times, grace periods, overtime thresholds per department | P1 | Admin |

### 5.3 Leave Management (FR-LM)
| Req ID | Description | Priority | Actor(s) |
| --- | --- | --- | --- |
| FR-LM-01 | Configurable leave types (Casual, Sick, Earned, Maternity, Comp-off) with independent accrual rules per org | P0 | Admin |
| FR-LM-02 | Employee leave application with date selection, type, reason, and optional document attachment | P0 | Employee |
| FR-LM-03 | Multi-level approval workflow (e.g., Manager → HR) with email/in-app notifications at each stage | P0 | Admin, Manager |
| FR-LM-04 | Real-time leave balance display for employees; admin view of all balances by type and department | P0 | Employee, Admin |
| FR-LM-05 | Automated leave accrual on monthly/annual schedule with carryover and expiry rules | P1 | System |
| FR-LM-06 | Company holiday calendar with regional holiday support and automatic exclusion from leave count | P0 | Admin |
| FR-LM-07 | Leave calendar view showing team availability and approved leaves per date range | P1 | Admin, Manager |

### 5.4 Payroll & Compensation (FR-PY)
| Req ID | Description | Priority | Actor(s) |
| --- | --- | --- | --- |
| FR-PY-01 | Compensation profile per employee: base salary, HRA, special allowances, and custom components | P0 | Admin |
| FR-PY-02 | Automated monthly payroll engine triggered by cron: aggregates attendance, leave (Loss of Pay), overtime | P0 | System |
| FR-PY-03 | Statutory deduction computation: PF (12%), ESI (0.75%), Professional Tax per state, TDS | P0 | System |
| FR-PY-04 | Admin payroll review dashboard: view all employee calculations, apply manual adjustments before locking | P0 | Admin |
| FR-PY-05 | Payroll lock mechanism: once locked, attendance data for that period becomes read-only with audit entry | P0 | Admin |
| FR-PY-06 | Auto-generation of digital payslip PDF; secure delivery via email (Resend) and in-app download | P0 | System, Employee |
| FR-PY-07 | Payroll history view for employees (all past payslips); admin view of payroll run history with re-run option | P1 | Employee, Admin |

### 5.5 Field Staff Monitoring (FR-FS)
| Req ID | Description | Priority | Actor(s) |
| --- | --- | --- | --- |
| FR-FS-01 | Hourly background GPS location broadcast from mobile PWA (consent-gated) | P0 | Field Employee |
| FR-FS-02 | Admin map view (Leaflet + OpenStreetMap) showing real-time field staff positions | P0 | Admin |
| FR-FS-03 | Client site geo-fence check-in: employee marks arrival at designated site; admin alerted | P1 | Field Employee |
| FR-FS-04 | Location history log per employee per day with route playback on map | P1 | Admin |
| FR-FS-05 | Proximity alert if employee deviates beyond configurable distance from assigned site | P2 | Admin |

### 5.6 Reports & Analytics (FR-RA)
| Req ID | Description | Priority | Actor(s) |
| --- | --- | --- | --- |
| FR-RA-01 | Executive dashboard: organization-level KPIs (headcount, attrition, attendance rate, leave utilization) | P0 | Admin |
| FR-RA-02 | Attendance report: by employee, department, date range — exportable as CSV / Excel | P0 | Admin |
| FR-RA-03 | Payroll summary report: gross, net, deductions breakdown per employee and department | P0 | Admin |
| FR-RA-04 | Leave analytics: type-wise utilization, trends, encashment summary | P1 | Admin |
| FR-RA-05 | Custom report builder: select fields, filters, groupings, and schedule automated email delivery | P2 | Admin |
| FR-RA-06 | Statutory compliance reports: PF challan, ESI report, Form 16 data export | P0 | Admin |

### 5.7 Task Management (FR-TM)
| Req ID | Description | Priority | Actor(s) |
| --- | --- | --- | --- |
| FR-TM-01 | Create tasks with title, description, deadline (date + time), priority (Critical, High, Medium, Low), and optional file attachments | P0 | Admin, Manager |
| FR-TM-02 | Assign tasks to one or multiple employees; reassignment with notification to previous and new assignee | P0 | Admin, Manager |
| FR-TM-03 | Task status workflow: To Do → In Progress → In Review → Completed; employees update their own task status | P0 | Employee |
| FR-TM-04 | Kanban board view with drag-and-drop status transitions; list/table view with sorting and filtering | P0 | Admin, Employee |
| FR-TM-05 | Deadline tracking with automated email/in-app reminders: 24 hours before, at deadline, and on overdue | P0 | System |
| FR-TM-06 | Task dashboard for admins: overdue count, completion rate, tasks by priority/department, workload per employee | P0 | Admin |
| FR-TM-07 | Employee task view: personal task list with filters (status, priority, deadline), calendar overlay of task deadlines | P0 | Employee |
| FR-TM-08 | Task comments and activity log: threaded comments per task, full history of status changes and reassignments | P1 | Admin, Employee |
| FR-TM-09 | Recurring tasks: configure daily/weekly/monthly task templates that auto-generate instances with rolling deadlines | P1 | Admin |
| FR-TM-10 | Task categories/labels: custom tags per org for grouping (e.g., "Project Alpha", "Compliance", "Training") | P1 | Admin |
| FR-TM-11 | Bulk task operations: assign, update priority, change deadline, or close multiple tasks at once | P1 | Admin |
| FR-TM-12 | Task dependency linking: mark a task as blocked by another; auto-notify when blocking task is completed | P2 | Admin |

---

## 06 Non-Functional Requirements

### 6.1 Performance
| Req ID | Requirement |
| --- | --- |
| NFR-P-01 | API response time < 300ms at p95 under 500 concurrent users |
| NFR-P-02 | Attendance punch-in endpoint < 800ms end-to-end including geo-fence validation |
| NFR-P-03 | Payroll calculation for 1,000 employees completes in under 60 seconds |
| NFR-P-04 | Dashboard page initial load < 2.5 seconds on 4G mobile connection |
| NFR-P-05 | Real-time attendance updates propagate to admin dashboard in < 500ms |

### 6.2 Security
| Req ID | Requirement |
| --- | --- |
| NFR-S-01 | All data encrypted at rest (AES-256) and in transit (TLS 1.3 minimum) |
| NFR-S-02 | Multi-tenant data isolation via PostgreSQL Row-Level Security — no cross-org data leakage |
| NFR-S-03 | JWT tokens expire in 1 hour; refresh tokens in 30 days; all tokens invalidatable on logout |
| NFR-S-04 | Rate limiting: 5 req/min on auth endpoints; 100 req/min per user on API endpoints |
| NFR-S-05 | Cloudflare WAF protection against OWASP Top 10: SQL injection, XSS, CSRF |
| NFR-S-06 | Immutable audit log for all admin write operations (employee edits, payroll changes, role updates) |
| NFR-S-07 | Signed URLs for all file access; expiry configurable (default 1 hour) |

### 6.3 Availability & Reliability
| Req ID | Requirement |
| --- | --- |
| NFR-A-01 | System availability SLA: 99.9% uptime (< 8.7 hours downtime per year) |
| NFR-A-02 | Graceful degradation: core attendance features functional even when analytics services are unavailable |
| NFR-A-03 | All background jobs (payroll cron, email delivery) include automatic retry with exponential backoff |
| NFR-A-04 | Database daily automated backups with 7-day retention via Supabase |
| NFR-A-05 | Zero-downtime deployments via Cloudflare Workers blue-green deployment strategy |

### 6.4 Usability & Accessibility
| Req ID | Requirement |
| --- | --- |
| NFR-U-01 | WCAG 2.1 Level AA compliance for all UI components |
| NFR-U-02 | Mobile-first responsive design; full functionality on screens from 375px width |
| NFR-U-03 | Employee attendance punch-in workflow completable in < 3 taps from app launch |
| NFR-U-04 | System supports English (primary); architecture supports i18n for future localization |
| NFR-U-05 | Onboarding tooltips and contextual help on first-time use of each major feature |

### 6.5 Scalability & Maintainability
| Req ID | Requirement |
| --- | --- |
| NFR-SC-01 | Architecture supports horizontal scaling without architectural changes up to 50,000 employees per org |
| NFR-SC-02 | Modular monorepo structure: new modules can be added without touching existing service boundaries |
| NFR-SC-03 | All database schema changes managed via Drizzle ORM migrations (no manual SQL in production) |
| NFR-SC-04 | Test coverage minimum: 80% for payroll calculation engine, 70% for all other services |
| NFR-SC-05 | API versioning (v1, v2) to enable breaking changes without disrupting existing clients |

### 6.6 Compliance
| Req ID | Requirement |
| --- | --- |
| NFR-C-01 | Statutory compliance: PF (Employees Provident Fund Act), ESI, Professional Tax, TDS (India) |
| NFR-C-02 | Data residency: employee PII stored in Supabase region ap-south-1 (India) by default |
| NFR-C-03 | GDPR-aligned data handling: right to access, right to deletion on employee offboarding |
| NFR-C-04 | Field staff GPS tracking requires explicit employee consent on first login |

---

## 07 Acceptance Criteria
The following conditions must be verified through functional testing, load testing, and stakeholder review before the product is deemed production-ready. Each criterion is linked to a functional or non-functional requirement.

| ID | Module | Condition | Linked Req. |
| --- | --- | --- | --- |
| AC-01 | Employee Management | A new employee can be created, invited, and fully onboarded (first login + document upload) within 5 minutes by an Admin | FR-EM-01, FR-EM-02 |
| AC-02 | Attendance Accuracy | Attendance punched within a valid geo-fence is recorded with correct timestamp; punching outside results in LOCATION_INVALID status and manager notification | FR-AT-01, FR-AT-02 |
| AC-03 | Real-Time Dashboard | Admin dashboard reflects a new attendance punch within 500ms of submission without page refresh | FR-AT-05, NFR-P-05 |
| AC-04 | Leave Workflow | Employee submits leave → manager receives email notification → approval or rejection reflected in employee dashboard within 30 seconds | FR-LM-02, FR-LM-03 |
| AC-05 | Leave Balance | Leave balance decrements correctly on approval and restores fully on rejection or cancellation | FR-LM-04 |
| AC-06 | Payroll Calculation | Monthly payroll for a 100-employee test org produces correct net pay (base - PF 12% - ESI 0.75% - LOP) for all test cases with zero errors | FR-PY-02, FR-PY-03 |
| AC-07 | Payslip Delivery | PDF payslip is generated and delivered via email within 5 minutes of payroll lock for all employees | FR-PY-06 |
| AC-08 | Multi-Tenant Isolation | Authenticated requests from Org A cannot retrieve or modify any data belonging to Org B — verified by penetration test | NFR-S-02 |
| AC-09 | Performance | Load test: 500 concurrent users performing attendance punch-in returns p95 response < 800ms with zero 5xx errors | NFR-P-01, NFR-P-02 |
| AC-10 | Mobile Usability | Employee completes GPS attendance punch-in in 3 taps or fewer from PWA home screen on a mid-range Android device | NFR-U-03 |
| AC-11 | RBAC Enforcement | An Employee-role JWT cannot access any Admin or Super Admin endpoints — returns HTTP 403 Forbidden | NFR-S-02 |
| AC-12 | Report Export | Attendance and payroll reports export correctly to CSV/Excel with all fields populated and no data truncation | FR-RA-02, FR-RA-03 |
| AC-13 | Audit Trail | Every admin write operation (edit, delete, payroll lock) generates an immutable audit log entry viewable in the admin panel | NFR-S-06 |
| AC-14 | Field Staff Tracking | Admin map refreshes field staff positions within 60 seconds of location broadcast from mobile device | FR-FS-01, FR-FS-02 |
| AC-15 | Statutory Compliance | PF challan and ESI report exports match manually verified totals for a test payroll run with 0% variance | FR-RA-06, NFR-C-01 |
| AC-16 | Task Creation & Assignment | Admin creates a task with deadline and assigns to employee; employee receives email + in-app notification within 30 seconds | FR-TM-01, FR-TM-02 |
| AC-17 | Task Deadline Alerts | System sends reminder email 24 hours before deadline; task marked as overdue with visual indicator if not completed by deadline | FR-TM-05 |
| AC-18 | Task Kanban Board | Employee drags task from "In Progress" to "In Review" on Kanban board; status updates in real-time for Admin without page refresh | FR-TM-03, FR-TM-04 |
| AC-19 | Task Completion Tracking | Admin dashboard shows accurate completion rate, overdue count, and per-employee workload matching database records | FR-TM-06 |

---

## 08 Development Timeline
The project is structured into five phases across a 24-week (6-month) delivery schedule. All phases assume a team of 3–5 engineers. Timeline starts from project kick-off (Week 1 = May 2026).

| Phase | Name | Duration | Key Deliverables |
| --- | --- | --- | --- |
| Phase 1 | Foundation & Architecture | Weeks 1–3 | Monorepo setup (Bun workspace), SvelteKit + Hono scaffolding, Supabase project config, Drizzle schema design (all tables), CI/CD pipeline (GitHub Actions → Cloudflare), Auth system (Supabase Auth + JWT + RBAC), multi-tenant RLS policies |
| Phase 2 | Core HR Modules | Weeks 4–10 | Employee management (CRUD, org hierarchy, document vault), Attendance tracking (GPS punch-in/out, geo-fence, admin dashboard, real-time via Supabase Realtime), Leave management (types, workflows, approval DAG, balance engine, holiday calendar), Task management (CRUD, assignment, Kanban board, deadline tracking, reminders) |
| Phase 3 | Payroll & Compliance | Weeks 10–14 | Compensation profile builder, payroll calculation engine (PF, ESI, LOP, OT, custom components), Inngest monthly cron, PDF payslip generation, Resend email delivery, payroll lock mechanism, statutory report exports |
| Phase 4 | Field Staff, Reports & Mobile | Weeks 15–18 | Field staff GPS location broadcasting (Capacitor.js), Leaflet map with real-time markers, route history, site check-ins, analytics dashboards, custom report builder, CSV/Excel export (SheetJS), mobile PWA optimization |
| Phase 5 | QA, Security & Launch | Weeks 19–24 | Full regression test suite (80% coverage target), load testing (k6) for 500 concurrent users, penetration test (OWASP checklist), WCAG 2.1 AA audit, stakeholder UAT, documentation (API docs, user guides), production launch on Cloudflare + Supabase |

### 8.1 Milestone Summary
| Milestone | Target Date | Criteria |
| --- | --- | --- |
| M1 | Week 3 | Architecture & Auth complete; CI/CD live; preview environments working |
| M2 | Week 10 | Employee, Attendance, Leave, and Task Management modules complete; internal alpha |
| M3 | Week 14 | Payroll engine live; first payslip generated; compliance reports ready |
| M4 | Week 18 | All modules complete; mobile PWA polished; analytics dashboards live |
| M5 | Week 22 | UAT signed off by stakeholders; penetration test passed |
| M6 | Week 24 | Production launch; documentation published; post-launch monitoring |

---

## 09 Stakeholders & RACI Matrix
Key stakeholders are identified below with their roles, responsibilities, and engagement model throughout the project lifecycle. The RACI matrix (Responsible, Accountable, Consulted, Informed) defines participation per project area.

### 9.1 Stakeholder Directory
| Role | Domain | Responsibilities | RACI | Engagement |
| --- | --- | --- | --- | --- |
| **Product Owner** | Business / Executive | Defines product vision, prioritizes backlog, signs off on milestones, manages client expectations | Accountable | Weekly sprint review, milestone sign-off |
| **Engineering Lead** | Technology | Owns system architecture decisions, code review standards, and technical risk management | Responsible | Daily standups, architecture reviews |
| **Frontend Engineer(s)** | Technology | Builds SvelteKit web app and Capacitor mobile PWA; responsible for UI/UX implementation | Responsible | Sprint deliverables, PR reviews |
| **Backend Engineer(s)** | Technology | Builds Hono API services, Drizzle ORM schema, Inngest job queues, payroll engine | Responsible | Sprint deliverables, API documentation |
| **QA Engineer** | Quality | Writes and executes test cases, load tests, accessibility audits, and sign-off on acceptance criteria | Responsible | Sprint testing, UAT coordination |
| **HR Manager (Client)** | Business | Primary end-user of admin features; provides domain knowledge, validates workflows, leads UAT | Consulted | UAT sessions, requirement validation |
| **Legal / Compliance** | Regulatory | Reviews statutory compliance logic (PF, ESI, TDS), data privacy policy, and employee consent flows | Consulted | Phase 3 review, pre-launch sign-off |
| **DevOps / Cloud** | Operations | Manages Cloudflare, Supabase configuration, DNS, SSL, incident response runbooks | Responsible | Phase 1, launch, ongoing monitoring |
| **Employee Representatives** | End User | Participate in usability testing and provide feedback on mobile PWA workflows | Informed | Beta testing phase (Week 19–22) |
| **Finance Team** | Business | Validates payroll calculation accuracy, reviews statutory reports, approves payroll module launch | Consulted | Phase 3 milestone review |

### 9.2 RACI Matrix — By Project Area
| Activity | ProductOwner | Eng.Lead | FrontendEng | BackendEng | HRManager | Legal | DevOps |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Requirements & Scope** | A | R | C | C | C | I | I |
| **Architecture Design** | C | A | R | R | I | I | C |
| **Frontend Development** | I | C | A | R | I | I | I |
| **Backend Development** | I | C | R | A | I | I | I |
| **Payroll Engine & Compliance** | C | C | R | A | I | C | C |
| **QA & Testing** | C | C | R | R | A | I | I |
| **UAT Sign-Off** | A | C | I | I | R | C | I |
| **Infrastructure & DevOps** | I | A | C | C | I | I | R |
| **Launch Decision** | A | C | C | C | C | C | C |
| **Post-Launch Monitoring** | I | A | C | C | I | I | R |

*(A = Accountable, R = Responsible, C = Consulted, I = Informed)*



## 10 Application Flow & Navigation

### 10.1 Authentication Flow

```
[Landing Page] → [Login Page]
       ├── Email + Password → [Supabase Auth] → JWT issued
       ├── Magic Link (email) → [Supabase Auth] → JWT issued
       └── First-time Invite → [Set Password] → [Onboarding Wizard] → [Dashboard]

Post-Auth Routing:
  JWT decoded → role extracted →
    ├── super_admin → /platform/dashboard
    ├── admin       → /org/dashboard
    └── employee    → /my/dashboard
```

### 10.2 Super Admin Navigation Map

```
/platform
  ├── /dashboard .............. Platform-wide KPIs, org count, active users, system health
  ├── /organizations
  │     ├── / ................. List all orgs (search, filter, status)
  │     ├── /create ........... New org provisioning form
  │     └── /:orgId ........... Org detail, suspend/activate, config overrides
  ├── /users .................. Cross-org user lookup, role assignments
  ├── /audit-log .............. Platform-level immutable audit trail
  ├── /settings
  │     ├── /global ........... Default leave types, PF/ESI rates, shift templates
  │     ├── /email ............ Resend API config, email templates
  │     └── /security ......... Rate limits, JWT expiry, WAF rules
  └── /analytics .............. Cross-tenant aggregated reports
```

### 10.3 Admin (HR Manager) Navigation Map

```
/org
  ├── /dashboard .............. Org KPIs: headcount, attendance %, pending approvals
  ├── /employees
  │     ├── / ................. Employee directory (table + card views, search, filters)
  │     ├── /new .............. Add employee / bulk CSV import
  │     ├── /:empId ........... Full profile (tabs: personal, documents, attendance, leave, payroll)
  │     ├── /:empId/edit ...... Edit profile
  │     └── /onboarding ....... Active onboarding pipeline view
  ├── /attendance
  │     ├── /live ............. Real-time punch-in dashboard (auto-refresh via Supabase Realtime)
  │     ├── /records .......... Historical records table, filters, manual override
  │     ├── /geo-fences ....... Manage work site polygons on map (Leaflet)
  │     └── /shifts ........... Shift definitions, department assignments
  ├── /leave
  │     ├── /requests ......... Pending approval queue (approve/reject actions)
  │     ├── /calendar ......... Team calendar with leave overlays
  │     ├── /balances ......... All employees leave balances by type
  │     ├── /types ............ Configure leave types and accrual rules
  │     └── /holidays ......... Company & regional holiday calendar
  ├── /payroll
  │     ├── /run .............. Current month payroll wizard (calculate → review → lock)
  │     ├── /history .......... Past payroll runs, re-run option
  │     ├── /compensation ..... Employee salary structures
  │     └── /statutory ........ PF/ESI/PT configuration and reports
  ├── /field-staff
  │     ├── /map .............. Live Leaflet map with staff markers
  │     ├── /history .......... Location logs and route playback
  │     └── /sites ............ Client site geo-fence definitions
  ├── /tasks
  │     ├── / ................. Task list view (filterable by status, priority, assignee, deadline)
  │     ├── /board ............ Kanban board (drag-and-drop: To Do → In Progress → In Review → Done)
  │     ├── /create ........... Create new task (title, description, deadline, priority, assignee, labels)
  │     ├── /:taskId .......... Task detail (comments, activity log, attachments, status history)
  │     ├── /recurring ........ Recurring task templates (daily/weekly/monthly)
  │     ├── /dashboard ........ Task analytics (overdue, completion rate, workload per employee)
  │     └── /categories ....... Manage custom labels/categories
  ├── /reports
  │     ├── /attendance ....... Attendance reports with export
  │     ├── /payroll .......... Payroll summary reports
  │     ├── /leave ............ Leave analytics
  │     ├── /tasks ............ Task completion and deadline reports
  │     ├── /compliance ....... PF challan, ESI, Form 16
  │     └── /custom ........... Custom report builder
  ├── /departments ............ Org hierarchy builder (tree view)
  └── /settings ............... Org-level config (timezone, logo, notifications)
```

### 10.4 Employee Navigation Map

```
/my
  ├── /dashboard .............. Personal summary: today's status, leave balance, recent payslip
  ├── /attendance
  │     ├── /punch ............ GPS punch-in/out with photo capture (primary mobile action)
  │     └── /history .......... Personal attendance log
  ├── /leave
  │     ├── /apply ............ New leave request form
  │     ├── /history .......... Past requests and statuses
  │     ├── /balance .......... Current balances by type
  │     └── /calendar ......... Team calendar view (read-only)
  ├── /tasks
  │     ├── / ................. Personal task list (filter by status, priority, deadline)
  │     ├── /board ............ Personal Kanban board (drag-and-drop status updates)
  │     ├── /:taskId .......... Task detail (update status, add comments, view activity)
  │     └── /calendar ......... Calendar view with task deadlines overlaid
  ├── /payslips ............... List of payslip PDFs (view + download)
  ├── /profile
  │     ├── / ................. View personal info
  │     └── /edit ............. Update allowed fields (phone, emergency contact, address)
  ├── /documents .............. Personal document vault (upload/view)
  └── /holidays ............... Company holiday calendar
```

### 10.5 Core User Journeys

**Journey 1: Employee Attendance Punch-In (3 taps)**
```
[PWA Home] → Tap "Punch In" → GPS acquired + photo captured → [Confirmation Toast]
                                     ↓
                        Server: geo-fence validation → Supabase Realtime broadcast
                                     ↓
                        Admin dashboard updates in <500ms
```

**Journey 2: Leave Application & Approval**
```
Employee: [Apply Leave] → select dates, type, reason → Submit
    ↓
System: Resend email to manager + in-app notification
    ↓
Manager: [Leave Requests] → Review → Approve/Reject with comment
    ↓
System: Update balance + email employee + dashboard update (<30s)
```

**Journey 3: Monthly Payroll Cycle**
```
System: Inngest cron triggers payroll calculation (1st of month)
    ↓
Admin: [Payroll Run] → Review all calculations → Apply manual adjustments
    ↓
Admin: Lock payroll → attendance data becomes read-only
    ↓
System: Generate PDF payslips → Resend email delivery to all employees (<5 min)
```

**Journey 4: Employee Onboarding**
```
Admin: [Add Employee] → enter details → system sends invite email
    ↓
Employee: Click magic link → Set password → Upload documents
    ↓
Admin: [Onboarding Pipeline] → Review documents → Activate employee
    ↓
Employee: Full access granted, first GPS attendance available
```

**Journey 5: Task Assignment & Deadline Tracking**
```
Admin/Manager: [Create Task] → set title, deadline, priority → assign to employee(s)
    ↓
System: Email + in-app notification to assignee(s) (<30s)
    ↓
Employee: [My Tasks] → move to "In Progress" on Kanban board → add comments
    ↓
System: 24hr before deadline → reminder email + in-app alert
    ↓
Employee: Move to "Completed" OR deadline passes → marked as OVERDUE
    ↓
Admin: [Task Dashboard] → view completion rates, overdue tasks, workload per employee
```

---

## 11 Technology Stack

### 11.1 Stack Overview

| Layer | Technology | Version | Purpose |
| --- | --- | --- | --- |
| **Runtime** | Bun | 1.1+ | JavaScript/TypeScript runtime, package manager, workspace manager |
| **Frontend Framework** | SvelteKit | 2.x | SSR/SPA hybrid web application framework |
| **UI Components** | Skeleton UI | 2.x | Svelte component library with theming |
| **CSS Framework** | TailwindCSS | 3.x | Utility-first CSS (via Skeleton preset) |
| **Backend Framework** | Hono.js | 4.x | Lightweight, edge-native HTTP framework |
| **ORM** | Drizzle ORM | 0.30+ | Type-safe SQL query builder and migration tool |
| **Database** | PostgreSQL (Supabase) | 15+ | Primary data store with Row-Level Security |
| **Auth** | Supabase Auth | — | JWT-based authentication with magic links and email/password |
| **Realtime** | Supabase Realtime | — | WebSocket-based live data subscriptions |
| **File Storage** | Supabase Storage | — | Employee documents, photos, payslip PDFs |
| **Background Jobs** | Inngest | — | Cron scheduling, event-driven functions, retry logic |
| **Email** | Resend | — | Transactional email delivery (payslips, notifications) |
| **PDF Generation** | pdf-lib / Puppeteer | — | Payslip PDF rendering |
| **Maps** | Leaflet + OpenStreetMap | 1.9+ | Field staff location visualization |
| **Geo Computation** | Turf.js | 7.x | Server-side geo-fence polygon validation |
| **Mobile PWA** | Capacitor.js | 6.x | Native GPS, camera, push notification access |
| **Charts** | Chart.js / Apache ECharts | — | Dashboard analytics and KPI visualizations |
| **Spreadsheet Export** | SheetJS (xlsx) | — | CSV/Excel report generation |
| **Hosting (Frontend)** | Cloudflare Pages | — | Static + SSR hosting, edge network |
| **Hosting (Backend)** | Cloudflare Workers | — | Edge compute, serverless API endpoints |
| **CI/CD** | GitHub Actions | — | Automated build, test, deploy pipelines |
| **Load Testing** | k6 (Grafana) | — | Performance and load testing |
| **Linting / Formatting** | ESLint + Prettier + Biome | — | Code quality and consistency |
| **Type Safety** | TypeScript | 5.x | End-to-end type safety |

### 11.2 Monorepo Structure

```
flowsync-hr/
├── apps/
│   ├── web/                    # SvelteKit frontend application
│   │   ├── src/
│   │   │   ├── lib/
│   │   │   │   ├── components/ # Reusable UI components
│   │   │   │   ├── stores/     # Svelte stores (auth, theme, notifications)
│   │   │   │   ├── utils/      # Client utilities (formatters, validators)
│   │   │   │   └── api/        # API client (typed fetch wrappers)
│   │   │   ├── routes/
│   │   │   │   ├── (auth)/     # Login, register, reset password
│   │   │   │   ├── (platform)/ # Super Admin routes
│   │   │   │   ├── (org)/      # Admin routes
│   │   │   │   └── (my)/       # Employee self-service routes
│   │   │   └── app.html
│   │   ├── static/             # PWA manifest, icons, service worker
│   │   └── svelte.config.js
│   │
│   └── api/                    # Hono.js backend API
│       ├── src/
│       │   ├── routes/         # Route handlers per module
│       │   │   ├── auth/
│       │   │   ├── employees/
│       │   │   ├── attendance/
│       │   │   ├── leave/
│       │   │   ├── payroll/
│       │   │   ├── tasks/
│       │   │   ├── field-staff/
│       │   │   └── reports/
│       │   ├── middleware/     # Auth, RBAC, rate-limit, tenant, audit
│       │   ├── services/      # Business logic layer
│       │   ├── jobs/          # Inngest function definitions
│       │   └── lib/           # Shared utilities, validators (Zod)
│       └── wrangler.toml      # Cloudflare Workers config
│
├── packages/
│   ├── db/                    # Drizzle ORM schema, migrations, seed
│   │   ├── schema/
│   │   │   ├── organizations.ts
│   │   │   ├── users.ts
│   │   │   ├── employees.ts
│   │   │   ├── attendance.ts
│   │   │   ├── leave.ts
│   │   │   ├── payroll.ts
│   │   │   ├── tasks.ts
│   │   │   ├── field-tracking.ts
│   │   │   └── audit-log.ts
│   │   ├── migrations/
│   │   └── drizzle.config.ts
│   ├── shared/                # Shared types, constants, enums
│   │   ├── types/
│   │   ├── constants/
│   │   └── validators/        # Zod schemas shared between FE/BE
│   └── email-templates/       # Resend email templates (React Email)
│
├── .github/
│   └── workflows/
│       ├── ci.yml             # Lint, type-check, test
│       ├── deploy-preview.yml # PR preview environments
│       └── deploy-prod.yml    # Production deployment
├── package.json               # Bun workspace root
├── bunfig.toml
└── turbo.json                 # Turborepo pipeline config
```

### 11.3 Infrastructure Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          CLOUDFLARE EDGE NETWORK                        │
│  ┌─────────────────────┐      ┌──────────────────────────────────────┐  │
│  │  Cloudflare Pages   │      │       Cloudflare Workers             │  │
│  │  (SvelteKit SSR)    │─────▶│       (Hono.js API)                  │  │
│  │  + Static Assets    │      │  ┌──────────┐  ┌─────────────────┐   │  │
│  │  + Service Worker   │      │  │ Middleware│  │ Route Handlers  │   │  │
│  └─────────────────────┘      │  │ Auth/RBAC │→ │ /api/v1/*       │   │  │
│                               │  │ Tenant    │  └────────┬────────┘   │  │
│                               │  │ RateLimit │           │            │  │
│                               │  └──────────┘           │            │  │
│                               └──────────────────────────┼────────────┘  │
│  ┌─────────────────────┐                                │               │
│  │  Cloudflare WAF     │  OWASP protection              │               │
│  └─────────────────────┘                                │               │
└─────────────────────────────────────────────────────────┼───────────────┘
                                                          │
                    ┌─────────────────────────────────────┼──────────┐
                    │              SUPABASE                │          │
                    │  ┌──────────────────┐  ┌────────────▼───────┐  │
                    │  │  Supabase Auth   │  │  PostgreSQL 15     │  │
                    │  │  JWT + Magic Link│  │  + Row-Level       │  │
                    │  └──────────────────┘  │    Security (RLS)  │  │
                    │  ┌──────────────────┐  │  + Drizzle ORM     │  │
                    │  │  Supabase        │  └────────────────────┘  │
                    │  │  Realtime        │  ┌────────────────────┐  │
                    │  │  (WebSocket)     │  │  Supabase Storage  │  │
                    │  └──────────────────┘  │  (S3-compatible)   │  │
                    │                        └────────────────────┘  │
                    └───────────────────────────────────────────────┘
                                                          │
                    ┌─────────────────────────────────────┼──────────┐
                    │          EXTERNAL SERVICES           │          │
                    │  ┌──────────────┐  ┌────────────────▼───────┐  │
                    │  │   Resend     │  │      Inngest           │  │
                    │  │   (Email)    │  │  (Background Jobs)     │  │
                    │  └──────────────┘  │  Payroll Cron          │  │
                    │                    │  Attendance EOD         │  │
                    │                    │  Email Queue            │  │
                    │                    └────────────────────────┘  │
                    └───────────────────────────────────────────────┘
```

---

## 12 Frontend Design System

### 12.1 Design Principles
1. **Mobile-First**: All layouts designed for 375px minimum, progressively enhanced for desktop
2. **Consistency**: Unified component library with strict adherence to design tokens
3. **Accessibility**: WCAG 2.1 AA — minimum 4.5:1 contrast, keyboard navigation, screen reader support
4. **Performance**: Target LCP < 2.5s, FID < 100ms, CLS < 0.1 (Core Web Vitals)
5. **Progressive Disclosure**: Show essential info first; details available on demand

### 12.2 Color System

| Token | Light Mode | Dark Mode | Usage |
| --- | --- | --- | --- |
| `--color-primary` | `#2563EB` (Blue 600) | `#3B82F6` (Blue 500) | Primary actions, active states, links |
| `--color-primary-hover` | `#1D4ED8` (Blue 700) | `#60A5FA` (Blue 400) | Hover states |
| `--color-secondary` | `#7C3AED` (Violet 600) | `#8B5CF6` (Violet 500) | Secondary actions, accents |
| `--color-success` | `#059669` (Emerald 600) | `#10B981` (Emerald 500) | Approved, present, success states |
| `--color-warning` | `#D97706` (Amber 600) | `#F59E0B` (Amber 500) | Pending, late, warnings |
| `--color-error` | `#DC2626` (Red 600) | `#EF4444` (Red 500) | Rejected, absent, errors |
| `--color-surface` | `#FFFFFF` | `#1E293B` (Slate 800) | Card backgrounds |
| `--color-background` | `#F8FAFC` (Slate 50) | `#0F172A` (Slate 900) | Page background |
| `--color-text-primary` | `#0F172A` (Slate 900) | `#F1F5F9` (Slate 100) | Primary text |
| `--color-text-secondary` | `#64748B` (Slate 500) | `#94A3B8` (Slate 400) | Secondary text |
| `--color-border` | `#E2E8F0` (Slate 200) | `#334155` (Slate 700) | Borders, dividers |

### 12.3 Typography

| Token | Font | Weight | Size | Line Height | Usage |
| --- | --- | --- | --- | --- | --- |
| `--heading-1` | Inter | 700 | 30px | 36px | Page titles |
| `--heading-2` | Inter | 600 | 24px | 32px | Section headings |
| `--heading-3` | Inter | 600 | 20px | 28px | Card titles |
| `--heading-4` | Inter | 500 | 16px | 24px | Sub-section headings |
| `--body-lg` | Inter | 400 | 16px | 24px | Primary body text |
| `--body-md` | Inter | 400 | 14px | 20px | Default body, table cells |
| `--body-sm` | Inter | 400 | 12px | 16px | Captions, helper text |
| `--label` | Inter | 500 | 14px | 20px | Form labels, badges |
| `--mono` | JetBrains Mono | 400 | 13px | 20px | Employee IDs, codes |

### 12.4 Spacing & Layout

| Token | Value | Usage |
| --- | --- | --- |
| `--space-xs` | 4px | Inline element gaps |
| `--space-sm` | 8px | Compact component padding |
| `--space-md` | 16px | Default padding, form gaps |
| `--space-lg` | 24px | Section spacing |
| `--space-xl` | 32px | Page section margins |
| `--space-2xl` | 48px | Major layout gaps |
| `--radius-sm` | 6px | Buttons, inputs |
| `--radius-md` | 8px | Cards |
| `--radius-lg` | 12px | Modals, panels |
| `--radius-full` | 9999px | Avatars, badges |

### 12.5 Breakpoints

| Breakpoint | Width | Layout |
| --- | --- | --- |
| `mobile` | 0 – 639px | Single column, bottom nav, stacked cards |
| `tablet` | 640 – 1023px | Two-column, collapsible sidebar |
| `desktop` | 1024 – 1279px | Full sidebar + content area |
| `wide` | 1280px+ | Sidebar + content + optional detail panel |

### 12.6 Component Library

| Component | Variants | Notes |
| --- | --- | --- |
| **Button** | primary, secondary, ghost, danger, icon-only | Sizes: sm (32px), md (40px), lg (48px) |
| **Input** | text, email, password, date, search, textarea | States: default, focus, error, disabled |
| **Select** | single, multi, searchable | With Svelte action for keyboard nav |
| **DataTable** | sortable, filterable, paginated, selectable | Virtual scroll for 1000+ rows |
| **Card** | stat-card, profile-card, action-card | Elevation levels: 0, 1, 2 |
| **Modal** | dialog, drawer (right), bottom-sheet (mobile) | Trap focus, Escape to close |
| **Badge** | status (present/absent/late), role, count | Color-coded per status |
| **Avatar** | image, initials, with-status-dot | Sizes: xs (24px) to xl (64px) |
| **Toast** | success, error, warning, info | Auto-dismiss 5s, action slot |
| **Sidebar** | collapsible, with-nested-nav | Persist collapse state in localStorage |
| **Tabs** | horizontal, underline variant | Keyboard arrow navigation |
| **Calendar** | month view, with-events overlay | Used for leave and holiday calendars |
| **Map** | Leaflet wrapper with marker clustering | For geo-fence editor and staff tracking |
| **Chart** | line, bar, doughnut, area | Responsive, dark-mode aware |
| **Skeleton** | text, card, table-row, avatar | Loading state placeholders |
| **EmptyState** | illustration + message + CTA | Per-module illustrations |

### 12.7 Page Layout Templates

**Admin Layout (Desktop)**
```
┌─────────────────────────────────────────────────────────────┐
│  Top Bar: [Logo] [Search] [Notifications🔔] [Profile▼]      │
├──────────┬──────────────────────────────────────────────────┤
│ Sidebar  │  Page Header: [Title] [Breadcrumbs] [Actions]   │
│          │──────────────────────────────────────────────────│
│ • Dash   │                                                  │
│ • Emp    │  Content Area                                    │
│ • Attend │  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│ • Leave  │  │ Stat Card│ │ Stat Card│ │ Stat Card│        │
│ • Payroll│  └──────────┘ └──────────┘ └──────────┘        │
│ • Field  │  ┌──────────────────────────────────────┐        │
│ • Reports│  │ Data Table / Chart / Content          │        │
│ • Settings│ └──────────────────────────────────────┘        │
├──────────┴──────────────────────────────────────────────────┤
│  Footer: [© FlowSync HR] [Version] [Support]               │
└─────────────────────────────────────────────────────────────┘
```

**Employee Layout (Mobile)**
```
┌──────────────────────┐
│ ← Back   [Title]   ⋮ │
├──────────────────────┤
│                      │
│   ┌──────────────┐   │
│   │  PUNCH IN    │   │
│   │   [GPS Icon] │   │
│   │   09:00 AM   │   │
│   └──────────────┘   │
│                      │
│  Today's Status      │
│  ┌────────────────┐  │
│  │ ✅ Present      │  │
│  │ In: 09:00       │  │
│  └────────────────┘  │
│                      │
│  Leave Balance       │
│  CL: 8  SL: 5  EL: 12│
│                      │
├──────────────────────┤
│ 🏠  📋  ✈️  💰  👤   │
│Home Attend Leave Pay Me│
└──────────────────────┘
```



## 13 Backend Architecture & Database Structure

### 13.1 API Architecture

The backend follows a layered architecture pattern deployed on Cloudflare Workers via Hono.js:

```
Request Flow:
  Client → Cloudflare WAF → Worker Entry → Middleware Pipeline → Route Handler → Service → DB → Response

Middleware Pipeline (executed in order):
  1. CORS (origin whitelist)
  2. Rate Limiter (sliding window via Cloudflare KV)
  3. Auth Guard (Supabase JWT verification)
  4. Tenant Resolver (extract org_id from JWT, set RLS context)
  5. RBAC Enforcer (role-based route access)
  6. Request Validator (Zod schema validation)
  7. Audit Logger (write-operation logging)
```

### 13.2 API Route Structure

| Method | Endpoint | Auth | Role | Description |
| --- | --- | --- | --- | --- |
| **Auth** | | | | |
| POST | `/api/v1/auth/login` | No | — | Email + password login |
| POST | `/api/v1/auth/magic-link` | No | — | Magic link request |
| POST | `/api/v1/auth/refresh` | Yes | Any | Refresh JWT token |
| POST | `/api/v1/auth/logout` | Yes | Any | Invalidate session |
| **Employees** | | | | |
| GET | `/api/v1/employees` | Yes | Admin | List org employees (paginated) |
| POST | `/api/v1/employees` | Yes | Admin | Create employee + send invite |
| GET | `/api/v1/employees/:id` | Yes | Admin/Self | Get employee profile |
| PATCH | `/api/v1/employees/:id` | Yes | Admin/Self | Update employee |
| POST | `/api/v1/employees/import` | Yes | Admin | Bulk CSV import |
| DELETE | `/api/v1/employees/:id` | Yes | Admin | Archive employee (soft delete) |
| **Attendance** | | | | |
| POST | `/api/v1/attendance/punch` | Yes | Employee | GPS punch-in/out with photo |
| GET | `/api/v1/attendance/live` | Yes | Admin | Real-time attendance status |
| GET | `/api/v1/attendance/records` | Yes | Admin/Self | Attendance records (filtered) |
| PATCH | `/api/v1/attendance/:id/override` | Yes | Admin | Manual override with reason |
| **Leave** | | | | |
| POST | `/api/v1/leave/apply` | Yes | Employee | Submit leave request |
| GET | `/api/v1/leave/requests` | Yes | Admin | Pending approval queue |
| PATCH | `/api/v1/leave/:id/approve` | Yes | Admin | Approve leave |
| PATCH | `/api/v1/leave/:id/reject` | Yes | Admin | Reject leave |
| GET | `/api/v1/leave/balances` | Yes | Admin/Self | Leave balances |
| **Payroll** | | | | |
| POST | `/api/v1/payroll/calculate` | Yes | Admin | Trigger monthly calculation |
| GET | `/api/v1/payroll/run/:period` | Yes | Admin | Get payroll run details |
| POST | `/api/v1/payroll/lock/:period` | Yes | Admin | Lock payroll period |
| GET | `/api/v1/payroll/payslips` | Yes | Self | Employee payslip list |
| GET | `/api/v1/payroll/payslips/:id/pdf` | Yes | Self/Admin | Download payslip PDF |
| **Field Staff** | | | | |
| POST | `/api/v1/field/location` | Yes | Employee | Broadcast GPS location |
| GET | `/api/v1/field/map` | Yes | Admin | Live staff positions |
| GET | `/api/v1/field/history/:empId` | Yes | Admin | Location log per employee |
| **Reports** | | | | |
| GET | `/api/v1/reports/attendance` | Yes | Admin | Attendance report (CSV/Excel) |
| GET | `/api/v1/reports/payroll` | Yes | Admin | Payroll summary report |
| GET | `/api/v1/reports/compliance` | Yes | Admin | PF/ESI statutory reports |
| GET | `/api/v1/reports/tasks` | Yes | Admin | Task completion & deadline reports |
| **Tasks** | | | | |
| GET | `/api/v1/tasks` | Yes | Admin/Self | List tasks (filtered by status, priority, assignee, deadline) |
| POST | `/api/v1/tasks` | Yes | Admin/Manager | Create new task with deadline and assignee(s) |
| GET | `/api/v1/tasks/:id` | Yes | Admin/Assignee | Get task detail with comments and activity |
| PATCH | `/api/v1/tasks/:id` | Yes | Admin/Assignee | Update task (status, priority, deadline, description) |
| DELETE | `/api/v1/tasks/:id` | Yes | Admin | Delete task (soft delete) |
| POST | `/api/v1/tasks/:id/comments` | Yes | Admin/Assignee | Add comment to task |
| PATCH | `/api/v1/tasks/:id/assign` | Yes | Admin/Manager | Reassign task to different employee(s) |
| POST | `/api/v1/tasks/bulk` | Yes | Admin | Bulk update tasks (status, priority, deadline) |
| GET | `/api/v1/tasks/dashboard` | Yes | Admin | Task analytics (overdue, completion rate, workload) |
| GET | `/api/v1/task-categories` | Yes | Admin | List task categories/labels |
| POST | `/api/v1/task-categories` | Yes | Admin | Create category/label |
| GET | `/api/v1/task-templates` | Yes | Admin | List recurring task templates |
| POST | `/api/v1/task-templates` | Yes | Admin | Create recurring task template |
| **Platform (Super Admin)** | | | | |
| GET | `/api/v1/platform/orgs` | Yes | SuperAdmin | List all organizations |
| POST | `/api/v1/platform/orgs` | Yes | SuperAdmin | Create organization |
| PATCH | `/api/v1/platform/orgs/:id` | Yes | SuperAdmin | Update org status |
| GET | `/api/v1/platform/audit-log` | Yes | SuperAdmin | Platform audit log |

### 13.3 Database Schema (Drizzle ORM)

#### Entity Relationship Diagram

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  organizations  │     │     users       │     │   employees     │
│─────────────────│     │─────────────────│     │─────────────────│
│ id (PK)         │◀────│ org_id (FK)     │     │ id (PK)         │
│ name            │     │ id (PK)         │────▶│ user_id (FK)    │
│ slug            │     │ email           │     │ org_id (FK)     │
│ status          │     │ role            │     │ department_id   │
│ settings (JSON) │     │ password_hash   │     │ manager_id (FK) │
│ created_at      │     │ last_login      │     │ emp_code        │
└─────────────────┘     └─────────────────┘     │ full_name       │
                                                │ designation     │
┌─────────────────┐     ┌─────────────────┐     │ date_of_joining │
│  departments    │     │ attendance_logs │     │ status          │
│─────────────────│     │─────────────────│     └─────────────────┘
│ id (PK)         │     │ id (PK)         │            │
│ org_id (FK)     │     │ employee_id(FK) │◀───────────┘
│ name            │     │ org_id (FK)     │
│ parent_id (FK)  │     │ punch_in        │     ┌─────────────────┐
│ manager_id (FK) │     │ punch_out       │     │  leave_requests │
└─────────────────┘     │ gps_lat/lng     │     │─────────────────│
                        │ photo_url       │     │ id (PK)         │
┌─────────────────┐     │ status          │     │ employee_id(FK) │
│ compensation    │     │ geo_fence_valid │     │ org_id (FK)     │
│─────────────────│     │ worked_hours    │     │ leave_type_id   │
│ id (PK)         │     └─────────────────┘     │ start_date      │
│ employee_id(FK) │                              │ end_date        │
│ org_id (FK)     │     ┌─────────────────┐     │ reason          │
│ base_salary     │     │  payroll_runs   │     │ status          │
│ hra             │     │─────────────────│     │ approved_by     │
│ special_allow   │     │ id (PK)         │     └─────────────────┘
│ custom (JSON)   │     │ org_id (FK)     │
│ effective_from  │     │ period          │     ┌─────────────────┐
└─────────────────┘     │ status          │     │ location_logs   │
                        │ locked_at       │     │─────────────────│
┌─────────────────┐     │ locked_by       │     │ id (PK)         │
│ payroll_items   │     └─────────────────┘     │ employee_id(FK) │
│─────────────────│                              │ org_id (FK)     │
│ id (PK)         │     ┌─────────────────┐     │ latitude        │
│ run_id (FK)     │     │   geo_fences    │     │ longitude       │
│ employee_id(FK) │     │─────────────────│     │ accuracy        │
│ gross_pay       │     │ id (PK)         │     │ recorded_at     │
│ pf_deduction    │     │ org_id (FK)     │     └─────────────────┘
│ esi_deduction   │     │ name            │
│ pt_deduction    │     │ polygon (JSON)  │     ┌─────────────────┐
│ tds             │     │ tolerance_m     │     │   audit_logs    │
│ net_pay         │     │ is_active       │     │─────────────────│
│ payslip_url     │     └─────────────────┘     │ id (PK)         │
└─────────────────┘                              │ org_id (FK)     │
                        ┌─────────────────┐     │ user_id (FK)    │
                        │  leave_types    │     │ action          │
                        │─────────────────│     │ entity_type     │
                        │ id (PK)         │     │ entity_id       │
                        │ org_id (FK)     │     │ changes (JSON)  │
                        │ name            │     │ ip_address      │
                        │ annual_quota    │     │ created_at      │
                        │ accrual_rule    │     └─────────────────┘
                        │ carryover_max   │
                        └─────────────────┘

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     tasks       │     │ task_comments   │     │ task_categories │
│─────────────────│     │─────────────────│     │─────────────────│
│ id (PK)         │────▶│ id (PK)         │     │ id (PK)         │
│ org_id (FK)     │     │ task_id (FK)    │     │ org_id (FK)     │
│ title           │     │ user_id (FK)    │     │ name            │
│ description     │     │ content         │     │ color           │
│ status          │     │ created_at      │     │ created_at      │
│ priority        │     └─────────────────┘     └─────────────────┘
│ deadline        │
│ created_by (FK) │     ┌─────────────────┐
│ category_id(FK) │     │ task_assignees  │
│ parent_task_id  │     │─────────────────│
│ is_recurring    │     │ id (PK)         │
│ recurrence_rule │     │ task_id (FK)    │
│ completed_at    │     │ employee_id(FK) │
│ created_at      │     │ assigned_at     │
│ updated_at      │     │ assigned_by(FK) │
└─────────────────┘     └─────────────────┘
```

#### Core Tables Summary

| Table | Description | Row-Level Security | Estimated Rows (per org, year 1) |
| --- | --- | --- | --- |
| `organizations` | Tenant registry | Super Admin only | 10–100 |
| `users` | Auth accounts | org_id match | 50–10,000 |
| `employees` | Employee profiles | org_id match | 50–10,000 |
| `departments` | Org hierarchy | org_id match | 5–50 |
| `attendance_logs` | Daily punch records | org_id match | 15,000–3M |
| `leave_types` | Leave type config | org_id match | 5–10 |
| `leave_requests` | Leave applications | org_id match | 500–50,000 |
| `leave_balances` | Current balances | org_id match | 250–50,000 |
| `holidays` | Holiday calendar | org_id match | 15–30 |
| `compensation` | Salary structures | org_id match | 50–10,000 |
| `payroll_runs` | Monthly runs | org_id match | 12 |
| `payroll_items` | Per-employee payroll | org_id match | 600–120,000 |
| `geo_fences` | Work site polygons | org_id match | 1–50 |
| `location_logs` | Field GPS pings | org_id match | 50,000–2M |
| `documents` | Employee files | org_id match | 200–50,000 |
| `audit_logs` | Immutable trail | org_id match | 5,000–500,000 |
| `notifications` | In-app alerts | user_id match | 10,000–1M |
| `tasks` | Task records with deadlines | org_id match | 500–100,000 |
| `task_assignees` | Task-employee assignments | org_id match | 500–100,000 |
| `task_comments` | Threaded comments per task | org_id match | 2,000–500,000 |
| `task_categories` | Custom labels/tags | org_id match | 5–50 |
| `task_templates` | Recurring task definitions | org_id match | 5–50 |

### 13.4 Row-Level Security Policy Pattern

```sql
-- Every tenant-scoped table follows this RLS pattern:
ALTER TABLE employees ENABLE ROW LEVEL SECURITY;

-- Policy: users can only see rows from their own organization
CREATE POLICY "tenant_isolation" ON employees
  USING (org_id = current_setting('app.current_org_id')::uuid);

-- Set per-request via Hono middleware:
-- SET LOCAL app.current_org_id = '<org_id_from_jwt>';
```

### 13.5 Background Jobs (Inngest)

| Job ID | Trigger | Schedule | Description | Timeout |
| --- | --- | --- | --- | --- |
| `attendance/mark-absent` | Cron | Daily 23:59 IST | Mark unrecorded employees as absent, calc hours | 120s |
| `payroll/monthly-calc` | Cron | 1st of month 02:00 IST | Calculate payroll for all active employees | 300s |
| `payroll/generate-payslips` | Event | After payroll lock | Generate PDF payslips and email via Resend | 600s |
| `leave/monthly-accrual` | Cron | 1st of month 00:00 IST | Credit leave balances per accrual rules | 60s |
| `leave/expiry-check` | Cron | 1st of month 00:30 IST | Expire carryover leave past deadline | 30s |
| `notifications/digest` | Cron | Daily 08:00 IST | Send daily email digest of pending approvals and upcoming task deadlines | 60s |
| `tasks/deadline-reminder` | Cron | Daily 09:00 IST | Send reminder emails for tasks due within 24 hours | 60s |
| `tasks/mark-overdue` | Cron | Every hour | Update status to OVERDUE for tasks past deadline that are not completed | 30s |
| `tasks/generate-recurring` | Cron | Daily 00:15 IST | Generate new task instances from recurring templates based on recurrence rules | 60s |
| `cleanup/location-logs` | Cron | Weekly Sunday 03:00 | Archive location logs older than 90 days | 120s |

---

## 14 Implementation Plan & Build Sequence

### 14.1 Phase 1 — Foundation & Architecture (Weeks 1–3)

| Week | Tasks | Owner | Deliverables |
| --- | --- | --- | --- |
| **Week 1** | Monorepo init (Bun workspace + Turbo), SvelteKit scaffold, Hono scaffold, Supabase project creation, Drizzle config | Eng Lead + Backend | Running dev servers, DB connection verified |
| **Week 1** | Design system setup: Skeleton UI + Tailwind config, color tokens, typography, base layout components | Frontend | Theme applied, sidebar + topbar rendering |
| **Week 2** | Complete Drizzle schema (all 17 tables), generate initial migration, seed script for dev data | Backend | `bun run db:migrate` + `bun run db:seed` working |
| **Week 2** | Supabase Auth integration: email/password + magic link, JWT middleware in Hono, login/register pages | Full Stack | End-to-end auth flow working |
| **Week 3** | RBAC middleware, tenant resolver middleware, RLS policies for all tables, rate limiter (Cloudflare KV) | Backend | Role-based access enforced on all routes |
| **Week 3** | CI/CD: GitHub Actions (lint → type-check → test → build → deploy), Cloudflare Pages + Workers deploy, preview environments per PR | DevOps | PR triggers preview URL, main triggers prod |

**Phase 1 Exit Criteria (Milestone M1):**
- [ ] Monorepo builds and deploys via CI/CD
- [ ] Auth flow complete (login → dashboard redirect by role)
- [ ] RLS policies prevent cross-org data access (verified by test)
- [ ] Preview environments functional on PR creation

### 14.2 Phase 2 — Core HR Modules (Weeks 4–9)

| Week | Tasks | Owner | Deliverables |
| --- | --- | --- | --- |
| **Week 4** | Employee CRUD API endpoints + Zod validators, employee list page (DataTable), employee detail page (tabbed) | Full Stack | Admin can create, view, edit, archive employees |
| **Week 5** | Onboarding workflow: invite email (Resend), set-password page, document upload (Supabase Storage), admin review pipeline UI | Full Stack | End-to-end onboarding in < 5 minutes |
| **Week 5** | Department/org hierarchy API + tree view UI, manager assignment, bulk CSV import with validation | Full Stack | Org structure visualized, bulk import functional |
| **Week 6** | Attendance punch API: GPS capture, Turf.js geo-fence validation, photo upload, punch status logic | Backend | Punch-in endpoint validates location and stores data |
| **Week 6** | Attendance punch UI: mobile PWA punch screen (3-tap flow), camera integration (Capacitor), GPS permission | Frontend | Employee can punch from mobile in 3 taps |
| **Week 7** | Geo-fence management: Leaflet polygon editor, admin CRUD for work sites, tolerance config | Full Stack | Admin draws geo-fences on map |
| **Week 7** | Attendance admin dashboard: real-time via Supabase Realtime, present/absent/late counts, department filter | Full Stack | Live dashboard updates on new punches |
| **Week 8** | Leave types config, leave application form, multi-level approval workflow (DAG), email notifications | Full Stack | Employee applies, manager approves/rejects |
| **Week 8** | Leave balance engine, accrual logic, carryover/expiry rules, holiday calendar CRUD | Backend | Balances auto-update on approval/rejection |
| **Week 9** | Leave calendar UI (team view), balance dashboard, attendance manual override with audit, shift management | Full Stack | Admin has full leave and attendance oversight |
| **Week 10** | Task Management: tasks CRUD API + Zod validators, Kanban board UI (drag-and-drop), task list/table view with filters (status, priority, deadline, assignee) | Full Stack | Admin creates tasks, employee views personal tasks |
| **Week 10** | Task assignment with notifications (Resend + in-app), task detail page with comments and activity log, deadline reminder cron (Inngest), overdue marking job, task dashboard for admins | Full Stack | Full task lifecycle working with deadline alerts |

**Phase 2 Exit Criteria (Milestone M2):**
- [ ] Employee lifecycle (create → onboard → manage → archive) functional
- [ ] Attendance punch with GPS validation working on mobile
- [ ] Real-time dashboard updates in < 500ms
- [ ] Leave apply → approve → balance update flow complete
- [ ] Task creation → assignment → status update → completion flow working
- [ ] Task deadline reminders and overdue alerts firing correctly
- [ ] Internal alpha deployed and tested by team

### 14.3 Phase 3 — Payroll & Compliance (Weeks 10–14)

| Week | Tasks | Owner | Deliverables |
| --- | --- | --- | --- |
| **Week 10** | Compensation profile API + UI: base salary, HRA, allowances, custom components per employee | Full Stack | Admin configures salary structure |
| **Week 11** | Payroll calculation engine: aggregate attendance, LOP, OT, statutory deductions (PF 12%, ESI 0.75%, PT, TDS) | Backend | Correct net pay for all test cases |
| **Week 12** | Payroll admin dashboard: review all calculations, manual adjustment interface, lock mechanism | Full Stack | Admin reviews and locks payroll |
| **Week 13** | PDF payslip generation (pdf-lib), Resend email delivery, employee payslip history view | Full Stack | Payslips generated and emailed post-lock |
| **Week 13** | Inngest cron setup: monthly payroll trigger, attendance EOD job, leave accrual cron | Backend | Automated monthly payroll flow |
| **Week 14** | Statutory reports: PF challan export, ESI report, Form 16 data, CSV/Excel generation (SheetJS) | Full Stack | Compliance reports match manual verification |

**Phase 3 Exit Criteria (Milestone M3):**
- [ ] Payroll for 100-employee test org produces zero-error results
- [ ] Payslip PDFs generated and emailed within 5 minutes of lock
- [ ] PF/ESI reports verified with 0% variance
- [ ] Payroll lock makes attendance data read-only

### 14.4 Phase 4 — Field Staff, Reports & Mobile (Weeks 15–18)

| Week | Tasks | Owner | Deliverables |
| --- | --- | --- | --- |
| **Week 15** | Field staff GPS broadcast (Capacitor background geolocation), location API, Supabase Realtime for live updates | Full Stack | Hourly GPS pings from mobile |
| **Week 16** | Admin map view (Leaflet + marker clustering), route history playback, site check-in feature | Full Stack | Admin sees live staff positions on map |
| **Week 17** | Analytics dashboards: executive KPIs (Chart.js), attendance trends, leave analytics, department comparison | Frontend | Visual dashboards for all HR metrics |
| **Week 17** | Custom report builder: field selector, filters, groupings, CSV/Excel/PDF export | Full Stack | Admin builds and exports custom reports |
| **Week 18** | Mobile PWA optimization: service worker caching, offline punch queue, push notifications (Capacitor), app manifest | Frontend | PWA installable with offline capability |
| **Week 18** | Attendance/payroll/leave report views with export, notification center UI | Full Stack | All reports exportable |

**Phase 4 Exit Criteria (Milestone M4):**
- [ ] Field staff positions update on admin map within 60 seconds
- [ ] All analytics dashboards rendering with real data
- [ ] Reports export to CSV/Excel with no data truncation
- [ ] PWA installable and functional on mid-range Android

### 14.5 Phase 5 — QA, Security & Launch (Weeks 19–24)

| Week | Tasks | Owner | Deliverables |
| --- | --- | --- | --- |
| **Week 19–20** | Full regression test suite: unit tests (Vitest), integration tests (Hono test client), E2E tests (Playwright), target 80% coverage on payroll engine | QA + All | Test suite passing in CI |
| **Week 20** | Load testing with k6: 500 concurrent users, p95 < 800ms on attendance, identify and fix bottlenecks | Backend + DevOps | Load test report, performance optimized |
| **Week 21** | Security audit: OWASP Top 10 checklist, penetration test (multi-tenant isolation), JWT review, RLS verification | Backend + DevOps | Pen test report, all critical issues resolved |
| **Week 21** | WCAG 2.1 AA audit: contrast ratios, keyboard nav, screen reader, focus management | Frontend + QA | Accessibility report, issues fixed |
| **Week 22** | Stakeholder UAT: HR Manager validates all workflows, Finance validates payroll, Employee reps test mobile | QA + Product | UAT sign-off document |
| **Week 23** | Documentation: API docs (OpenAPI/Swagger), user guides, admin manual, deployment runbook | All | Docs published |
| **Week 24** | Production launch: DNS cutover, monitoring setup (Cloudflare Analytics + Supabase Dashboard), incident response playbook, post-launch hotfix plan | DevOps + Eng Lead | Production live, monitoring active |

**Phase 5 Exit Criteria (Milestone M5 + M6):**
- [ ] Test coverage ≥ 80% payroll, ≥ 70% all other
- [ ] Load test: 500 users, p95 < 800ms, zero 5xx
- [ ] Penetration test passed (no cross-tenant leakage)
- [ ] WCAG 2.1 AA compliant
- [ ] UAT signed off by all stakeholders
- [ ] Production deployed with monitoring

### 14.6 Risk Register

| ID | Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| R-01 | Cloudflare Workers 10ms CPU limit exceeded by payroll engine | Medium | High | Offload heavy computation to Inngest (no CPU limit), batch processing |
| R-02 | Supabase free-tier row limits hit during development | Low | Medium | Monitor usage dashboard, optimize seed data, use separate dev/staging projects |
| R-03 | GPS accuracy inconsistent on low-end Android devices | Medium | Medium | Configurable geo-fence tolerance (50m–500m), manual override option |
| R-04 | Payroll statutory deduction rules change mid-development | Low | High | Externalize rates in org settings table (not hardcoded), Legal review gate before Phase 3 |
| R-05 | Team member unavailability (5-person team, no contractors) | Medium | High | Cross-train on critical modules, pair programming on payroll engine, documentation |
| R-06 | Supabase Realtime connection drops on poor mobile networks | Medium | Medium | Reconnect logic with exponential backoff, polling fallback for attendance |
| R-07 | Email deliverability issues with Resend | Low | Medium | Email delivery monitoring, retry queue via Inngest, in-app notification as fallback |

### 14.7 Definition of Done (per feature)

- [ ] Code reviewed and approved (≥1 reviewer)
- [ ] Unit tests written and passing
- [ ] Zod validation on all API inputs
- [ ] RLS policy covers new tables
- [ ] Audit log entries for admin write operations
- [ ] Responsive UI tested at 375px and 1280px
- [ ] Error states and loading states implemented
- [ ] TypeScript strict mode — no `any` types
- [ ] Merged to main, deployed to preview

---

## Appendix A: Assumptions & Constraints

### A.1 Assumptions
* All development team members have access to GitHub, Supabase, and Cloudflare free-tier accounts
* The client organization has a stable internet connection for cloud-based access (no on-premise deployment in v1)
* Biometric hardware vendors will provide webhook APIs or SDK access for integration (FR-AT-04)
* Legal and compliance review of statutory deduction logic will be completed before Phase 3 launch
* Employee mobile devices support modern browsers (Chrome 90+, Safari 14+) for PWA functionality
* Geo-fence boundaries will be configured by Admin before field staff begin using the system
* Email deliverability is assumed at 95%+ with Resend; SMS fallback is out of scope for v1

### A.2 Constraints
* Infrastructure must remain within zero-cost tier limits throughout the 6-month development period
* No React or Next.js in the frontend stack (per project specifications)
* All data must remain within Supabase ap-south-1 region to comply with Indian data residency requirements
* Backend must be deployable on Cloudflare Workers (10ms CPU limit per request for most endpoints)
* Team size is capped at 5 engineers; no contractor budget in v1 development phase

### A.3 Document Revision History
| Version | Date | Author | Description |
| --- | --- | --- | --- |
| 1.0 | April 2026 | Product Team | Initial release — complete PRD for FlowSync HR v1.0 |
| 2.0 | April 2026 | Product Team | Extended PRD v2 — Application Flow, Tech Stack, Design System, Backend Architecture, Database Schema, Implementation Plan |
| 2.1 | April 2026 | Product Team | Added Task Management with Deadlines module (FR-TM-01 to FR-TM-12) — Kanban board, deadline tracking, recurring tasks, overdue alerts |

*FlowSync HR — Product Requirements Document v2.0 — Confidential*
