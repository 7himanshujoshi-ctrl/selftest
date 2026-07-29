# Reflection Booklet — Student Self-Check-In

A single-file, static web app. No build step, no backend, no database — it runs entirely in the student's browser.

## What it does
- Students enter their name, roll no., and class.
- They work through 4 areas (Family, Teachers & Academics, Social Confidence, Emotional Wellbeing), 35 statements total, each answered True / Partially true / Untrue.
- It auto-calculates a score per area and an overall score, with a plain-language (non-diagnostic) reflection note.
- Students can print/save the scorecard as a PDF, or download their raw answers as a `.csv`.

## Run it locally
Just open `index.html` in a browser. That's it.

## Deploy it (all free, zero-config)

**Vercel**
1. Create a new GitHub repo, add `index.html` to it.
2. Go to vercel.com → New Project → import the repo → Deploy. No build settings needed (it's static).

**Netlify**
1. Go to app.netlify.com/drop
2. Drag the `index.html` file (or the folder) into the browser window. You get a live URL instantly.

**GitHub Pages**
1. Push `index.html` to a repo.
2. Repo → Settings → Pages → Deploy from branch → `main` / root.

## Collecting responses across many students
Right now nothing is sent anywhere — each student downloads their own CSV. If you want a shared record (e.g. for your Social Media/PR team or a counsellor to review aggregated, anonymized trends), the simplest zero-cost add-on is:
- Point the CSV download at a Google Form (pre-filled or via Apps Script Web App) so submissions land in a shared Google Sheet, same pattern as your ShareITAIT stack (Drive + static frontend).
- Keep individual results private by default — treat this as sensitive personal data.

## Editing the statements
All content lives in the `AREAS` array near the top of the `<script>` tag in `index.html` — edit the `items` arrays directly, no other code needs to change.
