# WORKALERT — Final Project Report

**Project title:** WorkAlert: Local Job-Searching and Applicant–Employer Messaging Platform  
**University:** Dongshin University  
**Course:** Software Engineering / Systems Analysis and Design  
**Instructor:** Ibrahim Musa  
**Group:** B — WorkAlert Project Team  
**Submission period:** December 2026  
**Team-selected website:** https://workalerts.vercel.app

## Team Members

| No. | Student name | Student ID |
|---:|---|---|
| 1 | Saujan Neupane | 2401418 |
| 2 | Samir Dhakal | |
| 3 | Sukhal Sahani | |
| 4 | Sachin Thakur | |
| 5 | Bunyod | |
| 6 | Mahmud | |

> The five unconfirmed student IDs are intentionally left blank for the team to complete.

---

## Document Control

| Item | Description |
|---|---|
| Document | Final Project Report |
| Version | Draft 1.2 |
| Prepared by | Group B – WorkAlert Project Team |
| Date | December 2026 |
| Documentation repository | https://github.com/Sauzan113/WorkAlert-Final |
| Application source repository | https://github.com/gudusahani786/work-alert-app |
| Selected website | https://workalerts.vercel.app |

## Abstract

WorkAlert is a web-based job-searching and applicant–employer communication platform. The project aims to bring job discovery, vacancy management, applications, applicant review, and communication into one application. A user account can support both job-seeking and employer activities. The system also includes profile and resume management, notifications, administration features, language resources, and currency display support.

The application source reviewed for this report uses Next.js, React, TypeScript, Tailwind CSS, and Supabase services. Supabase provides authentication, PostgreSQL data storage, row-level security, realtime features, and file storage. The selected hosting platform is Vercel. Jitsi links are used for external voice/video calls.

This report describes the project background, objectives, feasibility, requirements, design, database structure, implementation baseline, testing approach, team organisation, deployment context, and remaining work. It distinguishes between features identified in the source code and SQL scripts, and features that still require live verification. Repository inspection is not presented as proof that all production workflows have passed testing.

## Table of Contents

1. Introduction
2. Project Planning and Feasibility Study
3. Requirements Analysis
4. System Architecture and Technology
5. System Design and UML Diagrams
6. Database Design
7. User Interface and Screenshots
8. Implementation Overview
9. Testing and Evaluation
10. Project Management and Team Responsibilities
11. Deployment, GitHub and Demonstration
12. Conclusion and Future Improvements
13. References
14. Appendices

---

# 1. Introduction

## 1.1 Background

Finding suitable local employment can require job seekers to search through multiple websites, social media posts, and other sources. Small and local employers may also need a straightforward way to publish vacancies, receive applications, and communicate with applicants. When these activities happen across separate services, users may find it difficult to follow the application process.

WorkAlert was selected as a university software engineering project to provide a shared platform for job seekers and employers. It combines job listings, search and filtering, vacancy management, applications, applicant review, and messaging in one web application.

## 1.2 Problem Statement

The project addresses several common difficulties:

- Job information may be spread across different websites and channels.
- Applicants may have difficulty tracking the status of applications.
- Employers need a convenient way to publish vacancies and review applicants.
- Applicants and employers need a private channel for communication after an application is approved.
- Users may need to manage profile information and resumes separately from job applications.

WorkAlert aims to organise these activities through a single account-based platform.

## 1.3 Aim

The aim of WorkAlert is to develop a web application that connects job seekers and employers and supports the main activities involved in finding, posting, applying for, and reviewing local job opportunities.

## 1.4 Objectives

The main objectives are to:

1. Provide account registration and sign-in.
2. Allow authenticated users to search and filter job vacancies.
3. Allow users to maintain profiles and upload resumes.
4. Allow employers to create and manage job postings.
5. Allow job seekers to apply for vacancies and track application status.
6. Allow employers to review applications and update their status.
7. Enable private messaging for approved applications.
8. Provide notifications and administrative tools.
9. Provide English, Korean, and Nepali language resources.
10. Present pay information with KRW/USD currency support.

## 1.5 Project Scope

### Included in the reviewed application scope

- Account access using the authentication methods configured in Supabase.
- User profile and resume management.
- Authenticated job search, filtering, and job details.
- Employer job posting and management.
- Job application submission and status updates.
- Messaging between the participants of an approved application.
- Jitsi call links shared through the messaging experience.
- Notifications, reports, support tickets, and administrator functions.
- English, Korean, and Nepali language resources.
- KRW/USD pay display support.

### Scope boundaries

