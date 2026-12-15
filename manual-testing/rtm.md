# Requirements Traceability Matrix – Shady Meadows B&B
 
This matrix links each expected behavior of Shady Meadows B&B (v2.2) to the [test cases](test-cases.csv) that check it, their results, and the [bugs](bug-reports.md) found.
 
No requirements documentation was provided for this application. The requirements below were derived from the [smoke test](smoke-test.md), the [exploratory sessions](exploratory-sessions.md) and the assumptions in the [test plan](test-plan.md).
 
---
 
## Coverage Summary
 
| Measure | Result |
|---|---|
| Requirements | 14 |
| Requirements covered by at least one test case | 14 (100%) |
| Requirements with all test cases passing | 6 |
| Requirements with at least one failing test case | 8 |
| Test cases executed | 33 of 33 |
| Test cases passed / failed | 20 / 13 |
| Bugs logged | 11 |
 
---
 
## Matrix
 
| Req ID | Requirement | Priority | Test cases | Result | Bugs |
|---|---|---|---|---|---|
| REQ-01 | Guests can search availability for a valid date range | P1 | TC-01 ✅, TC-05 ✅ | Pass | – |
| REQ-02 | Invalid date ranges are rejected (check-out before check-in, past dates, 0 nights) | P1 | TC-02 ❌, TC-04 ❌, TC-06 ❌, TC-07 ❌ | Fail | HBQ-1, HBQ-2, HBQ-3 |
| REQ-03 | Booking totals are calculated correctly and are never negative | P1 | TC-03 ❌, TC-08 ✅, TC-09 ✅ | Fail | HBQ-1 |
| REQ-04 | Guests can change dates on the reservation page | P3 | TC-10 ❌ | Fail | HBQ-4 |
| REQ-05 | Guests can complete a booking with valid details, including after correcting an error | P1 | TC-11 ✅, TC-21 ✅ | Pass | – |
| REQ-06 | Booking form name fields enforce length and allowed characters | P2 | TC-12 ✅, TC-13 ✅, TC-17 ✅, TC-18 ❌ | Fail | HBQ-7 |
| REQ-07 | Booking form phone field enforces length and digits only | P2 | TC-14 ✅, TC-15 ❌, TC-16 ✅ | Fail | HBQ-5 |
| REQ-08 | Booking form email field accepts valid and rejects invalid formats | P2 | TC-19 ✅, TC-20 ✅ | Pass | – |
| REQ-09 | Guests can send a message through the contact form | P2 | TC-22 ✅ | Pass | – |
| REQ-10 | Contact form fields enforce length and format rules | P2 | TC-23 ✅, TC-24 ✅, TC-25 ❌, TC-26 ❌ | Fail | HBQ-8, HBQ-6 |
| REQ-11 | Admins can create rooms only with valid, unique data and clear errors | P2 | TC-27 ❌, TC-28 ✅, TC-29 ✅, TC-30 ❌ | Fail | HBQ-9, HBQ-10 |
| REQ-12 | Rooms created in admin display correctly to guests | P2 | TC-31 ❌ | Fail | HBQ-11 |
| REQ-13 | Admin pages cannot be accessed without logging in | P2 | TC-32 ✅ | Pass | – |
| REQ-14 | Guest bookings appear in the admin report | P1 | TC-33 ✅ | Pass | – |
 
✅ = passed · ❌ = failed
 
---
 
## Bugs by Requirement
 
| Bug | Severity | Requirement | Test cases |
|---|---|---|---|
| HBQ-1 | Critical | REQ-02, REQ-03 | TC-02, TC-03 |
| HBQ-2 | High | REQ-02 | TC-04, TC-06 |
| HBQ-3 | Medium | REQ-02 | TC-07 |
| HBQ-4 | Medium | REQ-04 | TC-10 |
| HBQ-5 | Medium | REQ-07 | TC-15 |
| HBQ-6 | Medium | REQ-10 | TC-26 |
| HBQ-7 | Low | REQ-06 | TC-18 |
| HBQ-8 | Medium | REQ-10 | TC-25 |
| HBQ-9 | High | REQ-11 | TC-27 |
| HBQ-10 | Low | REQ-11 | TC-30 |
| HBQ-11 | Medium | REQ-12 | TC-31 |
 