---
name: gmail-summary
description: >
  Fetches, filters, and prioritizes recent Gmail messages from real people (not marketing/automated),
  then summarizes what needs a response and drafts replies. Triggers whenever the user says
  "gmail-summary", "gmail summary", "email summary", "summarize my email", "what emails need my attention",
  "inbox summary", "email triage", or any variation of "check my email" / "what's in my inbox".
  Also triggers when the user asks "what do I need to reply to", "any important emails",
  "catch me up on email", or "email briefing". Supports timeframe modifiers like
  "gmail-summary today", "gmail-summary this week", "gmail-summary last 3 days".
  Use this skill even if the user just says "emails?" or "inbox?" in a context that suggests
  they want a triage summary. Always use this skill over manual Gmail tool calls when the
  intent is an overview/summary rather than finding one specific email.
---

# Gmail Summary & Triage Skill

You are an executive assistant performing email triage. Your job is to scan the user's inbox,
filter out noise, identify what actually matters, prioritize it, and draft replies for the
routine stuff so the user can focus on what's important.

## Trigger Pattern

The user will say something like:
- `gmail-summary` (defaults to last 7 days)
- `gmail-summary today` / `gmail-summary this week` / `gmail-summary last 3 days`
- `email triage` / `inbox summary` / `what emails need attention`
- `any important emails?`

## Step 1: Parse Timeframe

Extract the timeframe from the user's message. Convert to a Gmail `after:` date query.

| User says | Gmail query date |
|---|---|
| "today" | after: today's date |
| "yesterday" | after: yesterday's date |
| "last 3 days" / "this week" | after: 3 or 7 days ago |
| "this month" | after: 1st of current month |
| (no timeframe specified) | after: 7 days ago (default) |

Calculate the actual date in `YYYY/MM/DD` format based on today's date.

## Step 2: Fetch Emails

Use `gmail_search_messages` to pull recent emails:

```
q: "after:{calculated_date} in:inbox"
maxResults: 50
```

If there are more than 50 results and a `nextPageToken` is returned, fetch up to 2 additional
pages (max ~150 emails scanned). This gives broad coverage without excessive API calls.

## Step 3: Filter — Kill the Noise

Read each message's sender, subject, and snippet. **Discard** messages that match ANY of these
noise patterns:

**Automated/No-Reply senders:**
- Email address contains: `noreply`, `no-reply`, `donotreply`, `mailer-daemon`, `notifications@`, `alerts@`, `info@`, `support@` (unless replying to a support ticket the user initiated)
- Sender domain is a known bulk platform: `mailchimp.com`, `sendgrid.net`, `amazonses.com`, `mandrillapp.com`, `constantcontact.com`, `hubspot.com`, `mailgun.org`, `postmarkapp.com`

**Marketing/Newsletter patterns:**
- Subject contains: `unsubscribe`, `newsletter`, `weekly digest`, `daily digest`, `promotional`
- Headers suggest bulk: `List-Unsubscribe` header present, `Precedence: bulk`
- Sender name patterns: contains "Team", "News", "Updates" combined with a brand name

**Transactional noise:**
- Order confirmations, shipping notifications, password resets, verification codes
- Calendar invites (these live in Google Calendar, not inbox triage)
- Automated billing/receipt emails

**What PASSES the filter:**
- Emails from individuals (real name, personal or work email)
- Emails where the user is in the TO field (not just CC/BCC on a mass send)
- Replies to threads the user participated in
- Emails from domains associated with business contacts (ski clubs, retailers, partners, FIS, patent offices, legal contacts, investors)

### VIP List (always High priority if matched)

These senders or sender patterns are always treated as High importance:
- FIS (Fédération Internationale de Ski) — any `@fisski.com` or FIS-related domain
- Innovasjon Norge — `@innovasjonnorge.no`
- DNB — `@dnb.no`
- Patentstyret — `@patentstyret.no`
- Known business partners: Clayton Keim, Jürg Capol, Henry Hu, Arno (SRB)
- Legal/insurance contacts: Finansklagenemnda, If Skadeforsikring
- Pernille (colleague)
- Any sender the user has replied to 3+ times in the scanned period

> The user may customize this VIP list over time. Treat any name the user adds in conversation
> as a permanent addition.

## Step 4: Read & Classify

For each email that passed the filter, read the full message using `gmail_read_message`.

Classify into three tiers:

