# Test Plan – Shady Meadows B&B
 
| Field | Value |
|---|---|
| **Application** | Shady Meadows B&B (Restful Booker Platform) |
| **URL** | https://automationintesting.online/ |
| **Build/Version** | v2.2 |
| **Author** | Aseel Ibrahim |
| **Date** | 12/08/2026 |
| **Status** | Final |
 
---
 
## 1. Purpose
 
This plan defines how Shady Meadows B&B (v2.2) will be tested: what is in scope, the approach and techniques, the environment and data, the risks, and the criteria for starting and finishing testing.
 
No requirements or documentation were provided for this application. The plan is based on the [smoke test](smoke-test.md) and four [exploratory testing sessions](exploratory-sessions.md), which were used to learn the application's behavior and identify its highest-risk areas.
 
---
 
## 2. Scope
 
### In scope
 
| Area | Features |
|---|---|
| **Guest: booking** | Homepage, availability search (check-in and check-out dates), reservation page, booking form, booking confirmation, price calculation |
| **Guest: contact** | Contact form submission and confirmation |
| **Admin** | Login and logout, room management (create, delete), Report calendar, Messages, access control on admin pages |
| **Guest → Admin flow** | Bookings and contact messages submitted by guests appear in the admin panel |
| **Input validation** | Field rules and error messages on the booking form, contact form and room creation form |
| **API** | Booking, room, message and authentication endpoints (see section 4) |
 
### Out of scope
 
| Area | Reason |
|---|---|
| Performance and load testing | Shared public demo environment; load testing could affect other users |
| Security and penetration testing | Not authorized on a shared public site; only basic access control is checked |
| Editing admin Branding settings | Changes affect the shared site for all users; only page loading is checked |
| Cookie Policy and Privacy Policy content | Static, non-critical pages |
| Email delivery | No access to email sent by the system |
| Mobile apps | The application is web-only; mobile browser layout is checked only where noted |
 
---
 
## 3. Test Approach
 
### Test levels
 
| Level | Covered by |
|---|---|
| System testing | Manual test cases against the full application |
| Integration testing | API tests (frontend ↔ backend) and guest → admin checks |
| End-to-end testing | Automated UI tests of complete guest and admin flows |
| Smoke testing | Manual smoke test (complete); automated smoke suite in CI |
 
### Test types
 
| Type | Approach |
|---|---|
| **Functional** | Verify booking, contact, admin and guest → admin flows work as observed in the smoke test |
| **Input validation** | Test field rules and error messages on all forms |
| **Negative** | Invalid dates, invalid input, unauthorized access |
| **Regression** | Rerun the smoke suite and P1 test cases after any change, using automation |
| **Usability** | Check that error messages are clear and flows don't trap the user |
| **Accessibility** | Basic automated checks with axe in the UI automation layer |
| **Compatibility** | Primary testing in Chrome; automated UI tests also run in Firefox and WebKit |
 
### Test design techniques
 
| Technique | Applied to |
|---|---|
| **Boundary value analysis** | Field length limits (names, phone, subject, message), room price, stay length, date ranges |
| **Equivalence partitioning** | Valid and invalid email formats, phone formats, date categories (past, today, future) |
| **Error guessing** | Reversed dates, duplicate rooms, correcting a field after an error |
| **Exploratory testing** | Session-based, time-boxed sessions with charters (4 sessions complete) |
 
### Testing layers
 
| Layer | Tools | Output |
|---|---|---|
| **Manual** | Chrome, DevTools, Google Sheets, Jira | Test cases, bug reports, RTM, summary report |
| **API** | Postman, Playwright (API testing) | Postman collection and coded API tests |
| **UI automation** | Playwright (JavaScript/TypeScript), axe | Automated smoke and regression suite |
| **CI** | GitHub Actions | Tests run automatically on every push |
 
---
 
## 4. Risk Assessment
 
Risks are ranked by how likely a defect is and how much damage it would cause. Exploratory testing has already confirmed defects in several of these areas.
 
### Product risks
 
| # | Risk | Likelihood | Impact | Priority | Evidence so far |
|---|---|---|---|---|---|
| R1 | Invalid date ranges accepted (past dates, reversed dates, 0-night stays) | High | High | **P1** | Session 1 F1–F4 |
| R2 | Incorrect or negative booking totals | High | High | **P1** | Session 1 F1 (-£61,060) |
| R3 | Booking cannot be completed after a validation error | Medium | High | **P1** | Session 2 F3 |
| R4 | Duplicate or invalid room data in admin | High | Medium | **P2** | Session 3 F1 |
| R5 | Weak input validation (letters in phone, no name limits) | High | Medium | **P2** | Session 2 F5, Session 4 F1–F2 |
| R6 | Inconsistent rules between the booking and contact forms | High | Low | **P3** | Session 4 F3 |
| R7 | Unclear error messages block or confuse guests | High | Medium | **P2** | Session 2 F1–F2, Session 3 F2, F4 |
| R8 | Admin pages reachable without logging in | Low | High | **P2** | Checked in Session 3; no defect found |
| R9 | Guest bookings or messages not reaching the admin | Low | High | **P1** | Smoke test SM-08 to SM-10 passed |
 
