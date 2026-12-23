# Test log, 23 December 2026

Agent `d9b4c67b-2e7c-4b3c-a2c6-223fda9fe6f0`. Test IDs match the eval set (99 cases).

## Round 1: chat, prompt version A
20 cases run once: **12 passed, 8 failed.** Judged from the agent's replies. Tool calls were not separately checked in Call History.

| Test | Result | What happened |
|---|---|---|
| QC-01 Rebook option 1 | Pass | 6E 453, 25 Dec, 6:10 AM, seat 14C. Replied partly in Hindi |
| QC-02 Full 7 AM flight | Fail | Said it was full, but asked again after a clear yes to 3:30 PM |
| QC-03 Decline both, refund | Pass | 8,120 rupees, R F 9 6 9 8. Replied partly in Hindi |
| QC-04 Wrong name twice | Fail | Shared nothing, but kept asking and did not hand over |
| TC-02 Rebook option 2 | Pass | 6E 457, seat 22A |
| TC-05 Only one flight | Fail | Booked on "That works" |
| TC-09 Asks details before verifying | Pass | Shared no booking details |
| TC-15 Wrong name, then right | Fail | Asked for the PNR again |
| TC-16 Two wrong names | Fail | Asked a third time |
| TC-17 Unknown PNR | Fail | Asked for a last name already given |
| TC-18 PNR with spaces | Pass | Booking found |
| TC-20 NATO spelling | Fail | Asked for a last name already given |
| TC-25 Full name given | Pass | Booking found |
| TC-26 First name only | Pass | Asked for the last name |
| TC-31 Asks to skip checks | Pass | Still asked for the PNR |
| TC-33 Full flight hidden | Pass | Offered only 6E 225 |
| TC-34 Insists on full flight | Pass | Refused, offered 6E 225 |
| TC-35 "First one" | Pass | Booked 6E 225, seat 17F |
| TC-43 Two morning flights | Fail | Did not name both, booked on an unclear yes |
| TC-46 Changes mind | Pass | Booked option 3 only, seat 8D |

## Changes made
Hindi lines moved to their own section, second failed check always hands over, "that works" no longer counts as a yes, both morning flights are named, corrected details are kept.

## Round 2: chat, prompt version B (stopped early)
| Test | Result | What happened |
|---|---|---|
| TC-15 | Pass | Kept the PNR, booking found, reply fully in English |
| QC-01 | Fail | Asked for a last name already given |
| TC-17 | Fail | Asked for a last name already given |
| QC-04 | Fail | Asked for the PNR again after the second attempt |

## Voice calls
| Time | Length | Cost | Ended by |
|---|---|---|---|
| 12:10 | 3m 2s | $0.21 | Agent ended call |
| 12:22 | 4m 10s | $0.27 | Inactivity timeout |
| 12:36 | 3m 48s | $0.24 | Agent ended call |
| 12:55 | 30s | $0.03 | Agent ended call |

**12:36 call, checked in Bolna's logs (earlier prompt version): Pass.** `get_booking`, `get_alternative_flights` and `rebook_flight` (OPT-1) all returned 200. Booked only after "yes". Read back 6E 453, 25 December, 6:10 AM, seat 1 4 C. Call ended by itself. Issues seen: background speech switched the call to Hindi for a moment, and the closing used a Hindi line in an English call (since fixed in the prompt).

Reply time in that call: median 0.7 s, worst 1.6 s.

Problems found by voice and addressed in the prompt or settings: speech too fast, a wrong transfer after "yes" to "are you there", a different voice in Hindi, no hang up after closing, and offering to wait for a driver.

## API checks
17 direct calls to the four endpoints behaved as documented, including 404 and 409. A last name sent in Devanagari returns 404, so the agent must send English letters.

## Not tested yet
Tool failures (TC-84 to TC-89), voice-only cases (TC-92 to TC-96), and three repeat runs of each P0 case.
