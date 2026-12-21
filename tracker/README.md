# Tracker layout

The agent works in one Google Sheet with four tabs, in this order. Everything in [`sample-data/`](sample-data/) is made up, so you can import it to see how the tabs fit together.

| Tab | Visible? | Who writes to it |
|---|---|---|
| Morning Brief | Yes, first tab | Agent rewrites the text every morning; formulas do the numbers |
| Pipeline Board | Yes | Nobody, it's all formulas |
| Application Tracker | Yes | Me (new rows), agent (four columns only) |
| Follow-up Pipeline | Hidden | Agent |

---

## 1. Morning Brief

A one-page newsletter that's waiting for me every morning. It's built from merged cells, so it reads top to bottom like an email.

| Section | Rows | Filled by |
|---|---|---|
| Colour stripe and "inbox" bar, masthead, issue line ("Issue #4 · Tuesday 22 December 2026 · your job hunt, served with coffee") | 1 to 4 | Agent (issue line) |
| "Good morning" and a chatty intro that's honest about the day's news | 6 to 7 | Agent |
| By the numbers: three tiles for sent, still in play and heard back | 9 to 13 | Formulas reading the tracker |
| Your last 14 days: sparkline plus last application, sent this week and follow-ups due | 15 to 16 | Formulas |
| The headlines: three stories, each with an emoji title and a short body | 18 to 27 | Agent |
| Your to-do list with checkboxes; ticking one crosses it out, fills the progress bar and changes the cheer line | 29 to 36 | Agent writes items and resets boxes; formulas do the rest |
| How are you feeling today? A mood dropdown that answers back | 38 to 40 | Me (dropdown), formula (reply) |
| Takeaways: three numbered tips, then a quote banner | 42 to 48 | Agent |
| Follow-ups waiting for your OK: one block per draft with an info line, SUBJECT and EMAIL | 50 onward | Agent writes, I edit, then approve in chat |
| Footer and closing stripe | last rows | Fixed |

The palette is rose `#c86f8f`, blush `#e89fb8`, coral `#e48b84`, gold `#d7a354`, sage `#7cb179` and teal `#5faea2` on a pale pink page `#faedf1`, with Playfair Display headings and Calibri body text.

![Morning Brief](../docs/images/morning-brief.png)

## 2. Pipeline Board

A kanban board in the style of a CRM deal pipeline (titled "Your Job Pipeline" in the sheet), with seven lanes:

`Waiting to hear back` · `Follow-up 1 due` · `Follow-up 1 sent` · `Follow-up 2 due` · `Follow-up 2 sent` · `Interview` · `Closed doors`

Each lane has its own colour (slate, gold, blue, orange, purple, green and grey), a count and a stack of white cards. A card shows the company, the role, the date applied and the next step. Every card is a `FILTER` formula reading the hidden Follow-up Pipeline tab, so when a stage changes there, the card jumps to the new lane by itself. Sheets doesn't do drag and drop, so to move a card by hand I just ask the agent ("move Quillmark to Interview").

A simplified version of one lane's formula:

```
=IFERROR(FILTER('Follow-up Pipeline'!C11:C50 & CHAR(10) & 'Follow-up Pipeline'!D11:D50,
                'Follow-up Pipeline'!F11:F50 = "Follow-up 1 due"), "")
```

![Pipeline Board](../docs/images/pipeline-board.png)

## 3. Application Tracker

The source of truth, one row per application. Header in row 3, data from row 4.

| Col | Field | Who edits |
|---|---|---|
| A | # | Me |
| B | Company | Me |
| C | Role | Me |
| D | Date Applied | Me |
| E | **Status** | Agent |
| F | Days Since | Formula |
| G | CV Version | Me |
| H | Cover Letter? | Me |
| I | **Follow-up Date** | Agent |
| J | **Interview Date** | Agent |
| K | **Notes** | Agent appends, never overwrites |

Sample: [`sample-data/application-tracker.csv`](sample-data/application-tracker.csv)

## 4. Follow-up Pipeline (hidden)

The data behind the board. Active applications sit in rows 11 to 35 and closed ones in a "Closed doors" block in rows 39 to 50.

| Col | Field |
|---|---|
| B | # (matches the tracker) |
| C | Company |
| D | Role |
| E | Applied |
| F | Stage (one of the seven exact values above, as a dropdown chip) |
| G | Next step date (closed-on date for closed doors) |
| H | Contact and the link where it was found |
| I | Notes |

Sample: [`sample-data/follow-up-pipeline.csv`](sample-data/follow-up-pipeline.csv)
