# WorkAlert Team Project Review & Correction Report

**Project team:** WorkAlert Project Team — Saujan Neupane, Sahani Sukhal, Sachin Thakur, Samir Dhakal, Mahmud and Bunyod  
**Instructor:** Ibrahim Musa  
**Official website selected by the team:** https://workalerts.vercel.app

**Repositories reviewed:**  
- Documentation: https://github.com/Sauzan113/WorkAlert-Final
- Application source: https://github.com/gudusahani786/work-alert-app

## 1. Purpose of this review
This review compares the existing SRS and RTM with the separate WorkAlert application source repository. The aim is to make the project documents describe the application more accurately and to separate implementation evidence from claims that require live testing.

## 2. Project overview
WorkAlert is a web-based job portal intended to connect job seekers and employers. The application source uses Next.js and React for the web interface, Supabase for authentication, PostgreSQL data, row-level security, realtime updates and storage, Vercel for hosting, Jitsi Meet for calls, and an exchange-rate service for KRW/USD display.

## 3. Main corrections made
- The team-selected official deployment address is https://workalerts.vercel.app.
- The reviewed jobs route and database access rules require authentication; the corrected SRS/RTM no longer describe guest job browsing.
- The reviewed SQL scripts define nine application-owned public tables. Supabase auth.users is a separate managed table.
- Reports and support_tickets are treated as separate entities.
- The RTM refers to the repository's forgot-password route.
- The previous unsupported 100% live completion status was replaced with “Implemented in repository; live verification evidence pending”.
- Named module assignments are presented as planning records, not proof of individual contribution.

## 4. Important verification boundary
This review inspected repository files and the supplied SRS/RTM. It did not log into the production site, query the live Supabase database, exercise every account role, or run a formal performance/security test suite. Production behavior and non-functional targets need dated test evidence.

## 5. Verification work still required
1. Test email/password, email-code and Google OAuth sign-in where configured.
2. Confirm signed-out users are redirected to login and signed-in users can search/filter jobs.
3. Test job creation, application submission and duplicate/self-application prevention.
4. Test application status transitions.
5. Verify approval unlocks chat and rejection applies the documented read-only behavior.
6. Test messages, notifications and Jitsi call links with two accounts.
7. Test admin and non-admin access, including denied access to protected data.
8. Verify live RLS and storage policies.
9. Test upload limits, invalid file types, realtime delivery and responsive layouts.
10. Capture dated screenshots or logs and link them from the RTM.

## 6. Project lifecycle presentation structure
- Planning: problem statement, target users, project scope, team plan, schedule and initial feasibility.
- Analysis: functional and non-functional requirements, user roles, use cases and constraints.
- Design: system context, architecture, ERD, class model, sequence diagrams and interface design.
- Implementation: Next.js/React application, Supabase schema and policies, authentication, job workflows, messaging, notifications and admin modules.
- Testing: role-based functional tests, security/RLS tests, upload validation, responsive checks and realtime measurements.
- Deployment: Vercel hosting and Supabase backend configuration.
- Maintenance: fix documentation mismatches, collect test evidence, monitor deployment and update requirements.

## 7. Files prepared
1. WorkAlert Team SRS Version 4.2.
2. WorkAlert Team RTM Version 4.2.
3. This project review report.

These files are a corrected documentation baseline. Before final submission, the team should add its actual screenshots, test records, meeting notes and contribution evidence.
