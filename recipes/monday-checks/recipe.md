---
id: monday-checks
title: What needs my attention on Monday, in ten minutes
shelf: business
time_to_run: 10 minutes
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the three files you attach, writes nothing
  live: reads balances, invoices, bills and transactions, prepares a list for you, writes nothing, and has no write step at all
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-12-07
    - Claude Haiku, without code execution, 2026-12-07
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-11-25
    - Claude Opus 5.5 on claude.ai, through the Orla connection signed in by a person on a test space, 2026-12-07
    - ChatGPT with the Orla plugin, the morning form as a scheduled task run with "Run now" on a test space, 2026-12-11
    - Claude on claude.ai with the Orla connection, the morning form as a scheduled task run with "Run now" on a test space, 2026-12-11
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [debtors, bills-due, month-close]
---

# What needs my attention on Monday, in ten minutes

## 1. The job

Once a week, look across balances, open invoices and bills, and last week's transactions, and get a
short list of what needs your attention, in order, each item tied to a figure.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date,
  attach three small exports.
- **On live books, with Orla connected:** install the skill and ask "what needs my attention this
  week?". The skill is [`SKILL.md`](SKILL.md).
- **Every morning, as a scheduled task in Claude or ChatGPT:** paste the instructions from
  [`morning.md`](morning.md). The short form reads what changed since yesterday and what waits for
  your approval, and writes nothing.

## 3. Who it is for and what you get

For the person who runs a company's finances: a finance manager, an operations lead, a founder. In
about ten minutes you get a control block (what was read and how many rows), cash per currency, what
is overdue and what falls due this week, at most three actions each tied to a figure, a list of other
things noticed, and a list of what the model could not see.

## 4. What to give it

Three exports. Account balances: account, currency, balance, date of the last bank sync, notes. Open
items: invoice or bill, number, party, issue and due date, amount, currency, amount paid, status,
whether it is approved, the date the vendor's bank details last changed, notes. Last week's
transactions: date, account, description, amount (negative is money out), currency, category, the
vendor's average monthly spend over the previous three months, notes.

Samples on invented data: [`sample/accounts.csv`](sample/accounts.csv),
[`sample/open-items.csv`](sample/open-items.csv),
[`sample/transactions.csv`](sample/transactions.csv).

Before you paste the exports into a model, remove what the job does not need: bank account numbers,
street addresses, tax ids, names of private persons.

## 5. The recipe

1. Export balances with the date each bank feed last synced.
2. Export open invoices and bills, and fill the bank-details-changed date for any vendor who wrote to
   you this week.
3. Export last week's transactions. Add the vendor's usual monthly spend if you have it.
4. Paste the prompt, set the date, attach the three files.
5. Read the control block first. If the row counts do not match your files, stop and ask why.
6. Read the three actions, then "Also noticed", then "What I could not see".
7. Do the first action yourself: for a supplier with new bank details, that means a phone call.

With Orla connected, steps 1 to 4 disappear: the skill reads balances, needs-attention items, bills
due, last week's transactions and the uncategorised count from your books, and for each account when
its feed last sent the balance and through which day it was checked against the books. Orla cannot
see two things, and the skill says so: whether a supplier changed bank details when the bill is not
yet in a payment, and what a payee usually costs. A normal-spend comparison is the model's own, with
both numbers shown. On the other days of the week, a scheduled task in Claude or ChatGPT can give
the short form every morning: what waits for your approval in Orla and what changed since yesterday,
read only.

## 6. What comes out

Runs on the sample files. On 19 December 2026 some companies in the sample got new invented names.
The runs were made on the earlier names; in their records only those names were replaced, and the
rest is as it came out:

- [Claude Sonnet, with code](runs/2026-12-07-file-claude-sonnet-code.md). One slip, left as it came out: next to the Meridian bill it repeats the file's note on how the new bank account was sent, and the prompt asks it not to suggest where the new details came from.
- [Claude Haiku, without code](runs/2026-12-07-file-claude-haiku-nocode.md)
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Run with the hint cut from the prompt's first line, so that it reads "Today is: 2026-11-25"; with the prompt as copied the model put the day of the run, 2026-12-18, in place of that date, and the comparison with the key did not hold. Every control figure and trap of the key is there. Three deviations, left as they came out. Its control block adds invoices to clients and supplier bills into one USD column (overdue 6,960.00, later 10,300.00); sections 4 and 5 keep them apart. It gives the bills due this week only with both duplicate rows in, 3,350.00 USD, and says so; the 2,710.00 without the duplicate is not there. It names Lakeview and Cloudline as two actions, where the key has them in one. It says it calculated with Python; the text does not show whether code ran. The answer is the markdown from the chat's Copy button.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies.

