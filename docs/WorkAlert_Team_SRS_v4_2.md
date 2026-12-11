# WorkAlert: Local Job-Searching and Applicant–Employer Messaging Platform
## Software Requirements Specification (SRS)

**Dongshin University**  
**Course:** Software Engineering / Systems Analysis and Design  
**Instructor:** Ibrahim Musa  
**Group:** B — WorkAlert Project Team  
**Submission period:** December 2026  
**Project website selected by the team:** https://workalerts.vercel.app

### Team members

| No. | Student name | Student ID |
|---:|---|---|
| 1 | Saujan Neupane | 2401418 |
| 2 | Samir Dhakal |  |
| 3 | Sukhal Sahani |  |
| 4 | Sachin Thakur |  |
| 5 | Bunyod |  |
| 6 | Mahmud |  |

> This specification is based on inspection of the application source repository and the supplied project documents. It describes the intended and repository-documented system. A feature is not considered production-tested merely because related source code or SQL is present.

## Document control

| Item | Value |
|---|---|
| Document | Software Requirements Specification |
| Version | 4.3 — documentation audit revision |
| Project team | Group B – WorkAlert Project Team |
| Main documentation repository | https://github.com/Sauzan113/WorkAlert-Final |
| Application source repository | https://github.com/gudusahani786/work-alert-app |
| Team-selected website | https://workalerts.vercel.app |
| Last revised | December 2026 |

## 1. Introduction

### 1.1 Purpose
This document records the requirements and design baseline for WorkAlert. It is intended to help the project team, instructor, developers, and testers understand what the system is expected to do and how its main parts are organised.

### 1.2 Project background and problem
Job seekers often need to search across different sources, while small or local employers need a simple way to publish vacancies and communicate with applicants. WorkAlert brings job discovery, applications, employer job management, applicant review, and applicant–employer communication into one web application.

### 1.3 Project objectives
- Provide one account that can be used to seek work and publish job vacancies.
- Allow authenticated users to search and filter job listings.
- Allow applicants to submit applications and follow their status.
- Allow employers to manage vacancies and review applicants.
- Provide private messaging after an application is approved.
- Provide account profiles, notifications, support, and administrator tools.
- Support English, Korean, and Nepali interface resources.

### 1.4 Scope

**Included in the reviewed application scope**
- Email/password, email-code, and Google sign-in options where configured.
- User profile and resume management.
- Authenticated job listing, search, filters, and job details.
- Job posting, editing, closing, and reopening.
- Job applications and application status management.
- Approved-application conversations, realtime messages, and Jitsi call links.
- Notifications, reports, support tickets, and administrator functions.
- English, Korean, and Nepali language resources.
- KRW/USD pay display and exchange-rate conversion support.

**Outside the verified scope**
- A native voice/video calling service hosted by WorkAlert. Call links are provided through Jitsi.
- Guest access to the job feed. The reviewed app documentation and access rules state that logged-out visitors are limited to the login/sign-up entry point.
- A separately verified Express.js backend. The inspected package configuration identifies a Next.js application; a separate Express server was not established by the reviewed files.
- Claims that all production features, security policies, or performance targets have passed live acceptance testing.

### 1.5 Users and roles
- **Guest:** can reach the login and account creation entry points.
- **Authenticated user:** has one account and may use the seeker and employer capabilities according to their profile and actions.
- **Job seeker:** maintains a profile, searches vacancies, applies, and tracks applications.
- **Employer:** publishes and manages vacancies and reviews applications.
- **Administrator:** manages users, jobs, reports, support, announcements, and application settings.

The application describes a unified account model. “Job seeker” and “employer” describe activities and profile roles, not separate registration systems.

## 2. Overall system description

### 2.1 Product perspective
WorkAlert is a web application built with Next.js and React. Supabase provides authentication, PostgreSQL data storage, row-level security, realtime services, and file storage. The application is configured for deployment through Vercel. Jitsi Meet is used for external voice/video call links.

### 2.2 Technology baseline from repository inspection

| Layer | Technology identified in the repository |
|---|---|
| Web framework | Next.js 16 App Router |
| UI library | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| UI components | Base UI and project UI components |
| Authentication | Supabase Auth |
| Database | Supabase PostgreSQL |
| Data access protection | PostgreSQL Row-Level Security policies in SQL scripts |
| Realtime | Supabase Realtime |
| File storage | Supabase Storage |
| Hosting | Vercel |
| Voice/video link provider | Jitsi Meet |
| Currency display | External exchange-rate service with a cached/fallback rate described in the feature notes |

The inspected package scripts use `next dev`, `next build`, and `next start`. Node.js is the runtime environment for the Next.js application; the reviewed package does not establish a separate Express.js server.

### 2.3 Operating assumptions and constraints
- Users need an internet connection and a supported modern browser.
- Authentication and data access depend on valid Supabase project configuration.
- Google sign-in and email delivery depend on provider settings and credentials.
- Resume and profile image access depends on configured Supabase Storage buckets and policies.
- Jitsi calls depend on the external Jitsi service and user devices.
- Exchange-rate information depends on the external provider; the application feature notes describe a cached value and a fallback.
- The production environment and live database settings must be checked separately from source code.

