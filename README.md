# StartSmart

A personal academic productivity workspace built to help reduce procrastination through early planning, task breakdown, focus sessions, and measurable habits.

## Features
- Assignment tracker with courses, due dates, estimated workload, and progress status
- Task breakdown for turning assignments into smaller actions
- Pomodoro focus timer with logged sessions
- Progress metrics for early starts, on-time completion, and focus time
- Email reminder preference settings

## Stack
- HTML, CSS, JavaScript
- Cloudflare Worker for API routes
- Cloudflare D1 (SQLite) for assignments, tasks, sessions, and preferences
- Cloudflare Workers Static Assets for frontend hosting

## Local development
1. Install Node.js and npm.
2. Run `npm install`.
3. Run `npx wrangler dev`.
4. Open the local URL printed by Wrangler.

## Deploy
Run `npx wrangler deploy` after authenticating Wrangler with your Cloudflare account. The D1 binding and static asset binding are configured in `wrangler.toml`.

## Email reminders
The app saves reminder preferences, but automatic email delivery is not activated until a transactional email provider is configured. Add provider credentials as Cloudflare Worker secrets; do not put credentials in frontend JavaScript or commit them to GitHub. A scheduled Worker job can then query due assignments and send reminders while recording sent-reminder IDs to prevent duplicates. The current release intentionally does not pretend that an email was sent when no provider is configured.

## Privacy and project notes
This is a single-workspace prototype for a class project, not a multi-user production SaaS application. Data is stored in the connected D1 database. Avoid storing sensitive course or personal information beyond what is needed for assignment planning.
