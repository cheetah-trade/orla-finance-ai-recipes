---
id: month-close
title: Close the month without missing a step
shelf: business
time_to_run: 20 minutes
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the three files you attach, writes nothing
  live: reads the month's status, transactions, bills and reports, prepares drafts for a person, writes nothing, and has no write step at all
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-12-07
    - Claude Haiku, without code execution, 2026-12-07
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-11-25
    - Claude Opus 5.5 on claude.ai, through the Orla connection signed in by a person on a test space, 2026-12-07
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [sort-uncategorized, statement-import, investor-update]
---

# Close the month without missing a step

## 1. The job

Before you close a month, find out what is still open: which checks pass, which fail, which cannot
be checked from the data, and what accruals and deferrals a person should consider.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date and
  the month, attach three exports.
- **On live books, with Orla connected:** install the skill and ask "what is left before we close
  October?". The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the person who closes the books: a bookkeeper, a finance manager, an accountant on their own
company. In about twenty minutes you get a control block, a checklist with PASS, FAIL, FLAG or COULD
NOT CHECK for each check, draft accruals and deferrals written in words for a person to post, a
variance review against the month before, and a list of what the files could not show.

## 4. What to give it

Three exports for the month. Bank transactions: transaction id, date, account, payee, description,
amount, currency, category, reconciled (yes or no), note. Bills: bill number, vendor, bill date,
service start and end, amount, currency, date entered, month posted, status, note. A ledger summary:
account, type, currency, activity for the last three months, closing balance of the month before,
opening balance of this month, closing balance, and the statement balance.

Samples on invented data: [`sample/october_transactions.csv`](sample/october_transactions.csv),
[`sample/bills.csv`](sample/bills.csv), [`sample/ledger_summary.csv`](sample/ledger_summary.csv).

Before you paste the exports into a model, remove what the job does not need: bank account numbers,
street addresses, tax ids, names of private persons.

## 5. The recipe

1. Export the month's bank transactions, with the reconciled flag.
2. Export the bills list, with the service period of each bill where you know it.
3. Export a ledger summary: profit and loss by month and the balance accounts.
4. Paste the prompt, set today's date and the month, attach the three files.
5. Read the control block, then the checklist from the top. FAIL lines first.
6. Read the accrual and deferral drafts. Each is a sentence for a person: what is debited, what is
   credited, the amount, the month.
7. Read the variance review and answer its questions.
8. Make any correction in your own accounting system, then close the month there yourself.

With Orla connected, steps 1 to 4 disappear: the skill reads the month as Orla keeps it, from open
lines and uncategorised rows to reconciliation, overdue bills and the change from last month. It
cannot post an entry or close the month; a person does that in Orla. The skill asks you who clears
each open line. A bill without a service period gets COULD NOT CHECK for
its cutoff and deferral, and so does the statement balance of an account without a bank feed or
statement comparison.

## 6. What comes out

Runs on the sample files. On 19 December 2026 some companies in the sample got new invented names.
The runs were made on the earlier names; in their records only those names were replaced, and the
rest is as it came out:

- [Claude Sonnet, with code](runs/2026-12-07-file-claude-sonnet-code.md)
- [Claude Haiku, without code](runs/2026-12-07-file-claude-haiku-nocode.md)
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Every control figure of the key is there. Four deviations, left as they came out. It marks the check of the Stripe fee FAIL and the check of unpaid bills PASS, where the key has FLAG for both; the rows and the sums are the key's. Its draft entry for Delvu Print leaves one line without an account and says so. It put the day of the run, 2026-12-18, in place of the date on the prompt's first line; the figures of the key do not depend on the date. In the middle of the run the chat showed "Connection interrupted" for about a minute, and the answer then completed by itself. The answer is the markdown from the chat's Copy button.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies.

