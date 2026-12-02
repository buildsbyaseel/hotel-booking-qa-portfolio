# Smoke Test MD - Shady Meadows B&B

| Field | Value |
|---|---|
|**Application** | Shady Meadows B&B |            
|**URL** | |https://automationintesting.online/|
|**Build/Version** | |v2.2|
|**Test Date** | 11/30/2026|
|**Tester** | Aseel Ibrahim|
|**Environment** | Windows 11, Google Chrome Version 158.0.8127.89 (Official Build) (64-bit)|             
|**Test Type** | Manual smoke test (build verification) |              

## Purpose
Verify that the core guest and admin functions of Shady Meadows B&B (v2.2) work and that the build is stable enough for further testing. Since no requirements or documentation were provided, this smoke test also serves as an initial review of the application and will guide the test plan and test cases.


## Scope
**In scope:**
- **Guest:** home page loads, room availability check (check-in and check-out dates), room booking through the reservation page, booking confirmation, and contact form submission
- **Admin:** admin login, admin navigation pages load, and logout
- **Guest-to-admin flow:** a booking and a contact message submitted as a guest appear in the admin panel

**Out of scope:**
- Detailed validation and edge cases, such as invalid inputs and date boundaries (covered in manual test cases)
- UI and cosmetic issues (covered in exploratory testing)
- Other browsers and mobile devices (partly covered in UI automation across Chromium, Firefox and WebKit)
- Accessibility (basic checks covered in UI automation)
- The API directly (covered in API testing)
Non-critical pages: Cookie Policy and Privacy Policy (covered in exploratory testing)
Editing admin Branding settings; only the page loading is checked (covered in exploratory testing)- Performance and load testing (not covered in this project)
- Security testing (not covered in this project, apart from basic access checks in test cases)


## Smoke Test Checklist
The full checklist with results is in [smoke-test-checklist.csv](smoke-test-checklist.csv).

## Results Summary
| Total | Passed | Failed | Blocked | Time Taken |
|---|---|---|---|---|



**Failed/Blocked Checks**

## Decision
- [ ] ***PASS*** Build is stable. Proceed to detailed testing.
- [ ] ***FAIL*** Critical functions broken. Report blockers before further testing.

## Notes
- 