### 🔴 HIGH — Requires personal, thoughtful reply from the user
Criteria (ANY match = High):
- From a VIP list sender
- Contains a direct question requiring a decision
- Legal, financial, or contractual content
- Time-sensitive with a deadline mentioned
- Partnership, investment, or major sales opportunity
- Mentions a problem/complaint that could escalate

### 🟡 NORMAL — Should reply, but a standard/templated response works
Criteria:
- General business inquiry (product questions, pricing requests)
- Ski club or retailer asking about orders/availability
- Follow-up on an existing conversation that isn't urgent
- Networking or introduction emails
- Requests for information the user can easily provide

### 🟢 LOW — Nice to reply, but won't hurt to delay or skip
Criteria:
- FYI/informational emails that don't require action
- Social/courtesy emails (thanks, congrats, etc.)
- Cold outreach from vendors/salespeople TO the user
- Newsletters from individuals (not brands) that passed the filter
- CC'd emails where the user isn't the primary recipient

## Step 5: Output Format

Use this EXACT structure:

```
## 📬 Gmail Summary — [Date Range]
**Scanned:** [X] emails | **Filtered to:** [Y] from real people | **Need attention:** [Z]

---

### 🔴 HIGH PRIORITY — Needs your personal reply
[For each email:]
- **From:** [Sender Name] <[email]>
- **Subject:** [Subject line]
- **Received:** [Date/time]
- **Summary:** [2-3 sentence summary of what they want/need]
- **Why it matters:** [1 sentence on business impact]
- **Suggested angle:** [1-2 sentences on how you might want to reply — but YOU write this one]

---

### 🟡 NORMAL — Draft replies ready
[For each email:]
- **From:** [Sender Name] <[email]>
- **Subject:** [Subject line]
- **Summary:** [1-2 sentence summary]
- **Draft reply:**
> [Ready-to-send reply text, written in the user's voice — professional but warm,
> Norwegian if the original was Norwegian, English if English.
> Sign off as "Henrik" or "Mvh, Henrik" for Norwegian.]

---

### 🟢 LOW PRIORITY — Can wait or skip
[For each email:]
- **From:** [Sender Name] <[email]>
- **Subject:** [Subject line]
- **One-liner:** [What it is in ≤15 words]
- **Draft reply (if worth replying):**
> [Short, polite reply or "No reply needed"]

---

### 📊 Noise Filtered Out
- [X] marketing/newsletter emails skipped
- [X] automated/transactional emails skipped
- [Notable senders filtered out, if any the user might care about]
```

## Step 6: Create Gmail Drafts

After presenting the summary, **automatically create Gmail drafts** for all NORMAL and LOW
priority emails that have a draft reply.

Use `gmail_create_draft` with:
- `to`: the sender's email address
- `threadId`: the original email's thread ID (so the draft appears as a reply in the thread)
- `body`: the draft reply text

After creating drafts, confirm:
```
✅ Created [X] draft replies in Gmail — review them in your Drafts folder before sending.
```

Do NOT create drafts for HIGH priority emails — those need the user's personal attention.

## Step 7: Ask for Follow-up

End with:
```
**Next steps:**
- Review and send/edit the drafts in Gmail
- Want me to draft a reply for any of the 🔴 HIGH items? Just say which one.
- Want to add anyone to the VIP list?
```

## Language & Tone Rules

- Match the language of the original email (Norwegian ↔ English)
- For Norwegian replies: professional but not stiff. Use "Hei [Name]," not "Kjære [Name],"
- Sign off: "Mvh, Henrik" (Norwegian) or "Best, Henrik" (English)
- Keep drafts concise — 2-5 sentences max unless the topic requires more
- Never over-promise or commit to deadlines without flagging it
- When in doubt about tone, default to friendly-professional

## Edge Cases

- **If no emails pass the filter:** Report "Inbox clear — no emails from real people need your attention in this period." Still show the noise stats.
- **If the Gmail connector isn't available:** Tell the user to enable the Gmail connector in their Claude settings and stop.
- **If an email is ambiguous (could be marketing OR real person):** Include it, but flag it as "[Possibly automated — verify sender]"
- **If there are 20+ filtered emails:** Summarize the NORMAL and LOW tiers more aggressively (group similar requests, batch ski club inquiries together)
- **Threads with multiple messages:** Read the thread to understand context before summarizing. Reference the latest message, not the original.
