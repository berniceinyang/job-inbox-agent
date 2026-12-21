# Job Inbox Agent

An AI agent that reads my Gmail twice a day, works out which emails actually matter to my job search, keeps my application tracker up to date and writes me a little morning newsletter about how the hunt is going. It drafts follow-ups and replies for me but it never sends a single email without my OK.

There's very little code here on purpose. The agent is a written set of instructions given to Claude, with access to Gmail and Google Sheets and a schedule that wakes it up. So this repo is really a case study: the problem, how the agent decides what to do, the rules it follows and the guardrails that keep it from doing anything I'd regret.

![Morning Brief, sample issue](docs/images/morning-brief.png)

---

## The problem

I was applying to 25+ remote marketing roles at once and my inbox was a mess. It had tens of thousands of threads and most of them were job alerts, bank notifications and shopping promos, so the emails that really counted (a recruiter replying, an assessment link, a rejection) were getting buried under everything else. I was also tracking every application by hand in a spreadsheet, which meant the sheet was always a few days behind my inbox.

I wanted three things:

1. An inbox where job replies stand out from the noise, colour coded so I can see them at a glance.
2. A tracker that updates itself from my email, so I always know where each application stands.
3. A gentle nudge each morning about what needs my attention today, like a follow-up that's due, without anything being sent behind my back.

## How it works

Every run goes through the same four stages: **read, classify, act, human check**.

```mermaid
flowchart LR
    A["⏰ Schedule<br/>8:44 AM and 7:44 PM"] --> B["📥 Read<br/>new Gmail threads<br/>since last run"]
    B --> C{"🧠 Classify"}
    C -->|"Alerts, bank,<br/>shopping"| D["🏷️ Label only"]
    C -->|"Received,<br/>rejection"| E["🏷️ Label +<br/>update tracker row"]
    C -->|"Interview,<br/>assessment"| F["⭐ Label, star +<br/>update tracker row"]
    C -->|"Not sure"| G["❓ Flag as unsure<br/>in the digest"]
    E --> H["📋 Pipeline<br/>moves cards between stages"]
    F --> H
    H --> I["🔎 Follow-up due soon?<br/>Find a verified contact"]
    I --> J["✍️ Draft follow-up<br/>in the Morning Brief"]
    F --> K["✍️ Draft reply<br/>to the invite"]
    J --> L{"🙋 Human check<br/>Do I approve?"}
    K --> L
    L -->|"Yes, in chat"| M["📤 Send at 9 AM<br/>recipient's time"]
    L -->|"No / edit"| J
    D --> N["📰 Morning Brief +<br/>digest + phone notification"]
    G --> N
    H --> N
```

**1. Read.** A scheduled task wakes the agent at 8:44 AM and 7:44 PM. It searches Gmail for anything that came in since the last run and skips threads it has already handled, so nothing gets logged twice. It also checks my sent folder, so it knows when I've followed up myself.

**2. Classify.** Each new thread gets one of eight types: Interview, Assessment, Rejection, Received, Job Alert, Bank, Shopping or Other. Easy senders are handled by pattern, since a job board digest is always an alert. Anything that could be an interview, a test or a rejection gets read in full, because the same applicant tracking system sends both "we got your application" and "we're not moving forward" from the same address. If the agent can't tell, it says "unsure" rather than guess. The full rules are in [`agent/classification-rules.md`](agent/classification-rules.md).

**3. Act.** The agent applies a colour-coded Gmail label, stars anything that needs me and then finds the matching row in my tracker by company and role. It only touches four columns (Status, Follow-up Date, Interview Date and Notes), so it can never overwrite my own notes or CV records. If an email doesn't match any application, it flags it instead of inventing a row. It also keeps a follow-up pipeline in sync: an application moves from Waiting to Follow-up due after seven days of silence, then to Follow-up sent once I've nudged them and to Interview or Closed when the reply comes in.

**4. Human check.** This is the step I'd never build without. For every interview invite or due follow-up, the agent writes a draft and puts it in my Morning Brief, where I can edit it right in the sheet. Nothing goes out until I approve the final text in chat. Once I do, it's scheduled for 9 AM in the recipient's time zone, so it lands at the top of their inbox at the start of their day.

### Labels

| Type | Gmail label | Colour | Tracker change |
|---|---|---|---|
| Interview | Job Search / Interviews | 🟢 green + star | Status "Interview", interview date, note, reply draft |
| Assessment | Job Search / Interviews | 🟢 green + star | Status "Assessment", follow-up date = deadline |
| Rejection | Job Search / Applications | 🔵 blue | Status "Rejected", follow-up cleared, card moved to Closed |
| Received | Job Search / Applications | 🔵 blue | Note "Confirmation received" |
| Job Alert | Job Search / Job Alerts | 🟣 purple | None |
| Bank | Bank & Transactions | 🟠 orange | None |
| Shopping | Shopping | 🩷 pink | None |
| Other | (none) | | None |

## The tracker

The agent writes into a Google Sheet with four tabs. A blank layout and made-up sample data are in [`tracker/`](tracker/).

