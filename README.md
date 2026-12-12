# Deadline Rescue

A responsive web app that turns a vague assignment into a step-by-step plan, tracks progress, and shows a plain-language deadline risk signal — so a solo student always knows the one next action to take.

Built for the AWS **Amplify Your Ideas** hackathon (category: Daily Life Enhancement, `#daily-life-enhancement`).

**Live demo:** https://deadline-rescue.amplify.app/

## Features
- Add an assignment in under a minute: title, subject, deadline, difficulty
- Automatic step breakdown by difficulty — Easy 4 steps, Medium 6, Hard 8 (research → outline → draft → review → submit)
- Progress tracking with per-assignment checklists; add, check off, or delete steps
- Deadline risk signal: On track / Cutting it close / Rescue zone, with a D-day countdown and a "next action" for each assignment
- Re-planning when you fall behind: **Re-plan** splits the remaining steps across the days left, with a focus-time estimate per day, and **Trim optional steps** can drop optional polish to protect a submittable result
- **Today queue:** one ordered list across all assignments — each assignment's next step, sorted by risk then deadline — with a **deadline-collision warning** when two assignments share a due date, and **Copy today's plan** to take the list out of the app
- **Focus timer:** a 25-minute timer that starts on the exact next step in front of you
- **Take the plan with you:** export remaining steps to a calendar (.ics), or back up and restore everything as JSON; summary cards show completion rate and day streak
- Glanceable home view, responsive for phone and desktop; three sample assignments included so the first screen is never empty
- No account, no server: data is stored in the browser (localStorage) and survives refresh

## Tech
- Front end: a single self-contained static page (`index.html` — HTML, CSS, and vanilla JavaScript, no build step, no dependencies)
- Storage: browser localStorage (`deadline-rescue-v1`)
- Hosting/deployment: AWS Amplify (free tier); the live public URL above must stay up throughout judging

## Running locally
1. Clone this repository.
2. Serve the folder with any static server (for example `npx serve .`) or open `index.html` in a browser.
3. Add your first assignment and check off a step.

## Deploying on AWS Amplify
1. Push this repository to GitHub.
2. In the Amplify console, choose **Host web app** → GitHub → this repository.
3. Build settings — use the settings that actually deployed this app in the Gen 3 console (the console ignores `amplify.yml`): leave the install step empty, set the build command to `true`, and set the output directory to `.` (the repository root). Do **not** use `npm install / npm run build / dist` — there is no `package.json`, so the default build fails.
4. Deploy, open the public URL, and verify: add an assignment, check off a step, refresh the page, and confirm the progress is still there. The `amplify.yml` in this repo records the intended no-build setup, but the console settings in step 3 are what actually deploys it.

## Cost to run
Designed for the AWS Amplify free tier — $0 during judging. Beyond free-tier limits, a lightweight app of this size typically costs a few dollars per month.

## License
Created for hackathon submission; all rights reserved by the author unless otherwise stated.
