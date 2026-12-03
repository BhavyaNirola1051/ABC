# Lab 01-02: Client-Server Architecture and HTTP in Browser DevTools

**Course:** Introduction to Web Technologies (26CSE0106) | **CO:** CO1
**Submitted by:** Bhavya Nirola | Roll No. 2610991051 | Chitkara University

## Aim
To explain client-server architecture and observe HTTP requests and responses using browser developer tools.

## Concepts Used
- Client-server model
- HTTP request/response
- HTTP methods and status codes
- Browser DevTools (Network tab)

## Files
- `index.html`
- `data.json`

## How to Run
Open `index.html` in a browser (double-click, or use the VS Code Live Server extension).

Serve it locally (needed for `fetch`): `python -m http.server 8000`, then open http://localhost:8000.

## Steps and Observations
1. Open the page, press **F12**, go to the **Network** tab, reload.
2. Click `index.html` and note the details below; then click the button and inspect `data.json`.

| Item | What I observed |
|---|---|
| Request URL | |
| Request Method | GET |
| Status Code | 200 OK |
| Request headers (Host, User-Agent, Accept) | |
| Response headers (Content-Type, Content-Length) | |
| Protocol | HTTP/1.1 or HTTP/2 |

**Flow:** Browser (client) -> DNS lookup -> HTTP request -> Server -> HTTP response -> Browser renders page.

## Output Screenshot
Add your screenshot at `screenshots/output.png`, then it will show here:

![Output](screenshots/output.png)
