# Lab 45-48: Deploying a Static Website on GitHub Pages

**Course:** Introduction to Web Technologies (26CSE0106) | **CO:** CO6
**Submitted by:** Bhavya Nirola | Roll No. 2610991051 | Chitkara University

## Aim
To deploy a tested and optimised static website on GitHub Pages: create the repository, upload the website files and configure Pages.

## Concepts Used
- Git and GitHub basics
- Repository, commit, push
- GitHub Pages (Settings > Pages)
- Static site deployment

## Files
- `index.html`

## How to Run
Open `index.html` in a browser (double-click, or use the VS Code Live Server extension).

## Steps
1. Create a GitHub account and a new **public** repository named `iwt-lab-practical`.
2. In a terminal inside the project folder:
```bash
git init
git add .
git commit -m "IWT lab practical"
git branch -M main
git remote add origin https://github.com/<your-username>/iwt-lab-practical.git
git push -u origin main
```
(No Git? On GitHub choose **Add file > Upload files** and drag the folder contents.)
3. Open **Settings > Pages**. Under *Build and deployment*, set Source = **Deploy from a branch**, Branch = `main`, Folder = `/ (root)`, then Save.
4. Wait about 1 minute. Your site is live at `https://<your-username>.github.io/iwt-lab-practical/`.

## Record
- Repository URL: 
- Live URL: 

## Output Screenshot
Add your screenshot at `screenshots/output.png`, then it will show here:

![Output](screenshots/output.png)
