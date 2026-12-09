
# Exploratory Testing Sessions – Shady Meadows B&B

## Session 1: Booking Dates

| Field | Value |
|---|---|
| **Charter** | Explore booking dates with boundary testing and invalid inputs, such as past dates and long stays, to discover date validation problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/024/2026 |
| **Duration** | 35 minutes |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |

### What I tested

*Dates in this session are written MM/DD/YYYY (US format). The site itself displays dates as DD/MM/YYYY.*

**Default behavior**
- Loaded and refreshed the homepage → check-in defaults to today's date; dates stayed the same after refresh ([screenshot](screenshots/s1-default-dates.png))

**Valid range (baseline)**
- Check-in 12/12/2026, check-out 12/15/2026 → 3 rooms shown with normal pricing (as expected) ([screenshot](screenshots/s1-valid-range-baseline.png))

**Past dates**
- Check-in yesterday (12/03/2026), check-out 12/05/2026 → 1 room shown as available; Book Now led to the reservation page
- Check-in 11/30/2026, check-out 12/03/2026 (both in the past) → all 3 rooms shown as available

**Same-day stay**
- Check-in and check-out both today → all 3 rooms shown; price £0 per night, plus £25 cleaning fee and £15 service fee

**Check-out before check-in**
- Check-in 08/17/2028, check-out 12/15/2026 → 3 rooms shown; Single room total of -£61,060 (-611 nights × £100 + £40 fees) ([screenshot](screenshots/s1-f1-negative-price.png))

**Very long stay**
- Check-in today, check-out 11/30/2030 (1,457 nights) → 3 rooms shown; Single room total of £145,740 (1,457 nights × £100 + £40 fees)

**Reservation page calendar**
- Clicked Book Now under a room → reservation page calendar shows the dates already selected, and they can't be changed; the user has to go back to the homepage to pick new dates
- Clicked the Book Now button near the top of the homepage → page scrolls down to the rooms, with the date picker out of view; clicking a room's Book Now goes straight to the reservation page with the default dates, which can't be edited there ([screenshot](screenshots/s1-f6-book-now-skips-dates.png))


### Findings

| # | Type | Description | Severity |
|---|---|---|---|
| F1 | Bug | Check-out date before check-in date is accepted; rooms show as available and the total price is negative: -£61,060 for -611 nights ([screenshot](screenshots/s1-f1-negative-price.png)) | Critical |
| F2 | Bug | Past check-in date is accepted: a stay starting yesterday shows an available room and can proceed to the reservation page | High |
| F3 | Bug | A stay entirely in the past (11/30/2026–12/03/2026) shows all rooms as available | High |
| F4 | Bug | Same-day check-in and check-out (0 nights) is accepted; shows £0 per night but still charges £40 in fees | Medium |
| F5 | Bug / Usability | Dates can't be changed on the reservation page calendar; the user must go back to the homepage to change them | Medium |
| F6 | Usability | The top Book Now button scrolls past the date picker, so users can reach the reservation page with default dates without seeing or choosing them ([screenshot](screenshots/s1-f6-book-now-skips-dates.png)) | Medium |
| F7 | Question | A stay of 1,457 nights (about 4 years) is accepted with no maximum length; Single room total £145,740. Unclear if a limit is intended | Low |
| F8 | Observation | The number of available rooms changes by date range (1 or 3 rooms shown); the availability rules are unknown | Low |


### Questions
- Should past check-in dates be blocked? (F2, F3)
- Should the system reject a check-out date that's before the check-in date, and show an error? (F1)
- Are same-day (0-night) bookings intended, for example day use? If not, why are £40 in fees still charged? (F4)
- Is there a maximum stay length? (F7)
- Is the reservation page calendar meant to be read-only, or should guests be able to change dates there? (F5)
- What determines which rooms show as available for a given date range? (F8)


### Ideas for test cases
- Check-out date before check-in date is rejected with an error (F1)
- Past check-in date is rejected (F2)
- Check-in date of today is accepted (boundary for F2)
- A date range entirely in the past is rejected (F3)
- Same-day check-in and check-out is rejected, or handled as intended (F4)
- A 1-night stay calculates the correct total (boundary)
- Total price = nightly rate × nights + £25 cleaning fee + £15 service fee, for 1, 3 and 7 nights
- Total price is never negative (F1)
- A very long stay is handled according to any maximum stay limit (F7)
- Dates can be changed from the reservation page, or the user is told how (F5)
- The top Book Now button leads users to choose dates before reaching a room (F6)


## Session 2: Reservation Form Validation

| Field | Value |
|---|---|
| **Charter** | Explore the reservation form with boundary testing and invalid inputs, such as character limits and bad name, email and phone formats, to discover input validation problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/04/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |

### What I tested

**Baseline**
- Normal booking with a 10-digit US phone (2191233333) → rejected with "size must be between 11 and 21" ([screenshot](screenshots/s2-f1-vague-phone-error.png))
- Same booking with an 11-digit phone (12191233333) → Booking Confirmed ([screenshot](screenshots/s2-11-digit-phone-accepted.png))


