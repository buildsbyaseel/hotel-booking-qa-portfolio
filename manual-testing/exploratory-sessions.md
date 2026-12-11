# Exploratory Testing Sessions – Shady Meadows B&B
 
Session-based exploratory testing of Shady Meadows B&B (Restful Booker Platform v2.2). Each session follows one charter inside a time box. Findings marked as bugs are logged in Jira and written up in [bug-reports.md](bug-reports.md); test case ideas feed into [test-cases.csv](test-cases.csv).
 
*Dates in these sessions are written MM/DD/YYYY (US format). The site itself displays dates as DD/MM/YYYY.*
 
---
 
## Session 1: Booking Dates
 
| Field | Value |
|---|---|
| **Charter** | Explore booking dates with boundary testing and invalid inputs, such as past dates and long stays, to discover date validation problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/04/2026 |
| **Duration** | 35 minutes |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |
 
### What I tested
 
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
 
---
 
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
- Apostrophe in first and last name (O'Brien) → accepted (as expected)
- Hyphen in first name (Anne-Marie) → accepted (as expected)
- Numbers in first and last name → accepted, as long as length limits are met
- First and last name left blank → error "must not be blank" (as expected)
 
**First name length (error says 3–18)**
- 1 character (M) → rejected with "size must be between 3 and 18" ([screenshot](screenshots/s2-f2-vague-name-length-error.png))
- 2 characters (MM) → rejected, same message
- Changed MM to MIL (3 characters) after the error → "This page couldn't load" ([screenshot](screenshots/s2-f3-page-failed-on-valid-name.png)); MIL entered on a fresh page was accepted
- 17 characters → accepted; 18 → accepted; 19 → rejected (limit enforced correctly)
 
**Last name length (error says 3–30)**
- 1 character (F) → rejected with "size must be between 3 and 30" ([screenshot](screenshots/s2-f4-last-name-length-error.png))
- 2 characters (Fa) → rejected, same message
- Changed to Fan (3 characters) after the error → "This page couldn't load" again ([screenshot](screenshots/s2-f3-page-fails-after-error-2.png))
- Fan (3 characters) on a refreshed page → accepted
- 29 characters → accepted; 30 → accepted; 31 → rejected (limit enforced correctly)
 
**Phone length and format (error says 11–21)**
- 10 digits → rejected; 11 → accepted; 20 → accepted; 21 → rejected
- Letters in the phone number → accepted, as long as the length limit is met
 
**Email**
- mfang@example.com → accepted
- m@example.com → accepted
- mfang+test@example.com (plus sign) → accepted (as expected)
- milton.fang@example.com (dot in name) → accepted (as expected)
- mfang@mail.example.com (subdomain) → accepted (as expected)
- MFANG@EXAMPLE.COM (uppercase) → accepted (as expected)
- 2123 → rejected with "must be a well-formed email address"
- sasa.com → rejected, same message
- mfang@@example.com (two @ signs) → rejected, same message (as expected)
 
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
- Hyphenated last names (e.g. Smith-Jones)
- Remaining invalid email formats on the booking form (mfangexample.com, @example.com, mfang@, mfang@example, m fang@example.com); these were covered on the contact form in Session 4
 
---
 
## Session 3: Admin Rooms and Access
 
| Field | Value |
|---|---|
| **Charter** | Explore admin room management and access control with invalid data and unauthorized actions to discover data-integrity and security problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/08/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |
 
### What I tested
 
**Room number**
- Duplicate room number (104 created twice, same details) → second room created with no error ([screenshot](screenshots/s3-f1-duplicate-room-number.png))
- Empty room number → rejected with "Room name must be set"
- Letters in room number (104a) → room created ([screenshot](screenshots/s3-f3-decimal-price-rejected.png))
 
**Room price**
- Price of 0 → rejected with "must be greater than or equal to 1"
- Negative price → rejected, same message
- Decimal price (99.99) → rejected with "Failed to create room"; a whole number (12) worked ([screenshot](screenshots/s3-f3-decimal-price-rejected.png))
- Letters in price → rejected with "Failed to create room"
- Very large price → rejected with "Failed to create room"
 
**Admin access while logged out**
- /admin/report → redirected to the login page (as expected)
- /admin/message → redirected to the login page (as expected)
 
**Admin changes on the guest side**
- Rooms created in admin (£125 and £12) appear on the guest homepage with the correct prices, but both show a broken image and the placeholder text "Please enter a description for this room" ([screenshot](screenshots/s3-f6-new-rooms-on-guest-site.png))
 
**Cleanup**
- Rooms created during this session were deleted afterward
 
### Findings
 
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | Bug | Duplicate room numbers are allowed: room 104 was created twice with identical details. Guests and admins can't tell the rooms apart, and bookings could go to the wrong one ([screenshot](screenshots/s3-f1-duplicate-room-number.png)) | High |
| F2 | Usability | Price errors for decimals, letters and very large values all show "Failed to create room," which doesn't explain what's wrong or what's allowed | Medium |
| F3 | Question | Decimal prices (99.99) are rejected; only whole numbers are accepted. Unclear if this is intended ([screenshot](screenshots/s3-f3-decimal-price-rejected.png)) | Medium |
| F4 | Usability | Leaving the room number empty shows "Room name must be set," but the field is labeled as a room number, not a name | Low |
| F5 | Question | Letters are accepted in room numbers (104a); unclear if this is intended ([screenshot](screenshots/s3-f3-decimal-price-rejected.png)) | Low |
| F6 | Usability | Rooms created in admin appear on the guest homepage with a broken image and the placeholder description "Please enter a description for this room"; the admin create-room form has no fields for an image or description ([screenshot](screenshots/s3-f6-new-rooms-on-guest-site.png)) | Medium |
 
### Questions
- Should room numbers be unique? (F1)
- Should prices allow decimals, like 99.99? (F3)
- What is the maximum allowed room price? (F2)
- Are letters allowed in room numbers, like 104a? (F5)
- How should admins add a photo and description to a new room? (F6)
 
### Ideas for test cases
- Duplicate room number is rejected (F1)
- Room number is required (empty rejected)
- Price boundaries: 0 rejected, 1 accepted, maximum accepted, maximum + 1 rejected
- Negative price is rejected
- Decimal price is handled per the pricing rules (F3)
- Letters in price are rejected with a clear message (F2)
- Admin pages (/admin/rooms, /admin/report, /admin/message) redirect to login when logged out
- Error messages name the field and explain the rule (F2, F4)
- A room created in admin appears on the guest homepage with the correct price, image and description (F6)
 
### Not covered this session
- The exact maximum room price (boundary not found)
 
---
 
## Session 4: Contact Form Validation
 
| Field | Value |
|---|---|
| **Charter** | Explore the contact form with boundary testing and invalid inputs, such as character limits, bad email and phone formats, and special characters, to discover input validation problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/08/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome 158.0.8127.89 (64-bit) |
 
### What I tested
 
**Name (no limits shown)**
- 1 character → accepted ([screenshot](screenshots/s4-f2-name-no-boundary.png))
- 2 characters → accepted
- Very long name → accepted
 
**Email**
- Normal email (mfang@example.com) → accepted (as expected)
- mfangexample.com (no @) → rejected with "must be a well-formed email address" (as expected)
- @example.com (nothing before @) → rejected, same message (as expected)
- mfang@ (nothing after @) → rejected, same message (as expected)
- mfang@example (no dot in domain) → accepted
 
**Phone (error says "Phone must be between 11 and 21 characters")**
- 10 digits → rejected with "Phone must be between 11 and 21 characters."
- 11, 12, 20 and 21 digits → accepted
- 22 digits → rejected, same message
- Empty → rejected with "Phone may not be blank"
- Letters only (abcdefghijk) → accepted; form submitted with a confirmation message
- With + (+12191233333) → accepted
- With spaces (1 219 123 3333) → accepted
- With dashes (1-219-123-3333) → accepted
- With brackets (+1 (219) 123-3333) → accepted
- Compared with the booking form → 21 digits is accepted here but rejected on the booking form (Session 2 F6); errors here name the field, unlike the booking form (Session 2 F1, F2)
 
**Subject (error says "Subject must be between 5 and 100 characters")**
- Empty → rejected with two messages at once: "Subject must be between 5 and 100 characters." and "Subject may not be blank"
- 4 characters → rejected with "Subject must be between 5 and 100 characters."
- 5, 6, 99 and 100 characters → accepted (limit enforced correctly)
- 101 characters → rejected, same message
- Special characters (Room #2 – late check-in?!) → accepted (as expected)
 
**Message (error says "Message must be between 20 and 2000 characters")**
- Empty → rejected with "Message must be between 20 and 2000 characters."
- 19 characters → rejected, same message
- 20, 21, 1999 and 2000 characters → accepted (limit enforced correctly)
- 2001 characters → rejected
 
### Findings
 
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | Bug | Phone field accepts letters only (abcdefghijk) and the message is submitted; same issue as the booking form (Session 2 F5) | Medium |
| F2 | Bug | Name field has no minimum or maximum length: 1 character, 2 characters and a very long name are all accepted. The booking form requires 3–18 characters for a first name ([screenshot](screenshots/s4-f2-name-no-boundary.png)) | Medium |
| F3 | Usability | Phone rules differ between forms: 21 digits is accepted here but rejected on the booking form, and this form's errors name the field while the booking form's don't | Low |
| F4 | Question | An email with no dot in the domain (mfang@example) is accepted; this is technically valid but unlikely to reach a real guest | Low |
| F5 | Observation | Submitting an empty subject shows two error messages at once ("must be between 5 and 100 characters" and "may not be blank") | Low |
 
### Questions
- Should the contact form name field have length limits like the booking form? (F2)
- Should both forms use the same phone rules: 11–20 or 11–21 digits, and letters allowed or not? (F1, F3)
- Should emails without a domain dot be accepted? (F4)
 
### Ideas for test cases
- Phone field rejects letters on the contact form (F1)
- Contact form name field enforces a minimum and maximum length (F2)
- Phone limits and error messages are the same on the booking and contact forms (F3)
- Subject boundaries: 4 rejected, 5 accepted, 100 accepted, 101 rejected
- Message boundaries: 19 rejected, 20 accepted, 2000 accepted, 2001 rejected
- Phone formats with +, spaces, dashes and brackets are accepted
- Empty required fields show one clear error each (F5)
 
### Not covered this session
- HTML in the message (e.g. `<b>hello world, testing html</b>`) and how it displays in admin Messages
- Correcting a field after an error and resubmitting (whether the Session 2 F3 crash also happens here)
- Exact length of the "very long name" (not recorded)
 