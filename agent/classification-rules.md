# Classification rules

Every new email thread gets exactly one type. The agent works through the list in order, so a thread that could be two things (an ATS email that's also a rejection) lands on the more important one.

## The rule of thumb

**Senders decide the easy cases. Content decides anything that could change an application.**

A job board digest is always a Job Alert and a bank receipt is always Bank, so those are sorted by who sent them. But an applicant tracking system like Greenhouse, Lever, Ashby or Workable sends "thanks for applying", "we'd love to chat" and "we've decided to move forward with other candidates" from the same kind of address. So anything that might be an interview, assessment or rejection is read in full before the agent decides.

## Types

| # | Type | What it looks like | Signals | Label |
|---|---|---|---|---|
| 1 | **Interview** | A real person wants to talk | Scheduling link (Calendly, Cal.com, ATS scheduler), "would you be available", a recruiter or hiring manager writing personally, an offer | Job Search / Interviews 🟢 + star |
| 2 | **Assessment** | A task stands between me and the next round | Take-home task, skills test, one-way video interview, questionnaire with a deadline | Job Search / Interviews 🟢 + star |
| 3 | **Rejection** | The door has closed | "not moving forward", "other candidates", "position has been filled", "decided to pursue", a job board saying the role was closed | Job Search / Applications 🔵 |
| 4 | **Received** | An automated confirmation | "we received your application", "your application was sent", no person and no next step | Job Search / Applications 🔵 |
| 5 | **Job Alert** | Roles I might want to apply to | Job boards, saved-search digests, "new jobs for you" | Job Search / Job Alerts 🟣 |
| 6 | **Bank** | Money moving | Debit/credit alerts, receipts, payment confirmations, statements | Bank & Transactions 🟠 |
| 7 | **Shopping** | Shops and deliveries | Promos, order and delivery updates | Shopping 🩷 |
| 8 | **Other** | Everything else | | none |

## Edge cases I hit

- **"Next steps" is not an interview.** Social networks use phrases like "view your next steps" in connection suggestions. That's why there's no word-based Gmail filter for interviews: the agent reads these.
- **One sender, two kinds of mail.** Some job sites send both real application updates and job spam from the same address. Classify by what the email says, not who sent it.
- **A human acknowledgement isn't an interview.** A recruiter writing "thanks, we'll be in touch" is personal but there's no invite and no next step, so it's Received with a note, not Interview.
- **Rejections through a job board.** Some rejections only arrive as a job board notification ("Your update from <company>", "this job was closed"). These count as Rejection and close the application.
- **Not sure?** The agent writes "unsure" in the digest with the thread link and leaves the tracker alone. A wrong "Rejected" is worse than a missing one.

## What happens next

| Type | Tracker (Application Tracker tab) | Pipeline |
|---|---|---|
| Interview | Status "Interview", Interview Date, one-line note | Card moves to Interview, reply draft written |
| Assessment | Status "Assessment", Follow-up Date = deadline, note | Card moves to Interview |
| Rejection | Status "Rejected", Follow-up Date cleared, dated note with source | Card moves to Closed doors |
| Received | Note "Confirmation received <date>" (once) | No change |
| No matching row | Nothing added | Listed as "not in tracker" in the digest |