- **Morning Brief:** the first tab, rewritten every morning as a short newsletter. It has an issue line, a chatty intro, live number tiles, three headline stories from my inbox, a to-do list with checkboxes, a "how are you feeling?" dropdown, three takeaways, a pep talk and a section for follow-up drafts waiting for my OK. The tone changes with the news, so it celebrates an interview and goes softer on a rejection.
- **Pipeline Board:** a kanban board in the style of a CRM deal pipeline, with seven stage lanes and a card for every application. The cards are formulas, so they move by themselves when a stage changes.
- **Application Tracker:** one row per application, the source of truth.
- **Follow-up Pipeline (hidden):** the data the board reads from, with a stage, next step date and verified contact for each application.

![Pipeline Board, sample data](docs/images/pipeline-board.png)

## Guardrails

I wanted an assistant I could trust with my inbox, so the rules about what it **can't** do matter as much as what it can.

- **It never sends without my approval.** It can write drafts but every email needs my explicit OK on the final wording in chat. If I edited the draft in the sheet, it sends exactly my edited text.
- **It never guesses a contact.** A recruiter's email is only used if it appears word for word on a public page (the job post, the company's team page, a public profile) or in a real email in my inbox. It never builds one from a pattern like firstname@company.com. Each contact is saved with the link where it was found and if there isn't one, the agent suggests the best real route instead, like replying in the application thread.
- **It never deletes, archives or marks anything as spam.** It labels mail and leaves it in the inbox, so nothing disappears if a rule is wrong.
- **It has narrow write access.** In the tracker it edits four named columns and nothing else and on the board it never writes at all, since the board is all formulas.
- **It doesn't make things up.** An email it can't match to an application is flagged, not added. A confusing email is marked "unsure". A wrong "Rejected" is worse than a missing one.
- **It doesn't double count.** Each run records which threads it processed and when, so a re-run or overlap won't log the same rejection twice.

## Results

It's early days, so these are first-week numbers and I'll keep updating them.

- On day one, about **8,100 old threads** were sorted into colour-coded labels (with a few Gmail filters doing the bulk sorting alongside the agent) and every application email from the previous two months (about 45 threads) was tagged.
- While setting up follow-ups, it caught **a closed role and a rejection** that had been sitting in job board notifications, so I didn't waste follow-ups on them.
- Confirmations for **six new applications** were logged to the tracker on the first evening run without me opening a single email.
- The tracker now updates itself twice a day and my mornings start with a one-page brief instead of scrolling through hundreds of alerts.

To fill in after a few weeks: emails processed per week, tracker updates made automatically, interview invites caught and time saved each week.

## What's in this repo

| Path | What it is |
|---|---|
| [`agent/prompt.md`](agent/prompt.md) | The full instructions the scheduled agent runs on every time it wakes up |
| [`agent/classification-rules.md`](agent/classification-rules.md) | How each email type is recognised, with examples and edge cases |
| [`agent/follow-up-rules.md`](agent/follow-up-rules.md) | Pipeline stages, how contacts are verified, drafting and sending rules |
| [`gmail/filters.md`](gmail/filters.md) | Optional Gmail filters for instant sorting and why I didn't use one for interviews |
| [`tracker/`](tracker/) | Tab-by-tab layout of the sheet, plus sample CSVs with made-up data |
| [`docs/images/`](docs/images/) | Mockups of the Morning Brief and Pipeline Board, with fictional companies |

## Build your own

You'll need Claude with the Gmail and Google Sheets connectors switched on and a way to run it on a schedule (I used a Claude Code scheduled task).

1. Create the labels in Gmail (or let the agent create them on its first run).
2. Make a copy of the tracker layout in [`tracker/`](tracker/) and paste in your applications.
3. Copy [`agent/prompt.md`](agent/prompt.md), replace the placeholders (`<YOUR_SHEET_ID>`, your time zone and your label names) and set it to run twice a day.
4. Read the first few digests closely and tune the sender lists in the classification rules for your own inbox.

## Lessons I learned along the way

- **Gmail filters can't read meaning.** My first try at an "Interviews" filter matched on words like "next steps" and LinkedIn uses that phrase in connection suggestions, so the label filled with junk within minutes. Filters are great for senders (job boards, banks, shops) but the agent has to read anything that might be good news.
- **The same sender can bring good and bad news.** Applicant tracking systems send confirmations and rejections from the same address, so the agent reads the whole thread before it decides.
- **Design for the person reading it.** The first version of the morning report was a grid of numbers. I swapped it for a newsletter with a fun tone because I actually want to open it every morning and that's the whole point.
- **Keep a human in the loop for anything outward facing.** It's the same pattern I'd use for lead routing or lifecycle automation in a CRM: an event comes in, it gets classified, a record gets updated and a person approves anything that reaches a customer.

## About me

I'm Bernice Inyang, a marketing operations and growth marketer who loves building systems like this one, from CRM journeys and lead routing to the reporting that shows whether any of it is working. You can see more of my work at [berniceinyang.netlify.app](https://berniceinyang.netlify.app).

All the companies, people and numbers in the screenshots and sample data are made up. My real inbox, tracker and contacts aren't in this repo.