- Logged-out visitors are limited to the account-entry experience; the reviewed application notes and access rules do not describe a public guest job feed.
- Voice/video calling is provided through external Jitsi links. WorkAlert does not host its own native calling infrastructure.
- A separate Express.js backend was not confirmed in the inspected package configuration. The reviewed application is a Next.js application.
- Live production acceptance testing, performance measurements, and live database policy verification are still required before claiming that all requirements have passed.

## 1.6 Intended Users

| User type | Main activities |
|---|---|
| Guest | Open the sign-in and account-creation entry points. |
| Authenticated user / job seeker | Manage profile, search jobs, apply, track applications, and communicate after approval. |
| Employer | Create and manage vacancies, review applicants, and update application statuses. |
| Administrator | Manage users, jobs, reports, notifications, support tickets, and application settings. |

A single authenticated account can perform job-seeking and employer activities. These are activities within the account model rather than separate registration systems.

## 1.7 Report Method

This report is based on the team's project documentation and a source-level review of the application repository and SQL setup scripts. The review identifies technologies, routes, application areas, database tables, and access-control logic. Any workflow that has not been tested in the live application is marked as requiring verification.

# 2. Project Planning and Feasibility Study

## 2.1 Development Approach

The project is organised into a series of software development activities:

1. **Planning:** identify the problem, project objectives, users, and scope.
2. **Requirements analysis:** identify functional and non-functional requirements.
3. **System design:** prepare architecture, data relationships, use cases, and workflow diagrams.
4. **Implementation:** develop the web interface, application logic, authentication, database access, and supporting features.
5. **Testing:** check user workflows, permissions, input validation, and interface behaviour.
6. **Deployment and review:** publish the application, collect evidence, correct issues, and prepare the final documentation.

The activities are iterative. Findings from implementation and testing may require updates to the requirements and design documents.

## 2.2 Technical Feasibility

The selected technologies support the type of application planned for WorkAlert:

- Next.js and React support the web interface and application routes.
- TypeScript provides typed application code.
- Tailwind CSS supports responsive interface styling.
- Supabase provides managed authentication, PostgreSQL, row-level security, realtime services, and storage.
- Vercel provides a deployment platform for the Next.js application.
- Jitsi provides an external service for call links.

The reviewed source repository contains these technologies and application areas. Technical feasibility is therefore supported by the existing source structure. However, final confirmation requires successful builds, correct environment configuration, and live workflow tests.

## 2.3 Operational Feasibility

The application is intended to support familiar activities: creating an account, maintaining a profile, searching vacancies, posting jobs, applying, reviewing applications, and messaging. These workflows are suitable for the intended users.

Operational readiness still depends on clear user guidance, accurate job information, administrator availability, support handling, and verification that the live access rules work correctly.

## 2.4 Economic Feasibility

The project uses managed and hosted services rather than requiring the team to operate its own physical server. This can reduce infrastructure setup and maintenance work. However, the actual cost depends on the Supabase and Vercel plans, storage and bandwidth usage, authentication/email configuration, and third-party service usage.

No verified project-wide cost statement is made in this report. The team should record the actual service plans and billing information before adding a final cost estimate.

## 2.5 Schedule Feasibility

The project can be organised into the phases listed in Section 2.1. A dated schedule should be added using the team's actual meeting notes, commits, and submission milestones. This report does not invent start dates, completion dates, or individual contribution dates.

## 2.6 Risks and Mitigation

| Risk | Possible effect | Mitigation |
|---|---|---|
| Incorrect production environment variables | Authentication or database features may fail. | Check deployment environment settings and test each enabled sign-in method. |
| Incorrect database access policies | Unauthorised users may access protected information. | Test RLS using separate seeker, employer, and administrator accounts. |
| Resume or image storage configuration errors | Uploads or authorised downloads may fail. | Verify storage buckets, file restrictions, and access policies. |
| External Jitsi or exchange-rate service unavailable | Call links or currency conversion may be unavailable. | Provide clear fallback behaviour and test external dependencies. |
| Incomplete test evidence | The report may overstate project completion. | Record actual results and attach dated screenshots or logs. |
| Unconfirmed individual responsibilities | Team contribution records may be inaccurate. | Confirm the shared RACI with all six members and retain meeting evidence. |

# 3. Requirements Analysis

## 3.1 Functional Requirements

