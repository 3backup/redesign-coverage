# Room booking redesign coverage

The acceptance criteria come from [requirements.md](requirements.md). The baseline is [baseline.html](baseline.html) and the candidate is [redesign.html](redesign.html). The reviewer opened both pages as a visitor without an account and exercised the flows below in Chromium.

| Requirement | Baseline evidence | Candidate evidence | Verdict | Verification |
| --- | --- | --- | --- | --- |
| RB-01. Review the chosen date | Entered 2028-04-15 in `#date`. Review booking displayed it in `#review-date`. | Repeated the steps and observed the same selected date on review. | Preserved | Interaction |
| RB-02. Specify 1 to 12 attendees and review the count | The number input `#attendees` rejected 0 and 13 as invalid. With 7 attendees, `#review-attendees` displayed 7. | The booking form offers the date and a review action. On the next screen only the date is shown. Neither screen offers a group size control. | Missing | Interaction and source |
| RB-03. Complete a guest reservation | From review, Confirm booking opened `#confirmation`, headed “Booking confirmed”. | From review, Continue opened `#member-sign-in`. This screen requires membership and offers no path to a guest confirmation. | Missing | Interaction and source |
| RB-04. Change the date of R-42 | In the existing reservation, entered 2028-04-17 and selected Save date. `#existing-date` changed to that date. | Opened Reservation details, entered the same date and saved it. The summary showed 2028-04-17. | Preserved | Interaction |

## Follow-up

- Restore a group size control with the required range and carry its value into review. A visitor currently cannot tell whether the reservation accommodates their group.
- Restore a guest confirmation action after review. If the team has decided to require membership, record the approval and update RB-03.

R-42's date editor moved into a disclosure. It still updates the reservation summary. These results cover the local prototype through on-screen confirmation. The example has no booking server.
