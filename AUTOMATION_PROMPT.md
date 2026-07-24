# Gmail Automation Prompts

These prompts are designed for an assistant with connected Gmail access and a recurring-task capability. Adjust dates, paths, and cadence for your environment.

## Initial mailbox scan

```text
Scan my Gmail messages from the start of the current year through today for evidence of jobs I applied to.

Use multiple searches to find application confirmations, recruiter outreach, assessments, interview invitations, offers, rejections, role closures, withdrawals, and interview cancellations or reschedules. Include sent messages when they reveal an application or hiring step.

Read the relevant message or thread before classifying it. Group messages by company and role, deduplicate automated notifications, and preserve the event timeline.

Exclude newsletters, generic job alerts, career marketing, school applications, and emails that merely advertise a position.

Create a dashboard with company, role, application date when known, latest update, status, and a chronological event timeline. Mark missing role names or application dates as unknown instead of guessing.

Do not send, archive, delete, mark read, or label any email.
```

## Recurring monitor

```text
Check Gmail for new messages related to the job applications already tracked in this dashboard.

Search since the last successful scan with a short overlap window. Identify new applications, recruiter next steps, assessments, interview invitations, offers, rejections, withdrawals, role closures, and interview cancellations or reschedules.

Read the relevant message or thread before classifying it. Add new applications or timeline events and update the latest update and status. Preserve manual status overrides unless a new email provides a definitive outcome.

Exclude newsletters, generic job alerts, career marketing, and school applications. Do not send, archive, delete, mark read, or label any email.

If relevant new mail is found, summarize the changes. If nothing changed, report that no new job-application replies were found.
```

## Suggested schedule

Run the recurring monitor on weekdays at:

- 9:00 AM
- 12:00 PM
- 5:00 PM

Use the job seeker's local time zone.