| ID | Requirement | Expected system behaviour |
|---|---|---|
| FR-01 | Authentication and account management | Users can register, sign in, sign out, and use the configured password-recovery process. Email/password, email-code, and Google sign-in are available where enabled in the Supabase project. |
| FR-02 | Authenticated access | Logged-out visitors are directed to the account-entry experience. Job listings and application functions require authentication. |
| FR-03 | Profile and resume management | Users can maintain profile details, skills, experience, education, location, profile image, and PDF resume, subject to upload restrictions. |
| FR-04 | Job search and filtering | Authenticated users can search by job title, company, or location and filter by location, category, and job type. |
| FR-05 | Job details and pay display | Users can view job information, requirements, location, and pay. KRW/USD display uses exchange-rate support. |
| FR-06 | Job posting and management | Employers can create, edit, close, reopen, and delete their own job postings. |
| FR-07 | Job applications | Users can apply to open jobs. Duplicate applications, applications to a user's own job, and applications to closed jobs should be rejected. |
| FR-08 | Applicant review and status | Employers can review applications and set statuses such as Under Review, Approved, or Rejected. |
| FR-09 | Private messaging and calls | Approval enables a conversation for the application participants. Participants can exchange realtime messages and share Jitsi call links. |
| FR-10 | Notifications | The system provides in-app notifications for documented events such as applications, status changes, reports, and support replies. |
| FR-11 | Administration and moderation | Administrators can manage users, bans, jobs, reports, notifications, support tickets, announcements, and settings. |
| FR-12 | Language support | The interface provides English, Korean, and Nepali language resources. |

## 3.2 Non-Functional Requirements

| ID | Requirement | Description | Evidence still required |
|---|---|---|---|
| NFR-01 | Security and privacy | User, application, resume, and conversation data must be protected by authentication and access rules. | Live tests with separate account roles and database policy checks. |
| NFR-02 | Realtime responsiveness | Supported changes should appear without requiring a manual page refresh. | Timestamped tests and measured delivery delay. |
| NFR-03 | Usability and responsive layout | Main workflows should be understandable and usable on desktop and mobile screens. | Screenshots and usability checks at representative screen sizes. |
| NFR-04 | Input and abuse protection | Validation, upload restrictions, and rate-limit logic should reject invalid or excessive requests. | Boundary-value, invalid-file, and rate-limit tests. |
| NFR-05 | Currency clarity | Pay amounts should identify the currency and present KRW/USD conversion clearly. | Provider, cache, fallback, and displayed-value checks. |

## 3.3 Requirements Traceability

The requirements are mapped to design elements and test cases in the separate Requirements Traceability Matrix.

| Requirement group | Related test cases |
|---|---|
| FR-01 Authentication | TC-01 |
| FR-02 Access control | TC-02 |
| FR-03 Profile and uploads | TC-04 |
| FR-04 Job search | TC-03 |
| FR-05 Currency and job details | TC-12 |
| FR-06 Job management | TC-05 |
| FR-07 Applications | TC-06 |
| FR-08 Applicant review | TC-07 |
| FR-09 Messaging | TC-08 |
| FR-10 Notifications | TC-09 |
| FR-11 Administration | TC-10 |
| FR-12 Language support | TC-11 |
| NFR-01 to NFR-05 | TC-02, TC-04, TC-05, TC-06, TC-08, TC-09, TC-11, TC-12 |

The RTM is maintained at: [WorkAlert Team RTM](WorkAlert_Team_RTM_v4_2.md).

# 4. System Architecture and Technology

## 4.1 Architecture Overview

WorkAlert uses a web application architecture. A browser accesses the application hosted through Vercel. The Next.js application provides the user interface and application logic. Supabase supplies authentication, PostgreSQL database services, row-level security, realtime updates, and file storage. External services are used for Jitsi call links and currency conversion.

## 4.2 Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Web framework | Next.js 16 App Router | Application routes and web application structure. |
| UI library | React 19 | User interface components. |
| Programming language | TypeScript | Application logic and type definitions. |
| Styling | Tailwind CSS 4 | Interface styling and responsive layout. |
| Authentication | Supabase Auth | User registration and sign-in. |
| Database | Supabase PostgreSQL | Persistent application data. |
| Data access protection | PostgreSQL Row-Level Security | Restrict data access according to policies. |
| Realtime | Supabase Realtime | Deliver supported data changes. |
| File storage | Supabase Storage | Store profile images and resumes. |
| Hosting | Vercel | Host the Next.js application. |
| Call links | Jitsi Meet | External voice/video meeting links. |
| Currency | External exchange-rate service | Support KRW/USD pay display. |

The inspected package configuration identifies a Next.js application. A separately maintained Express.js backend was not confirmed.

## 4.3 Main Application Modules

- Account access and authentication.
- User profile and settings.
- Job search and job details.
- Employer job management.
- Applications and applicant review.
- Messaging and call links.
- Notifications.
- Reports and support.
- Administrator management.

# 5. System Design and UML Diagrams

The following diagrams describe the system at a conceptual level and are based on the reviewed source and SQL relationships. They should be read together with the implementation notes and database design. They do not prove that live production workflows have passed acceptance testing.

## 5.1 System Context Diagram

**Figure 1. WorkAlert system context**

