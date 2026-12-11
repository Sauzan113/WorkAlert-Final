# WorkAlert Software Requirements Specification (SRS) — Version 4.2

**Project Team:** WorkAlert Project Team  
**Team members:** Saujan Neupane, Sahani Sukhal, Sachin Thakur, Samir Dhakal, Mahmud, Bunyod  
**Official URL selected by the team:** https://workalerts.vercel.app

This Software Requirements Specification describes the functional, non-functional, architectural, and data requirements for WorkAlert, the team's real-time job portal. The team-selected deployment URL recorded for this document is https://workalerts.vercel.app. This document is based on the supplied application source repository and existing project documentation. Code inspection indicates that implementation files are present in the repository; it does not establish that every feature has passed live acceptance testing. WorkAlert is intended to connect job seekers and local employers through a unified account for job discovery, one-click applications, job posting, applicant review, and real-time text chat and Jitsi Meet voice/video calls.

## 1. Introduction
### 1.1 Purpose & Product Vision
WorkAlert is a web-based job portal intended to connect job seekers and employers, with a focus on local opportunities and a unified account experience.

### 1.2 Product Scope & Core Capabilities
- Authentication: email/password, email OTP, and Google OAuth where enabled.
- Job discovery: authenticated users can browse and filter job listings.
- Applications: users can apply to jobs and track application status.
- Employer workflow: employers can post jobs and review applicants.
- Communication: approved applications can unlock real-time chat and Jitsi Meet call links.
- Notifications and administration: in-app alerts, reports, support tickets, and admin moderation.
- Localization: English, Korean, and Nepali interface resources.
- Currency display: KRW/USD conversion support.

### 1.3 User Roles
- Guest: can access the sign-up/login entry point. Job browsing currently requires authentication according to the reviewed route and database access rules.
- Job Seeker: maintains a profile and resume, applies to jobs, tracks application status, and communicates after approval.
- Employer: manages owned job postings and reviews applications.
- Administrator: accesses protected administration features when the account has admin privileges.

## 2. System Architecture & UML Diagrams
This section documents the System Context Diagram, Use Case Diagram, Serverless Cloud Architecture, Domain Class Diagram, PostgreSQL ERD, and four sequence diagrams. The existing diagrams are retained in the editable Word document.

## 3. Database & Storage Specification
The reviewed SQL setup scripts define nine application-owned public tables: profiles, jobs, applications, conversations, messages, notifications, reports, support_tickets, and app_settings. Supabase also manages auth.users separately. Live database policy state still needs verification.

## 4. Functional Requirements
| ID | Requirement | Summary |
|---|---|---|
| FR1 | Sign Up & Login | Email/password, email OTP, and Google OAuth where configured. |
| FR2 | Browse & Filter Jobs | Authenticated users browse and filter jobs; guests are not described as having job-feed access. |
| FR3 | Apply & Track Status | Logged-in users apply to open jobs and track status. |
| FR4 | Post & Manage Jobs | Employers manage their own job postings. |
| FR5 | Review Applicants | Employers review applicants and update application status. |
| FR6 | Chat & Voice/Video Calls | Approval unlocks private chat and Jitsi call links; rejection applies read-only behavior. |
| FR7 | Real-Time Notifications | SQL triggers and realtime UI provide notifications. |
| FR8 | Admin Governance Panel | Admin users manage moderation, reports, support, and announcements. |
| FR9 | Three-Language Support | English, Korean, and Nepali resources are included. |

## 5. Non-Functional Requirements
Security, realtime responsiveness, mobile usability, input validation, upload restrictions, and KRW/USD conversion are specified in the source SRS. Performance and security targets must not be marked as passed until measured and documented.

## 6. Verification & Live Deployment Results
Repository inspection confirms implementation artifacts exist. It does not prove that all production workflows, performance targets, or security acceptance tests have passed. Live verification should be supported by dated screenshots, test records, or deployment logs.

## 7. Source Review Notes and Verification Status
- The repository was reviewed for source files, route behavior, SQL schema/policies, and documented integrations.
- Nine application-owned public tables are listed above; Supabase auth.users is managed separately.
- Named module assignments are project planning information, not proof of individual contribution.
- Live Supabase configuration, production workflows, and third-party credentials require direct verification.

## Project Team RACI
| Workstream | WorkAlert Project Team | Admin | Employer | Job Seeker |
|---|---|---|---|---|
| Requirements & design | A/R | C | C | I |
| Build & deploy | A/R | I | I | I |
| Database security | A/R | C | I | I |
| Post & manage jobs | I | C | A/R | I |
| Apply & update profile | I | I | I | A/R |
| Review applicants | I | I | A/R | I |
| Moderation and support | C | A/R | I | I |

*This Markdown copy is the repository-readable version. The editable Word version is provided separately in the conversation.*
