# Lab 41-44: Cross-Browser Testing and Performance Optimization

**Course:** Introduction to Web Technologies (26CSE0106) | **CO:** CO6
**Submitted by:** Bhavya Nirola | Roll No. 2610991051 | Chitkara University

## Aim
To test a responsive college event webpage on different browsers and screen sizes, identify compatibility issues and optimise images, CSS and media resources.

## Concepts Used
- Cross-browser and responsive testing (DevTools device mode)
- Lazy loading, width/height attributes
- Minified CSS, fewer requests
- Lighthouse audit

## Files
- `index.html`
- `style.css`
- `style.min.css`
- `img/1.svg`
- `img/2.svg`
- `img/3.svg`

## How to Run
Open `index.html` in a browser (double-click, or use the VS Code Live Server extension).

## Testing Table (fill in)
| Browser / Device | Layout OK? | Issues found | Fix applied |
|---|---|---|---|
| Chrome (desktop) | | | |
| Firefox | | | |
| Edge | | | |
| Mobile 375px (DevTools) | | | |
| Tablet 768px (DevTools) | | | |

## Optimisations Done
1. Images given `width`/`height` (no layout shift) and `loading="lazy"`.
2. CSS minified (`style.css` -> `style.min.css`).
3. `max-width:100%` on images for responsive scaling; use WebP/compressed images for real photos.
4. Run **Lighthouse** (DevTools > Lighthouse) before and after; record the scores.

## Output Screenshot
Add your screenshot at `screenshots/output.png`, then it will show here:

![Output](screenshots/output.png)
