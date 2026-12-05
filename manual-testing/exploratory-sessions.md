
# Exploratory Testing Sessions – Shady Meadows B&B

## Session 1

| Field | Value |
|---|---|
| **Charter** | Explore booking dates with boundary testing and invalid inputs, such as past dates and long stays, to discover date validation problems. |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/02/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome Version 158.0.8127.89 (Official Build) (64-bit) |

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
- (things you're unsure about: is this a bug or intended?)
### Questions
- Should past check-in dates be blocked? (F2, F3)
- Should the system reject a check-out date that's before the check-in date, and show an error? (F1)
- Are same-day (0-night) bookings intended, for example day use? If not, why are £40 in fees still charged? (F4)
- Is there a maximum stay length? (F7)
- Is the reservation page calendar meant to be read-only, or should guests be able to change dates there? (F5)
- What determines which rooms show as available for a given date range? (F8)
### Ideas for test cases
- (anything that should become a formal test case tomorrow)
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
## Session 2

| Field | Value |                             
|---|---|
| **Charter** |  |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/02/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome Version 158.0.8127.89 (Official Build) (64-bit) |

### What I tested
- (each thing you tried, one per line)

### Findings
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | Bug / Question / Observation | | High / Medium / Low |

### Questions
- (things you're unsure about: is this a bug or intended?)

### Ideas for test cases
- (anything that should become a formal test case tomorrow)


## Session 3

| Field | Value |
|---|---|
| **Charter** |  |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/02/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome Version 158.0.8127.89 (Official Build) (64-bit) |

### What I tested
- (each thing you tried, one per line)

### Findings
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | Bug / Question / Observation | | High / Medium / Low |

### Questions
- (things you're unsure about: is this a bug or intended?)

### Ideas for test cases
- (anything that should become a formal test case tomorrow)


## Session 4

| Field | Value |
|---|---|
| **Charter** |  |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/02/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome Version 158.0.8127.89 (Official Build) (64-bit) |

### What I tested
- (each thing you tried, one per line)

### Findings
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | Bug / Question / Observation | | High / Medium / Low |

### Questions
- (things you're unsure about: is this a bug or intended?)

### Ideas for test cases
- (anything that should become a formal test case tomorrow)



## Session 5

| Field | Value |
|---|---|
| **Charter** |  |
| **Tester** | Aseel Ibrahim |
| **Date** | 12/02/2026 |
| **Duration** | 45 minutes |
| **Environment** | Windows 11, Google Chrome Version 158.0.8127.89 (Official Build) (64-bit) |

### What I tested
- (each thing you tried, one per line)

### Findings
| # | Type | Description | Severity |
|---|---|---|---|
| F1 | Bug / Question / Observation | | High / Medium / Low |

### Questions
- (things you're unsure about: is this a bug or intended?)

### Ideas for test cases
- (anything that should become a formal test case tomorrow)