```mermaid
flowchart LR
  U[Guest / Authenticated User] --> WA[WorkAlert Web Application]
  A[Administrator] --> WA
  WA <--> SB[Supabase Auth, PostgreSQL, RLS, Realtime, Storage]
  WA <--> J[Jitsi Meet]
  WA <--> FX[Exchange-rate Service]
  V[Vercel Hosting] --> WA
```

The diagram shows the main external actors and services. Users interact with the WorkAlert application, while Supabase supports the main backend functions. Jitsi and the exchange-rate service are external dependencies.

## 5.2 High-Level Architecture Diagram

**Figure 2. WorkAlert application architecture**

```mermaid
flowchart TB
  B[Desktop or Mobile Browser] --> HOST[Vercel Hosting]
  HOST --> N[Next.js App Router / React UI]
  N --> S[Supabase Client and Server Helpers]
  S --> AU[Supabase Auth]
  S --> DB[(PostgreSQL)]
  DB --> RLS[Row-Level Security]
  S --> RT[Supabase Realtime]
  S --> ST[Supabase Storage]
  N --> EX[External Jitsi and Exchange-rate Services]
```

The architecture uses managed services to reduce the need for a separately operated application server. Database access is controlled through the application's access logic and the configured database policies.

## 5.3 Use Case Diagram

**Figure 3. Main WorkAlert use cases**

```mermaid
flowchart LR
  Guest([Guest]) --> UC1((Register / Sign in))
  User([Authenticated user]) --> UC2((Manage profile))
  User --> UC3((Search and filter jobs))
  User --> UC4((Apply for a job))
  User --> UC5((Track applications))
  User --> UC6((Send messages))
  Employer([Employer activity]) --> UC7((Post and manage jobs))
  Employer --> UC8((Review applicants))
  Admin([Administrator]) --> UC9((Manage users and jobs))
  Admin --> UC10((Review reports and support))
  Admin --> UC11((Manage announcements and settings))
  User --> UC12((Receive notifications))
```

A single authenticated account may perform both job-seeking and employer activities. Administrator functions are restricted to authorised administrators.

## 5.4 Conceptual Class Diagram

**Figure 4. Conceptual domain class diagram**

```mermaid
classDiagram
  class AuthUser {
    +UUID id
    +email
  }
  class Profile {
    +UUID id
    +name
    +phone
    +location
    +resumeUrl
  }
  class Job {
    +UUID id
    +title
    +company
    +status
    +payMin
    +payMax
  }
  class Application {
    +UUID id
    +status
    +coverLetter
    +createdAt
  }
  class Conversation {
    +UUID id
    +applicationId
  }
  class Message {
    +UUID id
    +content
    +readAt
  }
  class Notification {
    +UUID id
    +type
    +isRead
  }
  AuthUser "1" --> "0..1" Profile : owns
  AuthUser "1" --> "0..*" Job : posts
  AuthUser "1" --> "0..*" Application : submits
  Job "1" --> "0..*" Application : receives
  Application "1" --> "0..1" Conversation : may open
  Conversation "1" --> "0..*" Message : contains
  AuthUser "1" --> "0..*" Notification : receives
```

This is a conceptual class model derived from the data entities. It is not a claim that the PostgreSQL database uses object-oriented classes.

## 5.5 Job Posting Sequence Diagram

**Figure 5. Employer job posting sequence**

```mermaid
sequenceDiagram
  actor Employer
  participant UI as WorkAlert Web App
  participant DB as Supabase PostgreSQL
  Employer->>UI: Open job creation form
  Employer->>UI: Enter vacancy details
  UI->>UI: Validate required fields
  UI->>DB: Insert job record
  DB-->>UI: Return saved job
  UI-->>Employer: Show new vacancy in My Jobs
```

The employer enters vacancy information through the application. The application validates the input and requests that the job record be saved. The live result should be confirmed using an employer test account.

## 5.6 Application and Approval Sequence Diagram

**Figure 6. Application review and approval sequence**

```mermaid
sequenceDiagram
  actor Applicant
  participant App as WorkAlert
  participant DB as Supabase PostgreSQL
  actor Employer
  Applicant->>App: Submit application
  App->>DB: Insert application
  DB-->>App: Application created
  Employer->>App: Review applicant
  App->>DB: Update application status
  alt Status is Approved
    DB->>DB: Create conversation if missing
    DB-->>App: Conversation available
    App-->>Applicant: Show Chat action
  else Status is Rejected
    DB-->>App: Status updated
    App-->>Applicant: Show Rejected status
  end
```

The diagram represents the expected relationship between application approval and access to messaging. The team should verify the behaviour with separate applicant and employer accounts.

## 5.7 Messaging Sequence Diagram

