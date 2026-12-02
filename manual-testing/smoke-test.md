# Smoke Test - Shady Meadows B&B

| Field | Value |
|---|---|
|**Application** | Shady Meadows B&B |            
|**URL** | https://automationintesting.online/|
|**Build/Version** | v2.2|
|**Test Date** | 12/01/2026 |
|**Tester** | Aseel Ibrahim |
|**Environment** | Windows 11, Google Chrome Version 158.0.8127.89 (Official Build) (64-bit) |
|**Test Type** | Manual smoke test (build verification) |          

## Purpose
Verify that the core guest and admin functions of Shady Meadows B&B (v2.2) work and that the build is stable enough for further testing. Since no requirements or documentation were provided, this smoke test also serves as an initial review of the application and will guide the test plan and test cases.


## Scope
**In scope:**
- **Guest:** home page loads, room availability check (check-in and check-out dates), room booking through the reservation page, booking confirmation, and contact form submission
- **Admin:** admin login, admin pages load (Rooms, Report, Branding, Messages), room creation, and logout
- **Guest-to-admin flow:** a booking and a contact message submitted as a guest appear in the admin panel

**Out of scope:**
- Detailed validation and edge cases, such as invalid inputs and date boundaries (covered in manual test cases)
- UI and cosmetic issues (covered in exploratory testing)
- Other browsers and mobile devices (partly covered in UI automation across Chromium, Firefox and WebKit)
- Accessibility (basic checks covered in UI automation)
- The API directly (covered in API testing)
- Non-critical pages: Cookie Policy and Privacy Policy (covered in exploratory testing)
Editing admin Branding settings; only the page loading is checked (covered in exploratory testing)
- Performance and load testing (not covered in this project)
- Security testing (not covered in this project, apart from basic access checks in test cases)


## Smoke Test Checklist
The full checklist with results is in [smoke-test-checklist.csv](smoke-test-checklist.csv).

## Results Summary
| Total | Passed | Failed | Blocked | Time Taken |
|---|---|---|---|---|
| 12 | 12 | 0 | 0 | 40 minutes |



**Failed/Blocked Checks:** None

## Decision
- [x] **PASS:** Build is stable. Proceed to detailed testing.
- [ ] **FAIL:** Critical functions broken. Report blockers before further testing.

## Notes
- The demo environment is shared with other testers and resets to default data roughly every 10 minutes. Other users' bookings and messages are visible in the admin panel.
- Unique test data (guest name "Milton Fang") was used so results could be found among other users' data. Guest-to-admin checks were run right after the guest actions to avoid false failures from a reset.
- Room 104 was created for SM-07 and deleted after the check.
- During the initial survey, existing rooms were accidentally deleted by the tester; they were restored by the environment reset before the smoke test was run.
- Chrome flagged the demo admin password as found in a data breach. This is expected for public demo credentials and is not an application defect.
- The site displays dates in DD/MM/YYYY format; the checklist includes the written-out date for clarity.