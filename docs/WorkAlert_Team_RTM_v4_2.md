# WorkAlert — Requirements Traceability Matrix (RTM)
## Version 4.3 — Group B

**Dongshin University** · **Software Engineering / Systems Analysis and Design**  
**Instructor:** Ibrahim Musa  
**Project:** WorkAlert: Local Job-Searching and Applicant–Employer Messaging Platform  
**Team:** Group B – WorkAlert Project Team  
**Website selected by the team:** https://workalerts.vercel.app  
**Revision:** December 2026

### Team register

| Team member | Student ID | Planned area of responsibility |
|---|---|---|
| Saujan Neupane | 2401418 | Project coordination, applications, applicant review, documentation |
| Samir Dhakal | To be completed | Authentication, unified accounts, database security |
| Sukhal Sahani | To be completed | Requirements, UX/UI, profile, localization |
| Sachin Thakur | To be completed | Job search, filtering, job posting, currency display |
| Bunyod | To be completed | Administration, moderation, support, SQL-related tasks |
| Mahmud | To be completed | Messaging, Jitsi links, notifications, QA support |

> The responsibility column is a planned task allocation. It must not be treated as proof of individual contribution or completed work without supporting records.

## 1. Status definitions

| Status | Meaning |
|---|---|
| Implemented in repository; live verification pending | Related implementation or configuration was identified during source inspection. Production acceptance evidence has not yet been attached. |
| Planned / not confirmed | Requirement or test is part of the project scope but has not been confirmed in the reviewed source. |
| Verified | Use only after a dated test record, screenshot, or reproducible result has been attached. |

At this revision, implementation-related rows remain **Implemented in repository; live verification pending**. No row is marked Verified solely because code or SQL exists.

## 2. Requirements traceability

| Requirement ID | Requirement | Design / data reference | Application area / source | Test case | Assigned member | Current status |
|---|---|---|---|---|---|---|
| FR-01 | Authentication and account management | Context diagram; profile/auth data | Supabase Auth; sign-up, login, password recovery | TC-01 | Samir Dhakal | Implemented in repository; live verification pending |
| FR-02 | Authenticated access | Context diagram; access-control rules | Protected routes and database access policies | TC-02 | Samir Dhakal | Implemented in repository; live verification pending |
| FR-03 | Profile and resume management | Data model: profiles and Storage | Profile, Settings, avatar and resume upload | TC-04 | Sukhal Sahani | Implemented in repository; live verification pending |
| FR-04 | Job search and filtering | Data model: jobs; search/filter UI | Jobs list and filters | TC-03 | Sachin Thakur | Implemented in repository; live verification pending |
| FR-05 | Job details and currency display | Data model: jobs; external exchange-rate service | Job details and KRW/USD pay display | TC-12 | Sachin Thakur | Implemented in repository; live verification pending |
| FR-06 | Job posting and management | Data model: jobs; employer workflow | Employer dashboard and job editor | TC-05 | Sachin Thakur | Implemented in repository; live verification pending |
| FR-07 | Job applications | Data model: applications; application sequence | Apply action and Applications page | TC-06 | Saujan Neupane | Implemented in repository; live verification pending |
| FR-08 | Applicant review and status | Data model: applications; approval sequence | Employer applicant review | TC-07 | Saujan Neupane | Implemented in repository; live verification pending |
| FR-09 | Private messaging and calls | Data model: conversations/messages; messaging sequence | Chat and Jitsi call links | TC-08 | Mahmud | Implemented in repository; live verification pending |
| FR-10 | Notifications | Data model: notifications | Notification bell and notification page | TC-09 | Mahmud | Implemented in repository; live verification pending |
| FR-11 | Administration and moderation | Data model: reports, support_tickets, app_settings | Admin overview, users, jobs, reports, support, settings | TC-10 | Bunyod | Implemented in repository; live verification pending |
| FR-12 | Language support | UI language resources | English, Korean, Nepali | TC-11 | Sukhal Sahani | Implemented in repository; live verification pending |
| NFR-01 | Security and privacy | RLS policies; auth and role checks | Supabase policies and server-side checks | TC-02, TC-05, TC-08, TC-10 | Samir Dhakal | Implemented in repository; live verification pending |
| NFR-02 | Realtime responsiveness | Realtime architecture and message sequence | Supabase Realtime subscriptions | TC-09, TC-12 | Mahmud | Implemented in repository; live verification pending |
| NFR-03 | Usability and responsive layout | UI module design | Responsive Next.js interface | TC-11 | Sukhal Sahani | Implemented in repository; live verification pending |
| NFR-04 | Validation and abuse protection | Validation and rate-limit logic | Application actions and SQL triggers/policies | TC-04, TC-06 | Bunyod | Implemented in repository; live verification pending |
| NFR-05 | Currency clarity | Job/pay data and exchange-rate support | KRW/USD pay display | TC-12 | Sachin Thakur | Implemented in repository; live verification pending |

