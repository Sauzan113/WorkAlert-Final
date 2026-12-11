# WorkAlert Team — Requirements Traceability Matrix (RTM) v4.2

**Project Team:** WorkAlert Project Team  
**Members:** Saujan Neupane, Sahani Sukhal, Sachin Thakur, Samir Dhakal, Mahmud, Bunyod

## Traceability and verification status
The requirement mapping and module assignments are planning records. Status is recorded as **Implemented in repository; live verification evidence pending** until dated test evidence is attached.

| ID | Requirement | Assigned team member | Module | Verification status |
|---|---|---|---|---|
| FR-01 | Authentication and unified accounts | Samir Dhakal | Auth, profiles, account security | Implemented in repository; live verification evidence pending |
| FR-02 | Authenticated job browsing | Sachin Thakur | Job search and filtering | Implemented in repository; live verification evidence pending |
| FR-03 | Profile and resume management | Sahani Sukhal | Seeker profile and UX | Implemented in repository; live verification evidence pending |
| FR-04 | Job search and filtering | Sachin Thakur | Job feed and filters | Implemented in repository; live verification evidence pending |
| FR-05 | Currency conversion | Sachin Thakur | KRW/USD display | Implemented in repository; live verification evidence pending |
| FR-06 | User interface localization | Sahani Sukhal | English, Korean, Nepali | Implemented in repository; live verification evidence pending |
| FR-07 | Job applications | Saujan Neupane | One-click applications | Implemented in repository; live verification evidence pending |
| FR-08 | Manage job postings | Sachin Thakur | Employer job management | Implemented in repository; live verification evidence pending |
| FR-09 | Review applicants | Saujan Neupane | Applicant review and status | Implemented in repository; live verification evidence pending |
| FR-10 | Approved-user chat and calls | Mahmud | Realtime chat and Jitsi | Implemented in repository; live verification evidence pending |
| FR-11 | Notifications | Mahmud | Realtime notifications | Implemented in repository; live verification evidence pending |
| FR-12 | Reports, support and admin | Bunyod | Admin and moderation | Implemented in repository; live verification evidence pending |
| NFR-01 | Row-Level Security and validation | Samir Dhakal | Database access control | Implemented in repository; live verification evidence pending |
| NFR-02 | Realtime responsiveness | Mahmud | Realtime updates | Implemented in repository; live verification evidence pending |
| NFR-03 | Mobile usability | Sahani Sukhal | Responsive UI | Implemented in repository; live verification evidence pending |
| NFR-04 | Spam prevention and validation | Samir Dhakal | Validation and limits | Implemented in repository; live verification evidence pending |
| NFR-05 | KRW/USD pay clarity | Sachin Thakur | Currency support | Implemented in repository; live verification evidence pending |

## Team & module assignments
| Team member | Primary module focus |
|---|---|
| Saujan Neupane | Project coordination, applications and applicant review |
| Sahani Sukhal | Requirements, UX/UI, seeker profile and localization |
| Sachin Thakur | Job search, job posting and currency conversion |
| Samir Dhakal | Authentication, unified accounts and database security |
| Mahmud | Realtime chat, Jitsi calls, notifications and QA |
| Bunyod | Admin panel, moderation, support tickets and SQL scripts |

## RACI Matrix
| Workstream | WorkAlert Project Team | Admin | Employer | Job Seeker |
|---|---|---|---|---|
| Requirements and design | A/R | C | C | I |
| Build and deploy | A/R | I | I | I |
| Database security | A/R | C | I | I |
| Post and manage jobs | I | C | A/R | I |
| Apply and update profile | I | I | I | A/R |
| Review applicants | I | I | A/R | I |
| Moderation and support | C | A/R | I | I |

## Audit notes
- The official URL selected by the team is https://workalerts.vercel.app.
- The reviewed jobs route and access rules require authentication for job browsing.
- The SQL setup scripts define nine application-owned public tables, plus the separately managed Supabase auth.users table.
- The RTM does not claim live test completion without dated screenshots, logs, or reproducible results.
- Module assignments do not independently prove each member's contribution.