**Figure 7. Private messaging sequence**

```mermaid
sequenceDiagram
  actor Seeker
  participant UI as WorkAlert Chat
  participant DB as Supabase
  actor Employer
  Seeker->>UI: Send message
  UI->>DB: Insert message
  DB->>DB: Check conversation participant and application status
  DB-->>UI: Accept or reject write
  DB-->>Employer: Realtime message event
  Employer->>UI: Open conversation
  UI->>DB: Mark received messages as read
  UI-->>Seeker: Updated read state
```

The conversation is intended for the seeker and employer associated with the approved application. Access by unrelated users must be rejected.

## 5.8 Entity Relationship Diagram

**Figure 8. Main database relationships**

```mermaid
erDiagram
  AUTH_USERS ||--o| PROFILES : has
  AUTH_USERS ||--o{ JOBS : posts
  AUTH_USERS ||--o{ APPLICATIONS : submits
  JOBS ||--o{ APPLICATIONS : receives
  APPLICATIONS ||--o| CONVERSATIONS : may_create
  CONVERSATIONS ||--o{ MESSAGES : contains
  AUTH_USERS ||--o{ NOTIFICATIONS : receives
  AUTH_USERS ||--o{ REPORTS : submits
  AUTH_USERS ||--o{ SUPPORT_TICKETS : opens
  APP_SETTINGS {
    string key PK
    string value
  }
```

The diagram highlights the central relationships between users, jobs, applications, conversations, and messages. The complete field definitions and constraints are maintained in the SQL setup scripts in the application repository.

# 6. Database Design

## 6.1 Database Platform

The application uses Supabase PostgreSQL as its relational database. Supabase Auth manages authentication identities in its own authentication schema. The application data is stored in public-schema tables defined by the project's SQL setup scripts.

## 6.2 Application-Owned Tables

The reviewed SQL scripts define nine application-owned public tables:

| No. | Table | Purpose |
|---:|---|---|
| 1 | profiles | Stores user profile information. |
| 2 | jobs | Stores job vacancy details and ownership. |
| 3 | applications | Stores applications submitted for jobs. |
| 4 | conversations | Stores conversations associated with approved applications. |
| 5 | messages | Stores messages belonging to conversations. |
| 6 | notifications | Stores in-app notifications for users. |
| 7 | reports | Stores user-submitted reports. |
| 8 | support_tickets | Stores support requests. |
| 9 | app_settings | Stores application settings as key/value records. |

Supabase-managed `auth.users` is separate and is not counted among these nine application-owned public tables.

## 6.3 Main Relationships

- An authentication user may have an associated profile.
- An employer account can create multiple jobs.
- An applicant can submit applications for jobs.
- Each application links one job and one applicant. The SQL includes a uniqueness rule for the job/applicant pair.
- An application may have a related conversation.
- A conversation contains messages.
- A user can receive multiple notifications.
- A user can submit reports and open support tickets.
- Application settings are stored as key/value records.

## 6.4 Database Security

The reviewed SQL scripts enable Row-Level Security and define policies for important data areas. The source includes ownership checks for jobs, access rules for applications and conversations, administrator checks, and restrictions for banned accounts in key actions.

These findings describe the SQL source. The live Supabase project's current policies must be inspected and tested before the report can claim production security verification.

## 6.5 File Storage

The setup documentation describes Supabase Storage for profile images and resumes. Resume files are intended to be private and accessible only according to the relevant user/employer relationship. The actual live bucket names, file restrictions, and storage policies must be confirmed in the deployed Supabase project.

# 7. User Interface and Screenshots

## 7.1 Main Interface Areas

The reviewed feature documentation identifies the following application areas:

- Home and account access.
- Job listings, search, filters, and job details.
- Applications and application status.
- Employer dashboard, job editor, and applicant review.
- Profile and settings, including resume and image upload.
- Messages and Jitsi call-link actions.
- Notifications.
- Help and support.
- Administrator overview, users, jobs, reports, notifications, support, and settings.

## 7.2 Screenshot Evidence

The team has supplied screenshots captured from the deployed WorkAlert website during the review session. The evidence below records what is visible in those screenshots. Screenshots are evidence of the displayed interface and visible confirmation messages; they do not by themselves prove unshown backend rules, access-control behaviour, or workflows.

