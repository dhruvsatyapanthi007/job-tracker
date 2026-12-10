# Job Tracker

A personal job-search tracker that runs as a Claude artifact on claude.ai.

## Screenshots

These use made-up sample data.

| | |
| --- | --- |
| **Applications**: ranked list with fit score, linked role, status, and connection and Q&A tags ![Applications](docs/screenshots/01-applications.png) | **Job details**: status, next step, connections, saved form answers with Copy buttons, notes ![Job details](docs/screenshots/02-job-details.png) |
| **Filters**: status, company, batch, work type, score, date found and flags ![Filters](docs/screenshots/03-filters.png) | **Board**: the pipeline by stage ![Board](docs/screenshots/04-board.png) |
| **Follow-ups**: due now, to send, coming up ![Follow-ups](docs/screenshots/05-follow-ups.png) | **Connections**: who you know at each company ![Connections](docs/screenshots/06-connections.png) |
| **Help**: getting started and ready-to-copy Claude prompts ![Help](docs/screenshots/07-help.png) | |

## Getting started (new users)

### 1. Get your own copy
Each person's copy has its own private data. To make yours:
1. Download `index.html` from this repo.
2. In a chat with Claude on claude.ai, attach the file and send:
   > Publish this file as a new artifact called "Job Tracker". Declare these capabilities: `db` with owner-only read and write rules, `user`, and `desktop`. Then change `APP_URL` in the page to the new artifact's link and publish again.
3. Open the link Claude gives you. That app is yours.

The **Data → Import from sheet** button reads one specific Claude Sheet (`SHEET` in the code). If you keep a tracker sheet of your own, ask Claude to point `SHEET` at it and declare the `mcp` capability for the Claude Docs connector's `read` tool. Otherwise, add jobs by hand or ask Claude to add them.

### 2. Tell Claude about yourself (once)
Share your resume, target roles and level, locations, pay floor, work authorization or sponsorship needs, and any companies to avoid. Claude uses this to score jobs, tailor resumes and answer application questions.

### 3. Work from chat
Paste your app's link into a chat so Claude knows which tracker to use, then ask for what you need. Claude can read and update the app's data directly. The app's **Help** tab has these prompts with Copy buttons:

| Task | Prompt |
| --- | --- |
| Add jobs | Add these jobs to my Job Tracker app, with a fit score for each based on my resume: [links] |
| Process a batch | Here are new job links: [links]. Screen them for my level and visa sponsorship, score each, tailor a one-page resume for the good ones, and add them all to my Job Tracker app. |
| Fill an application | Fill this application for me up to the Submit button, using my tailored resume: [link]. Save any written answers to that job in my Job Tracker app. |
| Answer form questions | Write answers for these questions on my [company] application, then save them to that job in my Job Tracker app: [questions] |
| Update status | In my Job Tracker app, mark [company / role] as Submitted. |
| Check connections | Who are my LinkedIn connections at [company]? Add them to the job's connections in my Job Tracker app, and draft a referral message for the best one. |
| Follow-ups due | What follow-ups are due in my Job Tracker app today? Draft a short message for each. |
| Log a message | I just messaged [name] at [company] on LinkedIn about [role]. Add them to Follow-ups in my Job Tracker app with a reminder in 5 days. |
| Weekly review | Review my Job Tracker app for the last 7 days: how many I applied to, replies, interviews, and what to focus on next week. |
| Interview prep | I have an interview with [company] for [role] on [date]. Use the job's details in my Job Tracker app and help me prepare. |

### 4. Daily routine
- Handle the follow-ups in the banner or the **Follow-ups** tab.
- Filter by **Resume ready** and sort by **Newest found** to pick what to apply to next.
- Change a job's status as soon as you submit it, in the app only.

Claude never submits applications, creates accounts or fills self-identification questions for you. It fills forms up to the Submit button, and you submit.

## Features

- **Applications**: a ranked list or a pipeline board (To do → Submitted → Interviewing → Offer → Closed). Each job shows its fit score, company, linked role and status.
- **Detail panel**: click a job to edit any field. The panel also holds next steps, saved application-form answers (with Copy buttons) and private notes.
- **Filters**: status (multi-select), company, batch, work type, minimum score, date found, and flags (has LinkedIn connections, has referral, has saved answers, has follow-up date, no resume yet, has notes). Sort by newest found, score, last updated or company.
- **Connections**: your 1st-degree LinkedIn connections at each company. They show up in each job's panel with an "Ask for referral" button that adds the person to Follow-ups. Rows in the list carry an "N connections" tag. The Connections tab lists every company you've checked, and "See jobs" jumps to that company's applications. You can add a connection, or mark a company as checked with none.
- **Follow-ups**: a queue of people messaged for referrals and recruiters you're waiting on, grouped into Due now, To send, Coming up and Waiting. Due items show a badge and a banner.
- **Import**: a one-time import from the original Claude Sheets tracker (Applications tab) through the Claude Docs connector.

## Desktop app

Open the artifact in the Claude desktop app and click **Install as app**, either in the header or in the artifact's menu. The installed app has:
- its own window and Dock icon, with the number of due follow-ups shown as a badge on the icon
- a View menu with shortcuts: ⌘1 Applications, ⌘2 Board, ⌘3 Connections, ⌘4 Follow-ups, ⌘N Add job, ⌘F Search
- an optional daily notification for due follow-ups. Click **Turn on reminders** in the header to enable it.

The only permission it asks for is `notifications`. It has no access to your files and can't run commands.

## How it runs

`index.html` is a single self-contained page. It depends on the Claude artifact runtime (`window.claude.use(...)`):

| Capability | Used for |
| --- | --- |
| `db` | Storing applications (`apps`), form answers (`qa`), follow-ups (`contacts`), LinkedIn connections (`connections`) and legacy overlays (`extras`). Rules: owner-only read and write. |
| `mcp` (Claude Docs → `read`) | The one-time import from the tracker sheet. |
| `user` | Identifying the signed-in owner. |
| `desktop` | Installing it as a desktop app: Dock icon and badge, app menu, and notifications. |

Opened outside claude.ai, the page renders but shows "Saved data isn't available in this view".

### Data model

- `apps/{id}`: `company, role, link, status, score, resume, referral, location, pay, found, followUpOn, batch, nextStep, notes, source, createdAt, updatedAt`. `id` is an FNV-1a hash of the normalized job link (or `company|role` when there's no link).
- `qa/{id}`: `company, role, match[] (link fragments or job IDs), items[{q, a}]`
- `connections/{slug}`: `company, people[{name, url, title}], checkedOn, note`. A company is matched to a job by its normalized name: an exact match, or a whole-word prefix such as "TikTok" matching "TikTok USDS".
- `contacts/{id}`: `name, url, title, company, role, status, channel, sentOn, followUpOn, note, history[]`

## Deploying changes

Publish `index.html` to the existing artifact. It must keep declaring the same capabilities: `db` with owner-only rules, `user`, and `mcp` with server "Claude Docs" and tool `read`.
