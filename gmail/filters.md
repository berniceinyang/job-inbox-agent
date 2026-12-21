# Gmail filters (optional)

The agent labels new mail every time it runs but that's only twice a day. If you want mail labelled the second it lands, add native Gmail filters for the senders that are easy to recognise. The agent and the filters use the same labels, so they work side by side.

## How to add one

1. Paste a query into the Gmail search bar but don't press Enter.
2. Click the sliders icon at the right of the search bar.
3. Put the domain list in the **From** box (not "Has the words", which matches any email that merely mentions the domain).
4. Click **Create filter**, tick **Apply the label** and choose the label.
5. Tick **Also apply filter to matching conversations** to sort your old mail too.
6. Leave **Mark as read** unticked on anything job related, otherwise a reply can slip past you.

## Example filters

Swap these lists for the senders in your own inbox.

**Job Search / Job Alerts**
```
glassdoor.com OR jobalerts-noreply@linkedin.com OR remotive.com OR builtin.com OR hubstaff.com OR dailyremote.com OR djinni.co OR wellfound.com
```
Optional: tick **Skip the Inbox** to keep alerts out of your main view.

**Job Search / Applications**
```
greenhouse-mail.io OR hire.lever.co OR ashbyhq.com OR workablemail.com OR bamboohr.com OR recruitee-mail.com OR breezy.hr OR myworkday.com
```

**Bank & Transactions**
```
<your bank's domain> OR <your payment app's domain> OR <your savings app's domain>
```

**Shopping**
```
<shop domain> OR <delivery app domain> OR <another shop domain>
```
Optional: tick **Skip the Inbox**.

## Why there's no Interviews filter

I tried one that matched subjects containing words like "interview", "next steps" and "assessment". Within minutes it had labelled 149 threads and almost none were real invites: they were social network connection suggestions ("view your next steps"), Q&A digests and newsletters. A filter can only match words and job sites use interview-sounding words all the time.

So the Interviews label is left to the agent, which reads each thread before it decides. Fewer false alarms means that when the green label lights up, it's real.