| Figure | Screenshot evidence received | What it demonstrates / limitation |
|---|---|---|
| UI-01 | Public homepage | Public landing page is displayed. |
| UI-02 | Authenticated jobs listing with search and filters | Job listing interface and available search/filter controls. |
| UI-03 | Job details page | Vacancy details and job information are displayed. |
| UI-04 | User profile page | Profile interface is displayed. Personal details should be masked before submission. |
| UI-05 | Employer dashboard showing zero jobs | Employer dashboard empty state. |
| UI-06 | Logged-out homepage with account-entry options | Login and registration entry points are visible; successful authentication is not proven by this image. |
| UI-07 | Jobs page with a search term and one displayed result | Search input and result display are visible; full filter correctness still needs a controlled test. |
| UI-08 | Edit Job form | Existing job details and editable fields are loaded into the form. |
| UI-09 | My Applications page showing three applications with Submitted status | Application list and displayed statuses are visible. |
| UI-10 | Logged-in homepage and welcome section | Signed-in landing page is displayed. |
| UI-11 | Second profile screenshot | Profile fields are visible; avoid exposing personal email in the final report. |
| UI-12 | Messages page with no conversations | Messaging page empty state; no message exchange is demonstrated. |
| UI-13 | My Jobs page showing the cleANING job as Open | Employer's posted-job list, job location/type, open status, and management controls are visible. |
| UI-14 | Edit form for the cleANING job | Existing job data is loaded for editing. |
| UI-15 | Green “Job updated” confirmation shared during the review | The user shared a screenshot showing the confirmation in chat, but a separate image file was not present in the two screenshot ZIP archives or the image files available for the evidence index. UI-16 shows the edited job details afterwards. |
| UI-16 | My Jobs page after the edit | Updated job details are visible in the list, supporting persistence of the edited values. |
| UI-17 | My Jobs page after closing the job | Green “Job closed” confirmation and Closed status are visible. |
| UI-18 | My Jobs page after reopening the job | Green “Job reopened” confirmation and Open status are visible. |
| UI-19 | Restaurant job details with “Applied · Status: Submitted” | A submitted application is visible on the job details page. This is a different job from the cleANING employer-management example; do not treat them as the same test record. |

**Evidence handling:** an evidence index has been added at [docs/evidence/README.md](evidence/README.md). It maps the original filenames to the figure references and records duplicate captures. The PNG files themselves have not yet been committed to the documentation repository. Before final submission, upload the original image files into `docs/evidence/` and embed them at the relevant figure locations. UI-15 is described from the screenshot shared in chat, but its separate image file was not present in the available ZIP archives. Mask personal email addresses and other private information. Keep captions factual and do not label an interface-only screenshot as proof of a completed transaction unless a confirmation or persisted result is visible.

# 8. Implementation Overview

## 8.1 Application Structure

The reviewed application is built with Next.js and React using TypeScript. The package configuration includes Next.js development, build, and start scripts. Tailwind CSS is used for styling.

## 8.2 Authentication and User Access

Supabase Auth is used for account authentication. The application documentation identifies email/password, email-code, and Google OAuth options where configured. Protected pages and database policies are intended to restrict access to authenticated users and authorised roles.

## 8.3 Job and Application Workflows

The application includes job search and filtering, employer job management, application submission, and applicant review areas. The SQL source includes data structures and policies related to jobs and applications. The expected workflow prevents duplicate applications and applications to an applicant's own or closed job.

## 8.4 Messaging and Realtime Features

The reviewed source includes conversations and messages. Supabase Realtime is used for supported updates. The feature documentation describes read receipts and unread counters. Jitsi links provide an external call option.

## 8.5 Administration and Support

The reviewed application includes administrative areas for users, jobs, reports, support tickets, notifications, announcements, and settings. Administrator operations include access checks in the reviewed source. Live role-based verification is still required.

## 8.6 Implementation Status Boundary

The statements in this chapter describe features and structures identified during source review. They do not mean every workflow has been tested in the production environment. Use the RTM and test evidence register to record the actual result of each test.

# 9. Testing and Evaluation

## 9.1 Testing Strategy

Testing should be carried out using separate accounts representing the relevant user roles. Each test record should include:

- Test case ID.
- Date and time.
- Tester.
- Environment (local, preview, or production).
- Account role.
- Preconditions and test data.
- Steps performed.
- Expected result.
- Actual result.
- Pass/fail outcome.
- Screenshot, log, or other evidence reference.

## 9.2 Test Case Summary

| Test ID | Test area | Main expected result |
|---|---|---|
| TC-01 | Authentication | Valid accounts can sign in; invalid attempts are rejected. |
| TC-02 | Guest and protected access | Signed-out users cannot access protected job/application pages. |
| TC-03 | Job search and filters | Results match the entered search and selected filters. |
| TC-04 | Profile and uploads | Valid profile information and permitted files are saved; invalid files are rejected. |
| TC-05 | Job management | Employers can manage their own jobs; other users cannot make unauthorised changes. |
| TC-06 | Application submission | A valid first application is accepted; duplicate, own-job, and closed-job attempts are rejected. |
| TC-07 | Applicant review | Employer status changes are visible to the applicant. |
| TC-08 | Approval and messaging | Approved participants can chat; unrelated users are denied. |
| TC-09 | Notifications | Relevant events create notifications for intended recipients. |
| TC-10 | Administrator permissions | Admin actions are available only to authorised administrators. |
| TC-11 | Language and responsive UI | Language resources switch and key layouts remain usable on mobile. |
| TC-12 | Currency and realtime | Currency conversion/fallback and realtime updates behave as documented. |

