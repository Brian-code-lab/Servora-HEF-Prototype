# Servora student application prototype

This is a fictional, user-facing concept for a student application journey. Open [`index.html`](index.html) directly in a modern browser or visit the [published prototype](https://brian-code-lab.github.io/Servora-HEF-Prototype/). It is one self-contained HTML file with inline CSS and JavaScript; there is no build step, external asset, library, or network request.

## What the journey shows

1. Sign in with a fictional email address.
2. View an applicant home with draft status, progress, next task, and a complete checklist.
3. Complete six guided sections: Your details, Contact, Academic details, Household, What to prepare, and Review and submit. Academic details is step 3 of 6.
4. Move between sections, save and exit, edit answers from review, and see a simulated submission confirmation and status.
5. Open help to find the `[HELP PHONE]` and `[HELP EMAIL]` placeholders.

Use fictional information only. Do not enter real passwords, identity details, contact details, financial/payment information, or other personal data.

## What is simulated

Sign-in, draft saving, submission, application reference, review, and status are local demonstrations; nothing is sent to HELB, a government service, or any other organisation. Draft answers are stored in this browser's local storage when available. If storage is unavailable, the page warns that the draft lasts only until the tab closes. When offline, “Check connection” reads the browser's connection status without making a network request. No password or file bytes are requested or stored, and the preparation checklist does not upload documents. The fictional-data and non-affiliation notice remains visible on every screen.

## Assumptions to validate

The six-section structure, institution choices, “Loan / Scholarship / Both / Not sure” funding options, household fields, county list, help language, and preparation checklist are illustrative—not official requirements or eligibility advice. Confirm all fields, options, documents, privacy practices, and next steps with the responsible service before using them in a real product. Servora is neutral concept branding and is not affiliated with HELB or the Government of Kenya.

## Manual flow and accessibility checklist

- [ ] Sign in with a fictional email, open each section from the checklist, and confirm Academic details is step 3 of 6.
- [ ] Enter fictional answers; verify draft-saved feedback, refresh, return to the draft, and edit an earlier section.
- [ ] Try continuing with required fields empty; confirm inline messages identify the issue and focus moves to the first invalid field.
- [ ] Review and edit answers, submit the simulated application, then inspect confirmation, status, and sign-out/resume.
- [ ] Use keyboard only; check visible focus, heading focus after navigation, labels, help-dialog open/close/Escape, and live announcements.
- [ ] Check at 320 px, 360 px, and desktop widths, then zoom to 200%; confirm controls remain usable without horizontal scrolling.
- [ ] Disable browser storage and confirm the in-memory warning; test reduced-motion settings and inspect browser console/contrast in supported target browsers.