## 3. Functional requirements

| ID | Requirement | Description / expected behaviour |
|---|---|---|
| FR-01 | Authentication and account management | Users can register and sign in using the methods enabled in the Supabase project: email/password, email code, and Google OAuth. Users can sign out and use the documented password-recovery flow. |
| FR-02 | Authenticated access | Logged-out visitors are directed to the login or registration entry point. Job listings and application functions require authentication. |
| FR-03 | Profile and resume management | Users can view and update profile details, skills, experience, education, location, profile image, and PDF resume, subject to the documented upload restrictions. |
| FR-04 | Job search and filtering | Authenticated users can search by job title, company, or location and filter by location, category, and job type. |
| FR-05 | Job details and pay display | Users can view vacancy information, requirements, location, and hourly pay. KRW/USD display uses exchange-rate support. |
| FR-06 | Job posting and management | An employer can create a vacancy and manage their own postings, including editing, closing, reopening, and deleting them. |
| FR-07 | Job applications | A user can apply to an open vacancy. The system prevents duplicate applications and applications to the user's own or closed vacancy. |
| FR-08 | Applicant review and status | An employer can review applications for their vacancy and update status to Under Review, Approved, or Rejected. |
| FR-09 | Private messaging and calls | Approval of an application creates or enables its conversation. Participants can exchange realtime messages. Voice/video actions share Jitsi links; they are not native WorkAlert calling infrastructure. |
| FR-10 | Notifications | The system provides in-app notifications for documented events such as new vacancies, applications, status changes, reports, and support replies. |
| FR-11 | Administration and moderation | Administrators can manage users, bans, jobs, reports, notifications/announcements, support tickets, and site settings. |
| FR-12 | Language support | The interface provides English, Korean, and Nepali language resources. |

## 4. Non-functional requirements

| ID | Requirement | Description | Verification needed |
|---|---|---|---|
| NFR-01 | Security and privacy | Authentication and database access must protect user, application, resume, and conversation data. SQL scripts define RLS policies and role checks. | Test the live policies with separate user, employer, and admin accounts. |
| NFR-02 | Realtime responsiveness | Job, application, message, and notification changes should appear without manual page refresh where realtime is implemented. | Measure delivery delay; no response-time result is claimed here. |
| NFR-03 | Usability and responsive layout | Main workflows should be usable on desktop and mobile layouts. | Test representative screen sizes and record screenshots. |
| NFR-04 | Input and abuse protection | Server-side validation, upload restrictions, and rate-limit logic should reject invalid or excessive requests. | Test boundary values, invalid files, and rate-limit behaviour. |
| NFR-05 | Currency clarity | Pay amounts should identify the currency and display the supported KRW/USD conversion clearly. | Test provider response, cache behaviour, fallback, and displayed values. |

## 5. Data and storage specification

### 5.1 Application-owned tables
The reviewed SQL setup and administration scripts define **nine application-owned tables** in the public schema:

1. `profiles`
2. `jobs`
3. `applications`
4. `conversations`
5. `messages`
6. `notifications`
7. `reports`
8. `support_tickets`
9. `app_settings`

Supabase also manages `auth.users` in its authentication schema. It is not counted as one of the nine application-owned public tables.

### 5.2 Main relationships
- A profile is associated with a Supabase authentication user.
- A job is associated with the employer account that created it.
- An application links a job and an applicant. The SQL defines a uniqueness rule for the job/applicant pair.
- A conversation is linked to an application and identifies the seeker and employer participants.
- Messages belong to a conversation.
- Notifications belong to a user.
- Reports identify the reporting user and the reported target.
- Support tickets belong to the user who submitted them.
- Application settings are stored as key/value records.

### 5.3 Data protection
The SQL scripts enable RLS and define policies for application-owned data. The scripts include controls for job ownership, application access, conversation participants, administrator privileges, and banned accounts. These are source-level controls; the live database policy state must be verified before being described as production-tested.

### 5.4 File storage
The setup guide describes Supabase Storage buckets for profile images and resumes. The resume bucket is intended to be private, with access restricted according to the documented user/employer relationship. Confirm the actual bucket and policy configuration in the live Supabase project.

## 6. System design diagrams

The diagrams below are source-controlled conceptual views. They describe the reviewed architecture and workflows; they do not replace live tests.

### Figure 1. System context diagram
The user interacts with the WorkAlert web application. The application communicates with Supabase for authentication, data, realtime updates, and files. External services support calls and currency conversion.

```mermaid
flowchart LR
  U[Guest / Authenticated User] --> WA[WorkAlert Web Application]
  A[Administrator] --> WA
  WA <--> SB[Supabase Auth, PostgreSQL, RLS, Realtime, Storage]
  WA <--> J[Jitsi Meet]
  WA <--> FX[Exchange-rate Service]
  V[Vercel Hosting] --> WA
```

