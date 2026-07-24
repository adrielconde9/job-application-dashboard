# Job Application Dashboard

A privacy-first, dependency-free dashboard for tracking job applications and the email events that move them through a hiring pipeline.

The public demo uses fictional companies and sample applications. It does not contain private email content, Gmail message IDs, recruiter details, or personal application history.

## Features

- List and board views
- Search and status filters
- Editable application statuses
- Application timelines
- Browser persistence with `localStorage`
- Responsive layout for desktop and mobile
- No framework, package manager, build step, or backend

## Run locally

Clone the repository and open `index.html` in a browser:

```bash
git clone https://github.com/adrielconde9/job-application-dashboard.git
cd job-application-dashboard
open index.html
```

On Windows, double-click `index.html`. On Linux, use your preferred browser or run `xdg-open index.html`.

## Customize the data

The sample applications are stored in the `jobs` array inside `index.html`. Each job follows this shape:

```js
{
  id: "unique-job-id",
  company: "Example Company",
  role: "Strategy Analyst",
  appliedDate: "2026-07-18",
  lastUpdate: "2026-07-18",
  status: "Applied",
  latestUpdate: "Application received and under review.",
  events: [
    {
      date: "2026-07-18",
      title: "Application received",
      message: "The recruiting team confirmed receipt."
    }
  ]
}
```

Supported statuses are:

- `Applied`
- `Action needed`
- `Interviewing`
- `Waiting`
- `Rejected`
- `Closed / withdrawn`
- `Offer`
- `Accepted`

Manual status changes are saved in the browser. Clear the site's local storage to restore the sample defaults.

## Gmail-assisted workflow

This project was designed to pair with a connected Gmail workflow:

1. Search the current year's mailbox for application confirmations and recruiting updates.
2. Read relevant messages or threads before classifying them.
3. Group messages by company and role.
4. Add application and reply events to the dashboard.
5. Recheck on a recurring schedule for interviews, assessments, offers, rejections, closures, and cancellations.

Reusable prompts are included in [`AUTOMATION_PROMPT.md`](AUTOMATION_PROMPT.md).

## Privacy

Do not commit a personal dashboard without reviewing it first. Real recruiting emails can reveal:

- Application history
- Gmail message IDs
- Recruiter names and contact information
- Interview dates
- Requisition IDs
- Hiring outcomes

Keep personal data in a private copy. Publish only fictional, anonymized, or explicitly approved information.

## Architecture

The dashboard is a single static HTML file:

- Semantic HTML for structure and accessibility
- CSS for responsive list and board layouts
- Vanilla JavaScript for filtering, view switching, timelines, and persistence
- `localStorage` for manual status overrides

## License

MIT
