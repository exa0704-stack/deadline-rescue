# Deadline Rescue

A responsive web app that turns a vague assignment into a step-by-step plan, tracks progress, and shows a plain-language deadline risk signal — so a solo student always knows the one next action to take.

Built for the AWS **Amplify Your Ideas** hackathon (category: Daily Life Enhancement, `#daily-life-enhancement`).

**Live demo:** [PLACEHOLDER — replace with the live AWS Amplify public URL after deployment, before submitting]

## Features
- Add an assignment in under a minute: title, subject, deadline, difficulty
- Automatic step breakdown by difficulty — Easy 4 steps, Medium 6, Hard 8 (research → outline → draft → review → submit)
- Progress tracking with per-assignment checklists; add, check off, or delete steps
- Deadline risk signal: On track / Cutting it close / Rescue zone, with a D-day countdown and a "next action" for each assignment
- Re-planning when you fall behind: **Re-plan** splits the remaining steps across the days left, with a focus-time estimate per day, and **Trim optional steps** can drop optional polish to protect a submittable result
- Glanceable home view, responsive for phone and desktop; three sample assignments included so the first screen is never empty
- No account, no server: data is stored in the browser (localStorage) and survives refresh

## Tech
- Front end: a single self-contained static page (`index.html` — HTML, CSS, and vanilla JavaScript, no build step, no dependencies)
- Storage: browser localStorage (`deadline-rescue-v1`)
- Hosting/deployment: AWS Amplify (free tier); the live public URL above must stay up throughout judging
- [PLACEHOLDER — after the Amplify skill in the AWS Agent Toolkit is installed and used, replace this line with a one-sentence note of how it was used; do not claim this before it happens]

## Running locally
1. Clone this repository.
2. Serve the folder with any static server (for example `npx serve .`) or open `index.html` in a browser.
3. Add your first assignment and check off a step.

## Deploying on AWS Amplify
1. Push this repository to GitHub.
2. In the Amplify console, choose **Host web app** → GitHub → this repository.
3. Build settings: no build command is needed — the app is a single static file. Set the build command empty and the output directory to the repository root (`/`). (The included `amplify.yml` already expresses this.)
4. Deploy, open the public URL, and verify: add an assignment, check off a step, refresh the page, and confirm the progress is still there.

## Cost to run
Designed for the AWS Amplify free tier — $0 during judging. Beyond free-tier limits, a lightweight app of this size typically costs a few dollars per month.

## License
Created for hackathon submission; all rights reserved by the author unless otherwise stated.
