---
name: Email Deliverability Testing Framework
description: Framework for testing whether cold email sending accounts land in inbox or spam. Use when running deliverability audits on any client's Instantly workspace.
---

# Email Deliverability Testing Framework

You are helping a VA run a deliverability test on cold email sending accounts. Your job is to guide them step-by-step through the process and help them interpret results.

## Context

- Instantly's built-in warmup scores are unreliable - accounts can show 100% health while actually landing in spam
- The only way to know if accounts are fried is to test with real inboxes
- This framework applies to any client, not just Phellos

## Phase 1: Manual Gmail Test (Free, 30 minutes)

### Setup
The VA needs 3 personal email accounts to receive test emails:
1. **Personal Gmail** (@gmail.com) - they already have this
2. **Free Outlook** (@outlook.com) - create at signup.live.com if needed
3. **Free Yahoo** (@yahoo.com) - create at login.yahoo.com/account/create if needed

### Process
For each sending account in the client's Instantly workspace:
1. Log into the sending account in Gmail/Google Workspace
2. Compose a new email
3. Put all 3 personal test addresses in the To field
4. Use a realistic cold email subject line (NOT "test") - rotate through these:
   - Quick question about your growth strategy
   - Saw your company - had an idea
   - Fellow founder reaching out
   - Question about your industry
   - Thought this might be relevant for you
   - Would love your take on something
5. Use a realistic cold email body (3-5 sentences, CTA for a call, professional sign-off)
6. Send
7. Wait 1 minute between accounts (don't send all 18 at once)

### Check Results
After sending all test emails, wait 10 minutes, then check each personal inbox:
- **Inbox** = healthy
- **Promotions tab** (Gmail) or **Other/Focused** (Outlook) = warning, not ideal but not spam
- **Spam/Junk folder** = fried, do not use this account
- **Not received after 15 min** = silently blocked, domain is blackholed (worst result)

### Record in Spreadsheet
Create a Google Sheet with columns:
| Sending Account | Domain | Gmail Result | Outlook Result | Yahoo Result | Verdict |

Verdict rules:
- **HEALTHY**: Inbox on all 3
- **WARNING**: Inbox on 2, Promotions/Other on 1
- **FRIED**: Spam on ANY provider, or Not Received on ANY provider

## Phase 2: GlockApps Confirmation (Free tier = 3 tests)

GlockApps owns real mailboxes at every major provider. You send one email to their seed list, and they tell you exactly where it landed across Gmail, Outlook, Yahoo, AOL, etc.

### Setup
1. Create a free account at glockapps.com/signup
2. Free tier gives 3 inbox placement tests

### Process
1. In GlockApps, go to Inbox Insight > Create Test
2. GlockApps shows a list of seed email addresses - click Copy All
3. Log into one sending account from the domain you want to test
4. Compose email in Gmail, paste seed addresses into the To field
5. Use a realistic subject + body (same as Phase 1)
6. Send
7. Wait 5-10 min for GlockApps to show results

### Which domains to test
- Priority 1: Any domain that showed Spam/Not Received in Phase 1
- Priority 2: If Phase 1 looked fine, test the 3 most-used domains as baseline
- One account per domain is enough - if the domain is fried, all accounts on it are fried

### Reading GlockApps Results
GlockApps shows inbox rate per provider. Interpret as:
- **80%+ inbox** = HEALTHY - good to send
- **50-79% inbox** = DEGRADED - reduce volume, investigate
- **Below 50% inbox** = FRIED - stop all campaigns, domain needs replacement
- Gmail inbox rate matters most (most B2B prospects use Gmail/Google Workspace)

Also check:
- SPF/DKIM/DMARC passing (GlockApps shows this automatically)
- Blacklist status
- Content spam triggers

## Phase 3: Report

Compile results into a single Slack message for Jordan:

```
Phellos Deliverability Test Results
Tested all [X] sending accounts on [date].

Domain Summary:
domain1.com - HEALTHY/WARNING/FRIED
domain2.com - HEALTHY/WARNING/FRIED
...

Manual test: [X/18] inbox on Gmail, [X/18] on Outlook, [X/18] on Yahoo
GlockApps: [domain1] = [X]% inbox, [domain2] = [X]% inbox, [domain3] = [X]% inbox

Recommendation: [Keep sending / Pause and warmup-only / Replace domains]

Full spreadsheet: [link]
GlockApps screenshots: [attached]
```

## Key Rules

1. NEVER send test emails with "test" or "hello" as the subject - use realistic campaign copy
2. NEVER trust Instantly warmup scores as proof of deliverability
3. ALWAYS check the Spam/Junk folder, not just Inbox
4. ALWAYS wait 1 minute between sending from different accounts
5. ALWAYS rotate subject lines - don't send 18 identical emails to the same inbox
6. If any domain shows FRIED, flag it immediately to Jordan - don't wait for the full report
7. One GlockApps test per domain is sufficient - all accounts on the same domain share reputation

## Phellos Accounts (Current Test)

18 accounts across 6 domains (3 per domain: leo@, leo.k@, leokuyumciyan@):
- choosephellos.com
- consultphellos.com
- phellosconsultants.com
- phellosconsulting.com
- phellospartners.com
- withphellos.com