### Project risks
 
| Risk | Mitigation |
|---|---|
| No requirements or documentation | Expected behavior is based on observed behavior, common practice and the application's own error messages; uncertain items are logged as Questions |
| Shared environment used by other testers | Unique test data (e.g. guest name "Milton Fang"); only data created by this tester is modified or deleted |
| Environment resets to default data about every 10 minutes | Dependent checks (e.g. guest → admin) are run immediately after creating data; automated tests create their own data |
| Admin actions affect all users | Branding is not edited; created rooms are deleted after use |
 
---
 
## 5. Test Environment
 
| Item | Details |
|---|---|
| **Application** | https://automationintesting.online/ (public demo, v2.2) |
| **OS** | Windows 11 |
| **Primary browser** | Google Chrome 158.0.8127.89 (64-bit) |
| **Automation browsers** | Chromium, Firefox, WebKit (via Playwright) |
| **Admin account** | Public demo credentials (admin / password) |
 
---
 
## 6. Test Data
 
| Data | Approach |
|---|---|
| Guest details | Unique, realistic data (e.g. Milton Fang); emails use the reserved example.com domain |
| Dates | Future dates for valid cases; past, same-day and reversed dates for negative cases |
| Boundary values | Exact-length strings for field limits (e.g. 2/3 and 18/19 characters for first name) |
| Rooms | Unique room numbers for created rooms, deleted after testing |
| Automated tests | Dates calculated relative to today and unique names generated per run, so tests don't conflict with other users' data |
 
---
 
## 7. Entry and Exit Criteria
 
### Entry criteria
- Smoke test passed (complete: 12/12 checks passed)
- Test environment is reachable and admin login works
- Test cases are written and reviewed
 
### Exit criteria
- 100% of planned test cases executed
- All P1 test cases executed and their results recorded
- Every failed test case has a bug report in Jira with steps to reproduce and evidence
- All Critical and High defects reported
- Test summary report completed
 
### Suspension criteria
- Testing is paused if the environment is unavailable or admin login fails, since most admin and guest → admin checks depend on it
 
---
 
## 8. Defect Management
 
Defects are logged in **Jira** and summarized in [bug-reports.md](bug-reports.md). Each report includes: summary, steps to reproduce, expected and actual result, severity, priority, environment and evidence (screenshot).
 
### Severity definitions
 
| Severity | Definition | Example |
|---|---|---|
| **Critical** | Data corruption, financial loss or a core flow is unusable | Negative booking total |
| **High** | A major feature works incorrectly, with no reasonable workaround | Past dates bookable; duplicate rooms allowed |
| **Medium** | A feature works incorrectly, but a workaround exists | Letters accepted in phone number |
| **Low** | Minor issue, cosmetic, or unclear whether intended | Two error messages for one empty field |
 
---
 
## 9. Schedule
 
| Activity | Dates | Status |
|---|---|---|
| Smoke test | 12/01/2026 | ✅ Complete |
| Exploratory testing (4 sessions) | 12/04/2026 – 12/08/2026 | ✅ Complete |
| Test plan | 12/08/2026 | ✅ Complete |
| Test case design | 12/09/2026 | Planned |
| Test execution and bug reporting | 12/09/2026 – 12/10/2026 | Planned |
| RTM and test summary report | 12/10/2026 | Planned |
| API testing | 12/11/2026 – 12/12/2026 | Planned |
| UI automation and CI | 12/13/2026 – 12/18/2026 | Planned |
 
---
 
## 10. Deliverables
 
| Deliverable | File |
|---|---|
| Smoke test | [smoke-test.md](smoke-test.md), [smoke-test-checklist.csv](smoke-test-checklist.csv) |
| Exploratory sessions | [exploratory-sessions.md](exploratory-sessions.md) |
| Test plan | test-plan.md (this document) |
| Test cases | [test-cases.csv](test-cases.csv) |
| Bug reports | [bug-reports.md](bug-reports.md) and Jira |
| Requirements traceability matrix | [rtm.md](rtm.md) |
| Test summary report | [test-summary-report.md](test-summary-report.md) |
 
---
 
## 11. Assumptions and Open Questions
 
### Assumptions
- Past check-in dates, reversed date ranges and 0-night stays should be rejected
- Booking totals should never be negative
- Room numbers should be unique
- Phone numbers should contain digits (and common symbols like +, spaces and dashes), not letters
- Error messages should name the field and explain the rule
 
### Open questions
These would be confirmed with the product owner in a real project. They are tracked in the exploratory sessions.
- Are same-day (0-night) bookings intended?
- Is there a maximum stay length?
- Should room prices allow decimals?
- Should the booking and contact forms use the same validation rules?
- What is the correct phone length limit: 11–20 or 11–21?
 