**Name format**
- First name in all caps (MILTON) → accepted (as expected)
- First and last name both in all caps (MILTON FANG) → accepted (as expected)
- Numbers in first and last name → accepted, as long as length limits are met
- First and last name left blank → error "must not be blank" (as expected)
- Apostrophe in first and last name (O'Brien) → accepted (as expected)


**First name length (error says 3–18)**
- 1 character (M) → rejected with "size must be between 3 and 18" ([screenshot](screenshots/s2-f2-vague-name-length-error.png))
- 2 characters (MM) → rejected, same message
- Hyphen in first name (Anne-Marie) → accepted (as expected)
- 17 characters → accepted; 18 → accepted; 19 → rejected (limit enforced correctly)
- Changed MM to MIL (3 characters) after the error → "This page couldn't load" ([screenshot](screenshots/s2-f3-page-failed-on-valid-name.png)); MIL entered on a fresh page was accepted


**Last name length (error says 3–30)**
- 1 character (F) → rejected with "size must be between 3 and 30" ([screenshot](screenshots/s2-f4-last-name-length-error.png))
- 2 characters (Fa) → rejected, same message
- Changed to Fan (3 characters) after the error → "This page couldn't load" again ([screenshot](screenshots/s2-f3-page-fails-after-error-2.png))
- Fan (3 characters) on a refreshed page → accepted
- 29 characters → accepted; 30 → accepted; 31 → rejected (limit enforced correctly)
- Hyphen in last name (Anne-Marie) → accepted (as expected)


**Phone length and format (error says 11–21)**
- 10 digits → rejected; 11 → accepted; 20 → accepted; 21 → rejected
- Letters in the phone number → accepted, as long as the length limit is met


**Email**
- mfang@example.com → accepted
- m@example.com → accepted
- 2123 → rejected with "must be a well-formed email address"
- sasa.com → rejected, same message
- mfang+test@example.com (plus sign) → accepted (as expected)
- milton.fang@example.com (dot in name) → accepted (as expected)
- mfang@mail.example.com (subdomain) → accepted (as expected)
- MFANG@EXAMPLE.COM (uppercase) → accepted (as expected)
- mfang@@example.com (two @ signs) → rejected with "must be a well-formed email address" (as expected)

### Findings

| # | Type | Description | Severity |
|---|---|---|---|
| F3 | Bug | After a validation error, correcting the field to a valid value and resubmitting shows "This page couldn't load." Happened twice (first name MM → MIL, last name Fa → Fan); the same values work on a fresh page. One retry did not reproduce it | High |
| F5 | Bug | Phone field accepts letters, as long as the length limit is met | Medium |
| F1 | Usability | Phone error "size must be between 11 and 21" doesn't name the field or explain the format; a standard 10-digit US number is rejected with no hint to add a country code | Medium |
| F2 | Usability | Name length errors ("size must be between 3 and 18") don't say which field they refer to and use technical wording | Medium |
| F6 | Bug | Phone limit doesn't match its error message: the message says 11–21, but 21 digits is rejected (the real maximum is 20) | Low |
| F7 | Bug | Numbers are accepted in first and last names | Low |
| F4 | Question | First name allows 3–18 characters but last name allows 3–30; the 3-character minimum also blocks real short names (e.g. Al, Li, Wu) | Low |

### Questions
- Are the different first and last name limits (3–18 vs 3–30) intentional? (F4)
- Should short real names (2 characters) be allowed? (F4)
- What phone formats should be accepted: country code required, spaces, +, dashes? (F1)
- Should the phone limit be 11–20 or 11–21? The message and the behavior disagree (F6)

### Ideas for test cases
- Correcting a field after a validation error and resubmitting completes the booking (F3)
- Phone field rejects letters (F5)
- Phone boundaries: 10 rejected, 11 accepted, 20 accepted, 21 per spec (F6)
- First name boundaries: 2 rejected, 3 accepted, 18 accepted, 19 rejected
- Last name boundaries: 2 rejected, 3 accepted, 30 accepted, 31 rejected
- Names with apostrophes and hyphens are accepted (O'Brien, Anne-Marie)
- Names with numbers are rejected (F7)
- Invalid emails are rejected (no @, nothing after @, no domain dot, spaces)
- Valid emails are accepted (plus sign, dot in name, subdomain)
- Error messages name the field they refer to (F1, F2)

### Not covered this session
- Remaining invalid email formats (missing @, nothing before or after @, no domain dot, spaces)


## Session 3: Admin Rooms and Access
 
| Field | Value |
|---|---|
| **Charter** | Explore admin room management and access control with invalid data and unauthorized actions to discover data-integrity and security problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/06/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |
 
### What I tested
 
**Room number**
- Duplicate room number (104 created twice) → 
- Empty room number → 
- Letters in room number → 
 
**Room price**
- Price of 0 → 
- Negative price → 
- Decimal price (99.99) → 
- Letters in price → 
- Very large price → 
 
**Admin access while logged out**
- /admin/report → 
- /admin/message → 
 
**Admin changes on the guest side**
- New room appears on the homepage with the correct price → 
 
**Cleanup**
- Rooms created during this session were deleted afterward
 
### Findings
 
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | | | |
 
### Questions
- 
 
### Ideas for test cases
- 
 
---
 
## Session 4: Contact Form Validation
 
| Field | Value |
|---|---|
| **Charter** | Explore the contact form with boundary testing and invalid inputs, such as character limits, bad email and phone formats, and special characters, to discover input validation problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/06/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |
 
### What I tested
 
**Name**
- Limits (from error message) → 
- Boundaries (just below, at, just above) → 
 
**Email**
- Invalid formats → 
- Valid formats → 
 
**Phone**
- Limits and boundaries → 
- Same rules as the booking form? → 
 
**Subject**
- Limits and boundaries → 
 
**Message**
- Limits and boundaries → 
- HTML in message (`<b>hello</b>`), checked in admin Messages → 
 
**Correcting a field after an error (F3 from Session 2)**
- Same crash on the contact form? → 
 
### Findings
 
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | | | |
 
### Questions
- 
 
### Ideas for test cases
- 
 