## 9.3 Current Testing Status

The following results are based on the screenshots and visible confirmation messages supplied during the review session. They are limited to the actions actually shown. Tests that require a different account, a backend policy check, or a workflow not visible in the screenshots remain unverified.

| Test area | Observed evidence | Current assessment |
|---|---|---|
| Sign-in / registration | Account-entry screen is visible. | Interface observed; successful sign-in and registration not verified by the supplied screenshots. |
| Job listing and search | Jobs listing, search/filter controls, and a search-term result are visible. | Interface observed; search/filter correctness needs a controlled comparison of expected and actual results. |
| Profile | Profile page is visible. | Interface observed; saving profile changes and resume upload not tested in this evidence set. |
| Employer job list | cleANING job is visible in My Jobs with Open status. | Observed. |
| Edit job | Edit form loaded; a “Job updated” confirmation appeared; updated details were subsequently visible in My Jobs. | Passed for the demonstrated job-edit flow. |
| Close job | “Job closed” confirmation appeared and the job was displayed as Closed. | Passed for the demonstrated close action. |
| Reopen job | “Job reopened” confirmation appeared and the job was displayed as Open. | Passed for the demonstrated reopen action. |
| Application list | My Applications showed three applications with Submitted status. | Interface and displayed records observed; employer review/status transition not tested. |
| Application submission | Restaurant job details displayed “Applied · Status: Submitted”. | Submitted state observed; duplicate/own-job/closed-job rejection rules not tested. |
| Messaging | Messages page showed no conversations. | Not tested; no message exchange was demonstrated. |
| Applicant approval/rejection | No screenshot of employer status review was supplied. | Not tested. |
| Notifications, administration, uploads, responsive layout, currency and RLS | No direct test evidence in this screenshot set. | Not tested in this evidence set. |

The Edit, Close, and Reopen results apply to the cleANING job shown in the employer dashboard. The submitted application screenshot refers to a separate Restaurant job. These records must not be combined into one end-to-end application test.

Update the separate RTM with these evidence-based statuses. Keep all other test cases as Not Tested or Verification Pending until the team performs them. Do not claim that all test cases passed.

## 9.4 Evaluation

The source review provides evidence that the application has a defined framework, data model, authentication integration, and major feature areas. The most important remaining evaluation work is live testing of account roles, access policies, uploads, application approval, messaging, notifications, administrator permissions, responsiveness, and external service behaviour.

# 10. Project Management and Team Responsibilities

## 10.1 Team Structure

The project is completed by a six-member group. Saujan Neupane is the team leader and coordinates integration of the report and project work. The team has requested equal participation, and individual module ownership has not yet been confirmed.

## 10.2 Proposed Shared-Responsibility RACI

| Workstream | Saujan | Samir | Sukhal | Sachin | Bunyod | Mahmud |
|---|---|---|---|---|---|---|
| Project coordination and report integration | A/R | R | R | R | R | R |
| Requirements and interface planning | A/R | R | R | R | R | R |
| Authentication and account security | A/R | R | R | R | R | R |
| Job search, job details and posting | A/R | R | R | R | R | R |
| Profile and language resources | A/R | R | R | R | R | R |
| Applications and applicant review | A/R | R | R | R | R | R |
| Messaging, calls and notifications | A/R | R | R | R | R | R |
| Administration, reports and support | A/R | R | R | R | R | R |
| Testing and evidence collection | A/R | R | R | R | R | R |

**R** = Responsible; **A** = Accountable. This is a proposed shared-responsibility matrix. All six members should review and confirm it. It is not proof of each member's completed contribution.

## 10.3 Contribution Evidence

The final submission should include actual contribution evidence where required by the instructor, such as meeting notes, task-board records, commits, reviewed documents, or signed team confirmation. Do not assign individual completed tasks without evidence or team agreement.

# 11. Deployment, GitHub and Demonstration

## 11.1 Project Repositories

- **Documentation repository:** https://github.com/Sauzan113/WorkAlert-Final
- **Application source repository:** https://github.com/gudusahani786/work-alert-app
- **Team-selected website:** https://workalerts.vercel.app

