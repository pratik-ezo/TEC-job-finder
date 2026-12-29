# Top Engineers Club - Engineering Job Finder

Private local dashboard that searches five Indian job portals through Apify and lists the link to each job posting. Needs Node.js 22 or newer and has no other dependencies.

## Portals and actors
| Portal | Apify actor | Age filter |
|---|---|---|
| Naukri.com | `blackfalcondata/naukri-jobs-feed` | 4 weeks |
| LinkedIn | `valig/linkedin-jobs-scraper` | 4 weeks |
| Indeed India | `valig/indeed-jobs-scraper` | 14 days (the widest it offers) |
| foundit | `khadinakbar/foundit-jobs-scraper` | 4 weeks |
| Apna | `getascraper/apna-co-scraper` | 4 weeks |

Search by keyword or skill, designation, experience, location and posting period (less than 4 weeks at most). Every field takes up to 4 values separated by commas, and any of them can match. If you enter several posting periods, the longest is used. You get up to 10 jobs per portal, shared between the designations and locations, with keyword matches first. Every posting date is checked again. Jobs that are too old, have no date, are marked expired by the portal or ask for a different experience are dropped, so a portal can return fewer than 10. Jobs that do not state their experience are kept and marked Not stated. Settings are at the top of `portals.mjs`.

## Set up
1. In Apify Console, open Settings > API & Integrations and copy your personal API token.
2. Copy `.env.example` to a new file named `.env` (skip this if `.env` exists). Open `.env` in Notepad, paste the token after `APIFY_TOKEN=` and save. Never share this file or commit it.
3. Double-click `start-dashboard.cmd` and open http://127.0.0.1:3030.

## Use
Fill in the search form (a keyword, a designation, or both) and click Search jobs. Open each posting, then approve or reject it. Download all jobs (CSV) gives every job not rejected; Approved CSV and Approved JSON give only approved jobs.

## Cost
Searches use your Apify credit. Each actor run is capped at US$0.05, and a search with several values starts several runs. A simple search costs about US$0.08; two designations in three cities cost about US$0.12. Check current prices and your plan in Apify Console.

## n8n
`start-n8n.cmd` starts n8n at http://127.0.0.1:5678. The workflow `workflows/collect-engineering-jobs.json` repeats the last search, then its second step removes duplicate jobs from the results (the dashboard's Search button does the same). A duplicate has the same link, or the same title and company with no conflict in city or experience. Approved, rejected and hand-added jobs are never removed. Its daily schedule is off; publishing it makes it spend Apify credit every day at 08:00 (Asia/Kolkata).

## Limits
- These are third-party scrapers and may break when a portal changes. The portals' own terms may restrict scraping and republishing; check before sharing listings with members.
- There is no login. Do not expose this dashboard to the internet.
- Data is stored in `data/store.json`. Run the tests with `npm test`.

## Job details
**View details** on a job shows job highlights, designation, role, department, role category, industry, experience, education, key skills, key responsibilities, knowledge requirements and the job description. The CSV and JSON downloads include them too. Portals publish different fields: Naukri has nearly all of them, and Apna gives no job description. Responsibilities, requirements and (outside Naukri) education are read from headings in the job text. "Not provided" means the field was not found. The code is in `details.mjs`.
