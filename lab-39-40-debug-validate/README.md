# Lab 39-40: Debugging and Validating HTML/CSS

**Course:** Introduction to Web Technologies (26CSE0106) | **CO:** CO6
**Submitted by:** Bhavya Nirola | Roll No. 2610991051 | Chitkara University

## Aim
To identify and correct errors in a college website using Browser Developer Tools and validate the corrected HTML and CSS.

## Concepts Used
- Browser DevTools (Elements, Console, Network)
- W3C HTML and CSS validators
- Common errors: unclosed/mismatched tags, wrong paths, missing alt

## Files
- `buggy.html`
- `index.html`
- `styles.css`
- `campus.svg`
- `about.html`

## How to Run
Open `index.html` in a browser (double-click, or use the VS Code Live Server extension).

## Errors Found in `buggy.html` and Fixes
| # | Error | Fix |
|---|---|---|
| 1 | `<title>` tag not closed | Added `</title>` |
| 2 | Missing `lang`, charset and viewport | Added to `<html>` and `<head>` |
| 3 | `<h1>` closed with `</h2>` | Changed to `</h1>` |
| 4 | Broken link `about.htm` | Changed to `about.html` |
| 5 | Wrong anchor `#cantact` | Changed to `#contact` |
| 6 | Image `campus.jpg` missing and no `alt` | Used `campus.svg` with alt text |
| 7 | `<b>` and `<p>` not closed | Closed both tags |
| 8 | `<li>` items not closed | Closed each `<li>` |

## Validation
- HTML: https://validator.w3.org (upload `index.html`)
- CSS: https://jigsaw.w3.org/css-validator
Paste a screenshot of the "No errors" result in `screenshots/`.

## Output Screenshot
Add your screenshot at `screenshots/output.png`, then it will show here:

![Output](screenshots/output.png)
