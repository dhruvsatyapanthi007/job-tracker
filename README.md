# Job Tracker

A personal job-search tracker that runs as a Claude artifact on claude.ai.

## Features

- **Applications**: a ranked list or a pipeline board (To do → Submitted → Interviewing → Offer → Closed). Each job shows its fit score, company, linked role and status.
- **Detail panel**: click a job to edit any field. The panel also holds next steps, saved application-form answers (with Copy buttons) and private notes.
- **Filters**: status (multi-select), company, batch, work type, minimum score, date found, and flags (has referral, has saved answers, has follow-up date, no resume yet, has notes). Sort by newest found, score, last updated or company.
- **Follow-ups**: a queue of people messaged for referrals and recruiters you're waiting on, grouped into Due now, To send, Coming up and Waiting. Due items show a badge and a banner.
- **Import**: a one-time import from the original Claude Sheets tracker (Applications tab) through the Claude Docs connector.

## How it runs

`index.html` is a single self-contained page. It depends on the Claude artifact runtime (`window.claude.use(...)`):

| Capability | Used for |
| --- | --- |
| `db` | Storing applications (`apps`), form answers (`qa`), follow-ups (`contacts`) and legacy overlays (`extras`). Rules: owner-only read and write. |
| `mcp` (Claude Docs → `read`) | The one-time import from the tracker sheet. |
| `user` | Identifying the signed-in owner. |

Opened outside claude.ai, the page renders but shows "Saved data isn't available in this view".

### Data model

- `apps/{id}`: `company, role, link, status, score, resume, referral, location, pay, found, followUpOn, batch, nextStep, notes, source, createdAt, updatedAt`. `id` is an FNV-1a hash of the normalized job link (or `company|role` when there's no link).
- `qa/{id}`: `company, role, match[] (link fragments or job IDs), items[{q, a}]`
- `contacts/{id}`: `name, url, title, company, role, status, channel, sentOn, followUpOn, note, history[]`

## Deploying changes

Publish `index.html` to the existing artifact. It must keep declaring the same capabilities: `db` with owner-only rules, `user`, and `mcp` with server "Claude Docs" and tool `read`.
