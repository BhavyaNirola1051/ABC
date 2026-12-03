# Lab 49-52: Maintaining the Deployed Website

**Course:** Introduction to Web Technologies (26CSE0106) | **CO:** CO6
**Submitted by:** Bhavya Nirola | Roll No. 2610991051 | Chitkara University

## Aim
To maintain the deployed website by updating content, checking and correcting broken links, validating HTML and CSS and verifying responsive behaviour.

## Concepts Used
- Content updates and version control
- Broken link checking
- Validation and accessibility checks
- Responsive verification

## Files
- `index.html`
- `check_links.py`

## How to Run
Open `index.html` in a browser (double-click, or use the VS Code Live Server extension).

## Maintenance Checklist
- [ ] Update page content and commit with a clear message
- [ ] Run `python check_links.py` and fix any BROKEN lines
- [ ] Validate HTML (validator.w3.org) and CSS (jigsaw.w3.org)
- [ ] Check accessibility (Lighthouse > Accessibility)
- [ ] Test at 375px, 768px and 1280px widths
- [ ] `git add . && git commit -m "Maintenance update" && git push`

Note: `buggy.html` in Lab 39-40 intentionally has broken links, so the checker may report them.

## Output Screenshot
Add your screenshot at `screenshots/output.png`, then it will show here:

![Output](screenshots/output.png)
