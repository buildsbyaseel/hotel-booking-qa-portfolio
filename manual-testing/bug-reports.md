# Bug Reports – Shady Meadows B&B
 
Defects found while running the [test cases](test-cases.csv) for Shady Meadows B&B (Restful Booker Platform v2.2). Each bug is logged in Jira (project key **HBQ**) with steps to reproduce, expected and actual results, severity, priority and screenshots.
 
| Field | Value |
|---|---|
| **Application** | Shady Meadows B&B (Restful Booker Platform v2.2) |
| **URL** | https://automationintesting.online/ |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |
| **Tester** | Aseel Ibrahim |
| **Bug tracker** | Jira (project HBQ) |
 
---
 
## Summary
 
**11 bugs** from 13 failed test cases (some failures share one root cause).
 
| Severity | Count |
|---|---|
| Critical | 1 |
| High | 2 |
| Medium | 6 |
| Low | 2 |
 
| ID | Summary | Severity | Priority | Test cases |
|---|---|---|---|---|
| [HBQ-1](#hbq-1) | [Booking] Check-out before check-in is accepted and produces a negative total (-£61,060) | Critical | Highest | TC-02, TC-03 |
| [HBQ-2](#hbq-2) | [Booking] Past check-in dates are accepted and rooms can be booked | High | High | TC-04, TC-06 |
| [HBQ-9](#hbq-9) | [Admin] Duplicate room numbers can be created | High | High | TC-27 |
| [HBQ-3](#hbq-3) | [Booking] 0-night stay is accepted and charged £40 in fees | Medium | Medium | TC-07 |
| [HBQ-4](#hbq-4) | [Reservation] Dates cannot be changed on the reservation page calendar | Medium | Medium | TC-10 |
| [HBQ-5](#hbq-5) | [Booking form] Phone field accepts letters | Medium | Medium | TC-15 |
| [HBQ-6](#hbq-6) | [Contact form] Phone field accepts letters | Medium | Medium | TC-26 |
| [HBQ-8](#hbq-8) | [Contact form] Name field has no minimum or maximum length | Medium | Medium | TC-25 |
| [HBQ-11](#hbq-11) | [Admin] New rooms show a broken image and placeholder description on the guest site | Medium | Medium | TC-31 |
| [HBQ-7](#hbq-7) | [Booking form] Name fields accept numbers | Low | Low | TC-18 |
| [HBQ-10](#hbq-10) | [Admin] Room price error "Failed to create room" gives no reason | Low | Low | TC-30 |
 
### Severity definitions
 
| Severity | Meaning |
|---|---|
| **Critical** | Data corruption, financial loss, or a core flow is unusable |
| **High** | A major feature works incorrectly, with no reasonable workaround |
| **Medium** | A feature works incorrectly, but a workaround exists |
| **Low** | Minor issue or unclear error message |
 
---
 
## Bug Details
 
### HBQ-1
**[Booking] Check-out before check-in is accepted and produces a negative total (-£61,060)**
 
| Severity | Priority | Test cases |
|---|---|---|
| Critical | Highest | TC-02, TC-03 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/
2. Select check-in 08/17/2028
3. Select check-out 12/15/2026 (before check-in)
4. Click Check Availability
5. Click Book Now on the Single room
 
**Expected result:** An error says check-out must be after check-in. No rooms or prices are shown, and no booking is possible.
 
**Actual result:** No error. All rooms show as available. The price summary shows £100 × -611 nights + £25 cleaning fee + £15 service fee = -£61,060, and Reserve Now is still available.
 
**Evidence:** [reversed dates accepted](screenshots/tc-02-reversed-dates.png) · [negative total](screenshots/tc-03-negative-total.png)
 
---
 
### HBQ-2
**[Booking] Past check-in dates are accepted and rooms can be booked**
 
| Severity | Priority | Test cases |
|---|---|---|
| High | High | TC-04, TC-06 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/
2. Select check-in 12/10/2026 (yesterday) and check-out 12/13/2026
3. Click Check Availability
4. Repeat with check-in 11/30/2026 and check-out 12/03/2026 (both in the past)
 
**Expected result:** An error says check-in can't be in the past. No rooms are shown.
 
**Actual result:** No error in either case. With check-in yesterday, 2 rooms show as available and Book Now leads to the reservation page with Reserve Now available. With both dates in the past, rooms show as available and the Single room total is £340 (£100 × 3 nights + £40 fees).
 
**Evidence:** [past check-in](screenshots/tc-04-past-checkin.png) · [past date range](screenshots/tc-06-past-range.png)
 
---
 
### HBQ-3
**[Booking] 0-night stay is accepted and charged £40 in fees**
 
| Severity | Priority | Test cases |
|---|---|---|
| Medium | Medium | TC-07 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/
2. Select check-in 12/11/2026 and check-out 12/11/2026 (same day)
3. Click Check Availability
4. Click Book Now on any room and check the price summary
 
**Expected result:** An error says the stay must be at least 1 night. No fees are charged.
 
**Actual result:** No error. Rooms show as available, and the price summary shows £0 for 0 nights plus £25 cleaning fee and £15 service fee, a total of £40.
 
**Evidence:** [same-day fees](screenshots/tc-07-same-day-fees.png)
 
---
 
### HBQ-4
**[Reservation] Dates cannot be changed on the reservation page calendar**
 
| Severity | Priority | Test cases |
|---|---|---|
| Medium | Medium | TC-10 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/
2. Search any valid date range and click Book Now on a room
3. On the reservation page, click different dates on the calendar (e.g. 12/24/2026–12/26/2026)
 
**Expected result:** The selected dates update and the price summary recalculates.
 
**Actual result:** Clicking other dates has no effect. The calendar only shows the preselected dates and dates marked Unavailable, and the price summary does not change. The guest must go back to the homepage to change dates.
 
**Evidence:** [locked calendar](screenshots/tc-10-calendar-locked.png)
 
---
 
### HBQ-5
**[Booking form] Phone field accepts letters**
 
| Severity | Priority | Test cases |
|---|---|---|
| Medium | Medium | TC-15 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/ and open the reservation page for any room with valid future dates
2. Enter valid first name, last name and email
3. Enter phone: abcdefghijk
4. Click Reserve Now
 
**Expected result:** An error says the phone number can only contain digits. The booking is not made.
 
**Actual result:** No error. The booking is confirmed. The phone field appears to check only the length (11–21 characters), not the content: letters, symbols and spaces are all accepted.
 
**Evidence:** [phone with letters accepted](screenshots/tc-15-phone-accepts-letters.png)
 
---
 
### HBQ-6
**[Contact form] Phone field accepts letters**
 
| Severity | Priority | Test cases |
|---|---|---|
| Medium | Medium | TC-26 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/ and open the contact form
2. Enter valid name, email, subject and message
3. Enter phone: abcdefghijk
4. Click Submit
 
**Expected result:** An error says the phone number can only contain digits. The message is not sent.
 
**Actual result:** No error. The message is sent and a confirmation message is shown. Same issue as HBQ-5 on the booking form.
 
---
 
### HBQ-7
**[Booking form] Name fields accept numbers**
 
| Severity | Priority | Test cases |
|---|---|---|
| Low | Low | TC-18 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/ and open the reservation page for any room with valid future dates
2. Enter first name: Milton2
3. Enter valid last name, email and phone
4. Click Reserve Now
 
**Expected result:** An error says the name can only contain letters. The booking is not made.
 
**Actual result:** No error. The booking is confirmed with the name "Milton2".
 
---
 
### HBQ-8
**[Contact form] Name field has no minimum or maximum length**
 
| Severity | Priority | Test cases |
|---|---|---|
| Medium | Medium | TC-25 |
 
**Steps to reproduce**
1. Go to https://automationintesting.online/ and open the contact form
2. Enter name: a (1 character), with all other fields valid
3. Click Submit
4. Reload and repeat with a 200-character name
 
**Expected result:** Both values are rejected with an error stating the allowed length.
 
**Actual result:** No error for either value. Both messages are sent and confirmed. The booking form enforces 3–18 characters for a first name, so the two forms are inconsistent.
 
**Evidence:** [1-character name accepted](screenshots/tc-25-contact-name-character-limits.png) · [200-character name accepted](screenshots/tc-25-contact-name-200char-limit.png)
 
---
 
### HBQ-9
**[Admin] Duplicate room numbers can be created**
 
| Severity | Priority | Test cases |
|---|---|---|
| High | High | TC-27 |
 
**Steps to reproduce**
1. Log in to https://automationintesting.online/admin
2. On the Rooms page, create room 901 (Single, Accessible false, Price 100)
3. Create room 901 again with the same details
 
**Expected result:** The second room is rejected with an error saying the room number already exists.
 
**Actual result:** No error. Both rooms named 901 appear in the room list. Admins and guests can't tell them apart, and bookings could go to the wrong room.
 
**Evidence:** [duplicate rooms](screenshots/tc-27-duplicate-room-number.png)
 
---
 
### HBQ-10
**[Admin] Room price error "Failed to create room" gives no reason**
 
| Severity | Priority | Test cases |
|---|---|---|
| Low | Low | TC-30 |
 
**Steps to reproduce**
1. Log in to https://automationintesting.online/admin
2. On the Rooms page, enter room number 904 and price: abc
3. Click Create
 
**Expected result:** The room is not created, and the error explains that the price must be a number.
 
**Actual result:** The room is not created, but the error only says "Failed to create room" with no reason. The same message appears for decimal prices (99.99) and very large prices.
 
---
 
### HBQ-11
**[Admin] New rooms show a broken image and placeholder description on the guest site**
 
| Severity | Priority | Test cases |
|---|---|---|
| Medium | Medium | TC-31 |
 
**Steps to reproduce**
1. Log in to https://automationintesting.online/admin
2. Create room 905 (Single, Price 120, Room details: WiFi)
3. Open the guest homepage and find room 905
 
**Expected result:** The new room appears with price £120, an image and a description.
 
**Actual result:** The room appears with the correct price (£120), but with a broken image and the placeholder text "Please enter a description for this room." The admin create-room form has no fields for an image or description, so there is no way to fix this from the admin panel.
 
**Evidence:** [new room with no image](screenshots/tc-31-new-room-no-image.png)