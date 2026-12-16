# Servora HEF application prototype

Open `hef-student-prototype.html` directly in a modern browser or visit the [published prototype](https://brian-code-lab.github.io/Servora-HEF-Prototype/). It is one offline-capable HTML file: no build step, external code, fonts, images, or network calls are needed. The existing Servora homepage and legacy GitHub Pages setup are unchanged.

## Try the prototype

Use fictional details only. The collapsed **For testers, not part of the design** panel can set a five-second activation expiry, fail the first upload or submission, simulate offline mode, trigger the inactivity warning, clear saved state, and download the event log. The log contains only screen/event names, timestamps, and elapsed time—not form values, contact details, filenames, or passwords.

The email link, file transfer, network retry, submission, review and status updates are simulations. The browser stores application answers in local storage when available; the password and actual file contents are never stored. If local storage is unavailable, the page continues in memory and warns that progress will not survive closing the tab.

**Assumptions:** The four application sections, fields, county list, document examples, and all service language are illustrative for a first-time undergraduate applicant in Kenya. Confirm every field and requirement against the current official application before any real use. The contact route is intentionally shown as `[HELP PHONE]` and `[HELP EMAIL]`. This is not an official HEF, HELB, or government service.

## Manual test checklist

- [ ] Create an account with fictional email and an 8+ character demo password; verify invalid input is explained beside the field and focus moves to the first error.
- [ ] Activate the simulated link and complete all four steps; go back, review every entry, edit one planted mistake, consent, submit, and confirm the reference and next action.
- [ ] Turn on **Make activation link expire**, create an account, wait five seconds, resend, and activate without registering again.
- [ ] Turn on **Make the first upload fail**, select a small PDF/JPG/PNG, retry, and continue; try an unsupported file and a file over 2 MB.
- [ ] Turn on **Make the first submit fail**, submit once, check the saved recovery screen, retry, and confirm submission.
- [ ] Turn on offline mode, verify the persistent message and saved work, refresh, then retry the connection.
- [ ] Trigger the timeout warning; choose **Stay signed in**, then trigger it again and sign out. Verify saved work remains and the shared-phone reminder appears.
- [ ] Refresh during application steps and verify answers and the last screen resume; restart only when ready to clear them.
- [ ] Use keyboard only (Tab, Shift+Tab, Enter, Space, Escape); verify heading focus on screen changes, visible focus, labels, dialog focus, and first-error focus.
- [ ] Check 320 px, 360 px, and desktop widths; zoom text to 200% and verify nothing clips or requires horizontal scrolling.
- [ ] If browser tooling is available, check contrast and the console; repeat with local storage disabled and confirm the in-memory warning.
- [ ] Download the JSON event log and confirm it contains no entered data.

## Screen-to-requirement map

The request supplied acceptance descriptions for the listed requirements below, but not the wording for R04, R07, R08, R14, R20, or R29. Those six are explicitly unverified rather than guessed. Global requirements apply on every screen.

| Screen | Requirements visibly supported |
|---|---|
| S1 Create account | R01, R09, R12, R13, R17, R18, R26 |
| S2 Check your email | R09, R18, R21, R23, R25, R26 |
| S3 Link expired | R21, R23, R25, R26 |
| S4 Status-first home | R02, R03, R10, R18, R26 |
| S5 Step list | R02, R10, R13, R18 |
| S6 Your details | R03, R09, R10, R13, R18, R26 |
| S7 Your family | R03, R09, R10, R13, R15, R18, R26 |
| S8 Documents | R09, R10, R13, R18, R23, R24, R25 |
| S9 Review | R05, R09, R10, R13, R18 |
| S10 Submit unavailable | R18, R23, R25, R26 |
| S11 Submitted | R06, R16, R23, R26 |
| S12 Status | R22, R26 |
| S13 Timeout warning | R16, R27 |
| S14 Signed out | R16, R27 |
| Global: banner, help, offline notice, tester panel, layout and persistence | R11, R12, R13, R17, R18, R19, R23, R28 |
| Not specified in supplied acceptance summary | R04, R07, R08, R14, R20, R29 |

This mapping describes intended prototype coverage, not a claim that a formal usability study or conformance audit has passed. Confirm responsive, keyboard, 200% zoom, storage-disabled and contrast checks in the target browsers before treating the checklist as verified.