The documentation and application source are maintained in separate repositories. The documentation repository contains the SRS, RTM, diagrams, and project report. The application repository contains the web application and database setup scripts.

## 11.2 Hosting and External Services

The team-selected website is hosted through Vercel. Supabase is used for authentication, database, realtime, and storage services. Jitsi and the exchange-rate service are external dependencies.

The final report should include a deployment screenshot showing the actual deployed application and the date it was checked. The URL alone does not prove that every workflow is operating correctly.

## 11.3 Suggested Demonstration Flow

For a clear project demonstration, the team can show the following sequence using prepared test accounts:

1. Open the deployed website and show the account-entry page.
2. Sign in as a job seeker.
3. Open the job list and demonstrate search and filters.
4. Open a job detail page and show its information.
5. Submit an application to a suitable open job.
6. Sign in as the employer who owns that job.
7. Open the employer dashboard and review the application.
8. Change the application status to Approved.
9. Return to the applicant account and open the enabled conversation.
10. Send a test message and show the conversation update.
11. Show notifications and relevant profile features.
12. If time permits, demonstrate an administrator-only page using an authorised administrator account.

Use only test accounts and sample data. Do not display passwords, private user information, or real resumes belonging to other people during the presentation.

# 12. Conclusion and Future Improvements

## 12.1 Conclusion

WorkAlert is designed to bring local job search, vacancy management, applications, applicant review, and communication into one web application. The reviewed source identifies a Next.js and React application using TypeScript, Supabase services, and Vercel hosting. Its data model includes nine application-owned public tables, with Supabase authentication users managed separately.

The project documentation now provides a consistent basis for describing the requirements, architecture, database relationships, workflows, and proposed team responsibilities. However, source inspection is not a substitute for live acceptance testing. Before final submission, the team must attach real interface screenshots, complete the test register, verify live access policies and storage configuration, and confirm the team responsibility matrix.

## 12.2 Future Improvements

Possible future improvements include:

- More advanced job recommendations based on user skills and preferences.
- Additional job search filters and saved searches.
- Improved employer analytics for vacancy and application activity.
- More detailed accessibility and usability testing.
- Automated regression tests for important workflows.
- Better monitoring of external service availability.
- Additional verification of security, privacy, and performance under realistic usage.

# 13. References

1. WorkAlert application source repository. https://github.com/gudusahani786/work-alert-app
2. WorkAlert documentation repository. https://github.com/Sauzan113/WorkAlert-Final
3. WorkAlert team-selected website. https://workalerts.vercel.app
4. Next.js documentation. https://nextjs.org/docs
5. React documentation. https://react.dev/learn
6. TypeScript documentation. https://www.typescriptlang.org/docs/
7. Supabase documentation. https://supabase.com/docs
8. Tailwind CSS documentation. https://tailwindcss.com/docs
9. Vercel documentation. https://vercel.com/docs
10. Jitsi documentation. https://jitsi.github.io/handbook/

> Add the exact Systems Analysis and Design textbook details required by the course, including author, edition, year, and publisher, after checking the copy supplied by the instructor. Do not guess bibliographic details.

# 14. Appendices

## Appendix A — Documents

- Software Requirements Specification: [WorkAlert Team SRS](WorkAlert_Team_SRS_v4_2.md)
- Requirements Traceability Matrix: [WorkAlert Team RTM](WorkAlert_Team_RTM_v4_2.md)
- Project review and documentation audit: [Project Review Report](WorkAlert_Team_Project_Review_Report.md)

## Appendix B — Evidence to Add Before Final Submission

- [x] Public homepage and account-entry screenshots received.
- [x] Authenticated job-list and search/filter interface screenshots received.
- [x] Job details screenshot received.
- [x] Profile screenshot received; personal information must be masked.
- [x] Employer dashboard and My Jobs screenshots received.
- [x] Job edit form and successful update confirmation received.
- [x] Job close and reopen confirmation screenshots received.
- [x] My Applications screenshot received, showing three Submitted records.
- [ ] Employer applicant-review/status-change screenshot.
- [ ] Approved-application messaging screenshot.
- [ ] Notifications screenshot.
- [ ] Administrator dashboard screenshot.
- [ ] Mobile/responsive screenshot.
- [ ] Resume upload and profile-save test evidence.
- [ ] Deployment screenshot and date checked.
- [ ] Test records for TC-01 to TC-12.
- [ ] Live Supabase RLS and Storage verification evidence.
- [ ] Team confirmation of the proposed RACI.
- [ ] Remaining student IDs.
- [ ] Course textbook reference details.

## Appendix C — Verification Statement

This report uses source-level findings from the reviewed application repository and SQL scripts. Features described as present in source are not automatically considered verified in the live deployment. The team must update the testing and evidence sections after performing the actual checks.
