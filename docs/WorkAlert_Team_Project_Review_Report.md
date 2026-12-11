# WorkAlert Group B — Project Review and Documentation Audit

**University:** Dongshin University  
**Course:** Software Engineering / Systems Analysis and Design  
**Instructor:** Ibrahim Musa  
**Group:** B — WorkAlert Project Team  
**Project:** WorkAlert: Local Job-Searching and Applicant–Employer Messaging Platform  
**Review revision:** December 2026

## 1. Purpose
This report records the review of the WorkAlert documentation against the separate application source repository. The aim is to make the project documents consistent with the code and SQL files, identify statements that need correction, and distinguish source-level implementation from live testing evidence.

## 2. Repositories and project links
- Main documentation repository: https://github.com/Sauzan113/WorkAlert-Final
- Application source repository: https://github.com/gudusahani786/work-alert-app
- Website selected by the team: https://workalerts.vercel.app

The documentation repository and application repository are separate. The first contains the team's project documents and diagrams; the second contains the application source and database setup scripts.

## 3. Project summary
WorkAlert is a web-based job platform for job seekers and employers. Its documented workflows include account access, job search and filtering, profile management, job posting, applications, applicant review, approved-application messaging, notifications, and administrator tools.

The reviewed source identifies Next.js, React, TypeScript, Tailwind CSS, Supabase services, and Vercel. Jitsi is used to provide external call links. Currency display uses an external exchange-rate service.

## 4. Findings and corrections required

| Area reviewed | Finding | Documentation treatment |
|---|---|---|
| Team identity | The project is a six-member university group project. | Use “Group B – WorkAlert Project Team” consistently. |
| Team member spelling | The confirmed spelling is Sukhal Sahani. | Use the same spelling in all team lists and matrices. |
| Student IDs | Only Saujan Neupane's ID is confirmed in the current project details. | Keep the other five ID fields blank for the team to complete. |
| Guest access | The reviewed feature notes and route/access information restrict job browsing for logged-out visitors. | Do not claim that guests can browse the job feed. |
| Technology stack | The inspected package identifies Next.js, React, and TypeScript. | Do not describe a separate Express.js server unless the team provides source evidence for one. |
| Database count | The reviewed SQL scripts define nine application-owned public tables. | List all nine; identify Supabase auth.users separately. Do not describe the system as having eleven application tables. |
| Database relationships | Applications connect jobs and applicants; conversations connect to approved applications; messages belong to conversations. | Keep the data model aligned with the SQL relationships. |
| Calls | The feature notes describe Jitsi links in chat. | Describe this as external call integration, not native WorkAlert calling infrastructure. |
| Verification | Source files and SQL scripts can be inspected, but production workflows and performance have not been independently tested in this review. | Use “Source evidence identified; live verification pending” until evidence is attached. |
| Team responsibilities | The team has requested equal participation and has not confirmed separate module owners. | Use a shared-responsibility RACI as a proposal; do not treat it as proof of individual contribution. |

## 5. Technology and data baseline

### 5.1 Technology identified
- Next.js 16 App Router
- React 19
- TypeScript
- Tailwind CSS 4
- Supabase Auth
- Supabase PostgreSQL
- Supabase Row-Level Security
- Supabase Realtime
- Supabase Storage
- Vercel
- Jitsi Meet links
- External exchange-rate service for KRW/USD display

The inspected package scripts use Next.js commands. Node.js is the runtime for the Next.js application. The reviewed package does not confirm a separately maintained Express.js backend.

### 5.2 Application-owned database tables
The SQL scripts define these nine public tables:
1. profiles
2. jobs
3. applications
4. conversations
5. messages
6. notifications
7. reports
8. support_tickets
9. app_settings

Supabase's auth.users is managed separately in the authentication schema.

## 6. Verification boundary
This source review does not:
- Sign in to the live application using test accounts.
- Query the live Supabase database or inspect its current RLS/storage configuration.
- Exercise every workflow using separate seeker, employer, and administrator accounts.
- Measure realtime latency, load, or security performance.
- Confirm that every third-party provider credential is configured in production.

Therefore, repository inspection must not be reported as proof that the live system passed all tests.

## 7. Recommended verification sequence
1. Test email/password, email-code, and Google sign-in where enabled.
2. Confirm guest restrictions and authenticated access.
3. Test job search, filtering, and job details.
4. Test profile editing, resume uploads, and file restrictions.
5. Test job creation, editing, closing, and reopening using separate accounts.
6. Test valid, duplicate, own-job, and closed-job application cases.
7. Test application status updates.
8. Approve an application and confirm the two participants can message.
9. Confirm unrelated accounts cannot access the conversation or resume.
10. Test notifications, support tickets, reports, and administrator restrictions.
11. Test language switching and responsive layouts.
12. Record currency conversion, fallback behaviour, and realtime delay.

For each test, record the date, tester, environment, account role, expected result, actual result, and screenshot or log filename. Update the RTM status only after the evidence is available.

## 8. Current documentation baseline
The following Markdown documents are maintained in the documentation repository:
- `docs/WorkAlert_Team_SRS_v4_2.md` — revised requirements specification with eight source-controlled diagrams, including a use case, conceptual class model, and three sequence diagrams.
- `docs/WorkAlert_Team_RTM_v4_2.md` — revised requirements traceability matrix, test register, and proposed equal-participation RACI.
- `docs/WorkAlert_Team_Project_Review_Report.md` — this review report.

The version number in the filenames is retained to avoid breaking existing links. The document headings identify the updated audit revision (Version 4.3). The Markdown diagrams are editable source; a separate Word export is not yet included in this repository.

## 9. Items the team must still provide
- Actual screenshots of the running application.
- Test results from real seeker, employer, and administrator accounts.
- Live database and storage-policy verification.
- Any missing student IDs.
- Meeting notes or contribution evidence if the report needs to describe individual work completed.
- Instructor feedback and any final changes requested.
- Team confirmation of the proposed equal-participation RACI.
- Application-repository branding cleanup: the user-owned fork now has a separate cleanup branch and open pull request: https://github.com/Sauzan113/work-alert-app/pull/1. The fork changes remove the old developer label from the feature notes, replace the default site display name with “WorkAlert Team”, and update the SQL script to replace the old default value when rerun. This pull request is not merged, the original team repository remains unchanged, and the SQL update has not been run against the live Supabase project.

## 10. Conclusion
The reviewed repositories provide a clear basis for describing WorkAlert's main application structure and intended workflows. The documentation must remain honest about what was confirmed from source and what still needs live testing. The SRS and RTM should be treated as a corrected project baseline, not as evidence that every production requirement has already passed acceptance testing.