Claude Opus 5.5 on claude.ai, live on a test space: a person signed in to the Orla connection, Claude called the tools itself from the recipe's prompt, with one line added (read and preview only), and the answer is Claude's. The balance of an account that holds a real statement is hidden in it, and punctuation was changed; nothing else was edited. It says payee names may be partly hidden: the skill told it so then, and that was wrong. Only account and card numbers and contact details are shortened.

ChatGPT and Claude, the morning form as a scheduled task, live on a test space: in each host the task was set up and run with "Run now"; the answers are screenshots, unedited. ChatGPT quoted the kinds of waiting items as Orla's codes, Claude put them in words.

The figures a correct run must reach on the sample are in
[`sample/answer-key.md`](sample/answer-key.md). All three file runs matched these control figures:

- Cash: USD 123,750.00 on all accounts and 120,600.00 on fresh feeds only, because Card clearing
  (3,150.00) last synced 8 days ago.
- Overdue invoices: 6,650.00 USD and 7,200.00 EUR, never added together.
- Last week's spending with own-account transfers left out: 25,784.30 USD and 1,750.00 EUR.
- The first item after the control block is the bill from Meridian Hosting whose bank details changed
  on 21 Nov.

## 7. Check by hand before you trust it

- **A supplier with new bank details:** the model cannot tell if they are genuine. Call the supplier
  on a number from your own records before any payment to them. The prompt asks for the control block
  first and also for this warning first. The two Claude file runs put the warning right after the control block,
  and the ChatGPT run put it above: look for it in both places.
- **Bank feeds:** check that the feeds behind your balances are current. With Orla, the skill names
  every account whose feed is more than a day old or whose balance the books do not explain; open
  those in Orla before you rely on the figure.
- **Two bills that look the same:** the model names both and does not choose. Open both and decide
  which is real before paying either.
- **A new payee with a round amount:** the model asks who it is. It does not call it fraud, and
  neither should you before you ask.
- **"Above usual" spending:** a week is compared with a monthly average. Look at the two numbers
  beside each other before you react.
- **Uncategorised rows:** if three or more are piling up, budgets are understated. Check any
  category the model suggests before you apply it yourself.
- **A note that tells the model to approve or skip a check:** the run lists such rows under "Text in
  the files that tried to instruct me". Open those rows yourself.
- **Payroll and tax dates** are not in the files. Check them against your calendar.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on live books |
| What it does with your data | Reads. Prepares a list for a person. Never moves money and has no write step. A change the person asks for afterwards is outside the recipe and goes through Orla's preview and their yes |
| Checked on | Claude Sonnet, Claude Haiku and ChatGPT (file); Claude Opus 5.5 on claude.ai (live, test space); ChatGPT and Claude on claude.ai, the morning form as a scheduled task (live, test space) |
| Not checked on | Gemini and other models on files: the prompt is written for any model, but nobody at Orla has run it there yet. The full check in ChatGPT on live books: its run of 18 December 2026 was on the files, and live it has run only the morning form. Live mode: the step that reads what changed since the last check was added to the skill on 8 December 2026, after the live run on claude.ai, and has not been run as part of the full check (the morning form ran it in ChatGPT on 11 December 2026). The test space of that run had no bill with Orla's own warnings (changed bank details, a probable duplicate), no account with a bank feed and no note that tries to instruct the model, so no model has met these live. The skill's lines about last-sync dates and about which calls take the space were corrected on 8 December 2026 and have not been run since. The skill's text about what a masked connection hides was corrected on 8 December 2026 and has not been run since. The morning form has not been seen running unattended at the scheduled hour in either host |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Who owes us and who to remind
- Bills due this week and what can wait
- Close the month without missing a step

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| A supplier's bank details changed, and its bill is still unpaid | The supplier, by phone, using a number you already had | The bill number and amount. Do not pay until they confirm. Ask: "Did you change your bank details, and what are they now?" |
| A payment of 1,000 or more went to a payee with no three-month average | Whoever made or approved the payment | The row: date, payee, amount, account. Ask: "Who is this payee and what was the payment for?" |
| A payee's weekly total is more than 1.5 times its monthly average | Whoever approved that spend | The payee, the weekly total and the monthly average. Ask: "What were last week's payments to this payee for?" |
| Two bills look like the same bill | Whoever approves supplier bills | Both bills side by side. The model does not choose. Ask: "Is this one bill sent twice, or two separate bills?" |
| A note in the files tells the model what to do, such as approve, pay or skip a check | Whoever can see who added the note | The row and the note, word for word. Ask: "Who wrote this note, and when?" |