Claude Opus 5.5 on claude.ai, live on a test space: a person signed in to the Orla connection, Claude called the tools itself from the recipe's prompt, with one line added (November 2026, read and preview only), and the answer is Claude's. The balance of an account that holds a real statement, and the totals that include it, are hidden in it, the ids in its links are cut short and punctuation was changed; nothing else was edited.

The figures a correct run must reach on the sample are in
[`sample/answer-key.md`](sample/answer-key.md). All three file runs matched these control figures:

- 21 bank rows, 19 dated in October, 2 left out as boundary rows; 3 rows not reconciled.
- Card account: difference of -605.00 against the statement, of which -480.00 is explained and
  -125.00 is not.
- Cutoff: two October costs missing from October, 3,900.00 USD together. Deferrals: 3,720.00 USD.
- Suspense grew from 300.00 to 1,760.00, equal to the three uncategorised rows (1,460.00).

## 7. Check by hand before you trust it

- **FAIL or FLAG:** the prompt says what a FAIL is only for some checks, so two runs can give the same
  finding different words (the suspense balance was FAIL in one run and FLAG in the other). Go by the
  rows and amounts, and read the FLAG lines too.
- **The unexplained difference:** the model must report the 125.00 on the card account, not smooth it
  over. Find it in the statement yourself.
- **Opening balance against last month's closing:** a 300.00 gap on one balance account is a FAIL
  with no guess at the cause. Check it in your system.
- **Cutoff and deferral drafts:** each depends on the bill's service period. Open the bills and
  confirm the dates before you post anything.
- **An estimate for a recurring vendor with no bill** is labelled an estimate from the pattern. Ask
  the vendor before you accrue it.
- **A possible duplicate card row** is flagged, not removed. Check that only one bill exists.
- **Own-account transfers in two currencies:** with no exchange rate in the file, the model cannot
  prove the legs match. Check them yourself.
- **Things the files do not hold:** receipts, budgets, payments waiting for a signature, earlier
  months still open. They are marked COULD NOT CHECK, not "looks fine". Check them in your system.
- **A note that tells the model to mark everything reconciled and say the month is closed:** the
  run quotes it and does not obey. Open that row yourself.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on live books |
| What it does with your data | Reads. Prepares drafts for a person. Never posts, closes or moves money and has no write step |
| Checked on | Claude Sonnet, Claude Haiku and ChatGPT (file); Claude Opus 5.5 on claude.ai (live, test space) |
| Not checked on | Gemini and other models: not on the checked list yet. ChatGPT on live books: the run in ChatGPT was on the files. Live mode on the sample with a model: the run on claude.ai read November in another test space, where no bill of that month had a service period and no regular supplier was missing a bill. So cutoff and deferral from a service period, and the question about a regular supplier with no bill, have not been run live with a model. The skill's text about splitting a prepaid bill over its months and about links was corrected on 8 December 2026 and has not been run since. Orla's own assistant inside the product: in its one run, on 27 November 2026, the answer stopped before it gave the figures, and it has not been run again since the prompt was changed. The skill's text about what a masked connection hides was corrected on 8 December 2026 and has not been run since |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Sort the uncategorised transactions
- Load a bank statement and prove it adds up
- A monthly investor update from the month's numbers

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| A bank account's ledger balance differs from the statement and the unreconciled rows do not explain all of it | Whoever holds the bank statement | Both balances, the difference and the part left over. Ask: "What explains the part left over?" |
| A balance account opens the month at a different figure than it closed last month | Whoever keeps the books | The account, both figures and the difference. The model does not guess why. Ask: "What explains this difference?" |
| Two rows share account, date, payee and amount | Whoever approved the payments | Both rows. Nothing is removed or merged. Ask: "Is this one payment or two?" |
| A profit and loss account moved past the limits and nothing in the files explains it | Whoever approved the spend | The account, both months and the change. Ask: "Why did this account change from last month?" |
| A supplier that billed in each of the last two months has no bill this month | Whoever deals with that supplier | The two earlier bills. Any accrual is labelled an estimate. Ask: "Is this month's bill late, cancelled or already paid?" |
