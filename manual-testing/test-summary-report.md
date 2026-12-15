# Test Summary Report – Shady Meadows B&B
 
| Field | Value |
|---|---|
| **Application** | Shady Meadows B&B (Restful Booker Platform) |
| **URL** | https://automationintesting.online/ |
| **Build/Version** | v2.2 |
| **Test period** | 12/01/2026 – 12/11/2026 |
| **Tester** | Aseel Ibrahim |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |
 
---
 
## Recommendation
 
**Not ready for release.** One Critical and two High defects affect the core booking flow and room data: reversed dates produce a negative booking total, past dates can be booked, and duplicate room numbers can be created. These three should be fixed and retested before release; the remaining Medium and Low defects can follow in a later release.
 
---
 
## Testing Performed
 
| Activity | Result | Details |
|---|---|---|
| Smoke test | 12 of 12 checks passed | [smoke-test.md](smoke-test.md) |
| Exploratory testing | 4 sessions, 26 findings | [exploratory-sessions.md](exploratory-sessions.md) |
| Test plan | Risk-based plan with 9 product risks | [test-plan.md](test-plan.md) |
| Test case execution | 33 of 33 executed: 20 passed, 13 failed | [test-cases.csv](test-cases.csv) |
| Defect reporting | 11 bugs logged in Jira | [bug-reports.md](bug-reports.md) |
| Traceability | 14 requirements, 100% covered | [rtm.md](rtm.md) |
 
---
 
## Test Case Results
 
**Pass rate: 61% (20 of 33).**
 
| Area | Test cases | Passed | Failed |
|---|---|---|---|
| Booking dates | TC-01 – TC-10 | 4 | 6 |
| Booking form | TC-11 – TC-21 | 9 | 2 |
| Contact form | TC-22 – TC-26 | 3 | 2 |
| Admin rooms | TC-27 – TC-31 | 2 | 3 |
| Admin access and guest → admin | TC-32 – TC-33 | 2 | 0 |
| **Total** | **33** | **20** | **13** |
 
Booking dates is the weakest area: 6 of its 10 test cases failed, all because invalid date ranges are not rejected.
 
---
 
## Defects
 
| Severity | Count | Bugs |
|---|---|---|
| Critical | 1 | HBQ-1 |
| High | 2 | HBQ-2, HBQ-9 |
| Medium | 6 | HBQ-3, HBQ-4, HBQ-5, HBQ-6, HBQ-8, HBQ-11 |
| Low | 2 | HBQ-7, HBQ-10 |
| **Total** | **11** | |
 
### Must fix before release
 
| Bug | Summary | Severity |
|---|---|---|
| HBQ-1 | [Booking] Check-out before check-in is accepted and produces a negative total (-£61,060) | Critical |
| HBQ-2 | [Booking] Past check-in dates are accepted and rooms can be booked | High |
| HBQ-9 | [Admin] Duplicate room numbers can be created | High |
 
Full details, steps to reproduce and screenshots: [bug-reports.md](bug-reports.md).
 
---
 
## Key Findings
 
- **Date validation is missing.** The site does not check that check-out is after check-in, that check-in is not in the past, or that a stay is at least 1 night (HBQ-1, HBQ-2, HBQ-3).
- **Input validation checks length, not content.** Phone fields accept letters and name fields accept numbers, as long as the length limit is met (HBQ-5, HBQ-6, HBQ-7).
- **The booking and contact forms follow different rules.** The contact form's name field has no length limit, while the booking form requires 3–18 characters (HBQ-8).
- **Admin room management lacks safeguards.** Duplicate room numbers are allowed, price errors give no reason, and new rooms can't be given an image or description (HBQ-9, HBQ-10, HBQ-11).
- **Working well:** availability search, booking with valid details, price calculation for valid stays, email validation, subject and message length limits, admin login protection, and guest bookings reaching the admin report.
 
---
 
## Exit Criteria
 
| Criterion (from the [test plan](test-plan.md)) | Status |
|---|---|
| 100% of planned test cases executed | ✅ Met (33 of 33) |
| All P1 test cases executed and results recorded | ✅ Met |
| Every failed test case has a bug report with steps and evidence | ✅ Met (13 failures → 11 bugs; 3 bug reports have no screenshot) |
| All Critical and High defects reported | ✅ Met |
| Test summary report completed | ✅ Met |
 
Testing is complete. The release decision depends on fixing the Critical and High defects, not on further testing.
 
---
 
## Notes and Limitations
 
- **No requirements were provided.** Expected behavior was based on observed behavior, common practice and the application's own error messages; uncertain items are listed as open questions in the [test plan](test-plan.md).
- **Shared demo environment.** Other testers' data was visible, and the environment resets to default data about every 10 minutes. Unique test data was used, and dependent checks were run right after the data they needed was created.
- **One exploratory finding was not confirmed.** Session 2 recorded 21-digit phone numbers as rejected on the booking form; test case TC-14 showed they are accepted, so it is not treated as a defect.
- **A crash seen during exploration was not reproduced.** The page failure after correcting a validation error (Session 2 F3) did not occur during test case TC-21.
- **Out of scope:** performance, load and security testing (see the [test plan](test-plan.md)).
 
---
 
## Next Steps
 
1. Fix and retest HBQ-1, HBQ-2 and HBQ-9.
2. Rerun the smoke test and the P1 test cases as regression after fixes.
3. Automate the smoke test and key P1 test cases with Playwright, running in GitHub Actions.
4. Add API tests for bookings, rooms and messages in Postman.
 