## 3. Test case register

| Test ID | Test name | Main steps | Expected result | Evidence to attach | Result |
|---|---|---|---|---|---|
| TC-01 | Authentication | Register, sign in, sign out, and test password recovery using enabled methods. | Valid users can access their account; invalid attempts are rejected. | Dated screenshots or test log | Not yet recorded |
| TC-02 | Guest and protected access | Open job and application routes while signed out, then sign in and retry. | Guest access is restricted; authenticated access follows role and policy rules. | Screenshots and route/policy result | Not yet recorded |
| TC-03 | Job search and filters | Search by title/company/location and apply location/category/type filters. | Results match the selected search and filters. | Search/filter screenshots | Not yet recorded |
| TC-04 | Profile and uploads | Update profile; upload allowed and disallowed image/PDF files. | Valid data/files are saved; invalid type/size is rejected. | Profile screenshot and upload results | Not yet recorded |
| TC-05 | Job management | Create, edit, close, and reopen a vacancy; attempt access from another account. | Owner can manage their vacancy; unauthorised changes are denied. | Two-account test record | Not yet recorded |
| TC-06 | Application submission | Apply to an open job; retry duplicate, own-job, and closed-job cases. | Only a valid first application is accepted. | Application results | Not yet recorded |
| TC-07 | Applicant review | Employer moves an application through review and decision statuses. | Applicant sees the updated status. | Employer and applicant screenshots | Not yet recorded |
| TC-08 | Approval and messaging | Approve an application; open chat as both participants; retry as an unrelated user. | Participants can chat after approval; unrelated users are denied. | Two-account screenshots/log | Not yet recorded |
| TC-09 | Notifications | Trigger new job, application, status, report, and support events. | Intended recipients receive the relevant in-app notification. | Notification screenshots | Not yet recorded |
| TC-10 | Administrator permissions | Test admin tools with admin and non-admin accounts. | Admin actions work only for authorised administrators. | Role-based test record | Not yet recorded |
| TC-11 | Language and responsive UI | Switch languages and inspect key pages at desktop/mobile widths. | Text changes to selected language and layout remains usable. | Screenshots for each viewport | Not yet recorded |
| TC-12 | Currency and realtime | Check KRW/USD display, fallback/cache behaviour, and live updates. | Currency labels/values are clear and realtime changes appear as documented. | Timestamped values and screenshots | Not yet recorded |

## 4. Team RACI — planned work allocation

R = Responsible for carrying out the work; A = Accountable for the workstream; C = Consulted; I = Informed.

| Workstream | Saujan | Samir | Sukhal | Sachin | Bunyod | Mahmud |
|---|---|---|---|---|---|---|
| Project coordination and report integration | A/R | I | C | C | C | C |
| Requirements and interface planning | A | C | R | C | I | I |
| Authentication and account security | I | A/R | C | I | C | I |
| Job search, job details and posting | C | I | C | A/R | I | I |
| Profile and language resources | C | I | A/R | I | I | C |
| Applications and applicant review | A/R | C | I | C | I | I |
| Messaging, calls and notifications | C | C | I | I | I | A/R |
| Administration, reports and support | I | C | I | I | A/R | C |
| Test coordination and evidence collection | A | C | C | C | R | R |

This matrix is a planning proposal for Group B. Update it if the team agrees on different responsibilities. Do not use it as a contribution statement without meeting notes, commits, or other evidence.

## 5. Source review notes
- The reviewed application package identifies Next.js, React, and TypeScript. A separate Express.js backend was not confirmed by the inspected package configuration.
- The reviewed SQL scripts define nine application-owned public tables: profiles, jobs, applications, conversations, messages, notifications, reports, support_tickets, and app_settings.
- Supabase-managed auth.users is separate from those nine public tables.
- The reviewed feature notes state that logged-out visitors cannot browse the job feed.
- Jitsi provides external call links; WorkAlert does not claim to host its own calling infrastructure.
- Source inspection does not prove production configuration or passing acceptance tests.

## 6. Evidence completion checklist
- [ ] Add screenshots for the actual running application.
- [ ] Record the test date, tester, account role, environment, expected result, and actual result.
- [ ] Attach evidence for RLS and administrator access checks.
- [ ] Measure realtime delay before claiming a performance target.
- [ ] Confirm live Supabase Storage buckets and policies.
- [ ] Complete the five remaining student ID fields.
- [ ] Review the final RTM with all six team members and the instructor.