### Figure 2. High-level application architecture
Next.js serves the web application and its application logic. Supabase provides the managed backend services.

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
  HOST --> N
```

### Figure 3. Application and approval sequence
The employer reviews an application. Approval creates the conversation associated with that application; the applicant can then open the chat.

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

### Figure 4. Messaging sequence
Only the two participants of an approved application should be able to use its conversation.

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

### Figure 5. Main data relationships
The following ER view shows the core relationships. The full table definitions remain in the application repository's SQL setup scripts.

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


### Figure 6. Use case diagram
The diagram summarises the main actions available to guests, authenticated users, employers, and administrators. A single authenticated account may perform both seeker and employer activities.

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

### Figure 7. Conceptual class diagram
This conceptual class view is based on the entities and relationships identified in the SQL setup scripts. It is a domain model, not a claim that the application uses object-oriented database classes.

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

### Figure 8. Job posting sequence
This sequence shows the expected employer workflow at a high level. The exact live result must be confirmed using an employer account.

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

## 7. Interface modules

The reviewed feature documentation identifies these main interface areas:
- Home and account access.
- Job listings, search, filters, and job details.
- Applications and application status.
- Employer job dashboard, job editor, and applicant review.
- Profile and settings, including resume and image upload.
- Messages and Jitsi call-link actions.
- Notifications.
- Help and support.
- Administrator overview, users, jobs, reports, notifications, support, and settings.

Screenshots of the actual running interface should be inserted in the final report with figure numbers, captions, and a short explanation. Do not use generated mockups as evidence of a working production screen.

## 8. Verification and acceptance approach

The following checks are required before the team marks the related requirement as verified:

| Test ID | Test focus | Expected result |
|---|---|---|
| TC-01 | Register and sign in using enabled methods | Valid account can sign in; invalid credentials are rejected. |
| TC-02 | Signed-out access | Guest cannot open protected job/application pages. |
| TC-03 | Search and filter jobs | Matching vacancies are shown for the selected criteria. |
| TC-04 | Profile and file upload | Valid profile data and permitted files are saved; invalid files are rejected. |
| TC-05 | Create and manage a job | Employer can manage their own vacancy; another user cannot edit it. |
| TC-06 | Submit an application | Open job accepts one application; duplicate, own-job, and closed-job applications are rejected. |
| TC-07 | Review an application | Employer can update status; applicant sees the updated status. |
| TC-08 | Approval and chat access | Approved application enables its participant conversation; unrelated users are denied. |
| TC-09 | Notifications | Relevant events create notifications for the intended recipients. |
| TC-10 | Admin access | Admin can use admin functions; non-admin account is denied. |
| TC-11 | Language and responsive layout | Language resources switch correctly and key pages remain usable on mobile. |
| TC-12 | Currency and realtime | Conversion fallback/cache and realtime updates behave as documented. |

**Current evidence status:** repository and SQL source inspection has been performed. The checks above are a verification plan, not recorded passing test results. Add dates, tester, environment, actual result, and screenshot/log reference to the RTM after running each test.

## 9. Risks and limitations
- Production configuration may differ from the repository setup instructions.
- OAuth and email-code flows depend on external provider configuration.
- Realtime and performance targets have not been measured in this document.
- Storage and RLS policies need live verification.
- Jitsi and exchange-rate services are external dependencies.
- Work allocation should be agreed by all six members; this document does not claim that a proposed allocation proves individual contribution.


## 10. Group B responsibility approach

All six members are part of the WorkAlert project team. The team has not confirmed individual ownership for every workstream, so this SRS records shared responsibility rather than presenting unconfirmed assignments as completed contributions.

| Workstream | Saujan | Samir | Sukhal | Sachin | Bunyod | Mahmud |
|---|---|---|---|---|---|---|
| Requirements and analysis | A/R | R | R | R | R | R |
| System design and diagrams | A/R | R | R | R | R | R |
| Interface and application development | A/R | R | R | R | R | R |
| Database and security review | A/R | R | R | R | R | R |
| Testing and evidence collection | A/R | R | R | R | R | R |
| Report preparation and presentation | A/R | R | R | R | R | R |

R = Responsible; A = Accountable. This is a proposed equal-participation RACI: all six members share responsibility for each workstream, while Saujan Neupane coordinates and is accountable for integration as team leader. The team should confirm this arrangement together. It is a planning matrix, not evidence that the listed work has already been completed.

## 11. References and project source

1. WorkAlert application source repository: https://github.com/gudusahani786/work-alert-app
2. WorkAlert documentation repository: https://github.com/Sauzan113/WorkAlert-Final
3. WorkAlert team-selected website: https://workalerts.vercel.app
4. Application feature notes: `FEATURES.md` in the application repository.
5. Supabase setup scripts: `supabase-setup.sql` and `supabase-admin-update.sql` in the application repository.
6. Package configuration: `package.json` in the application repository.

---

**Preparation note:** The team should complete the remaining student IDs, add actual screenshots and test evidence, and review the final document with the instructor before submission.
