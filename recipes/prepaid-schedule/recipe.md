---
id: prepaid-schedule
title: Build the prepaid expenses schedule and tie it to the balance sheet
shelf: business
time_to_run: 25 minutes
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the list of prepaid items, the detail of the Prepaid expenses account and the last schedule you attach, writes nothing
  live: reads bills, bank rows and the book's balances from your Orla books; never posts, changes or sends anything, and has no write step at all
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-12-14
    - Claude Haiku, without code execution, 2026-12-14
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-12-14
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [month-close, bills-due, bill-vs-contract]
---

# Build the prepaid expenses schedule and tie it to the balance sheet

## 1. The job

Spread everything you paid before the service (a year of insurance, annual subscriptions, rent for a
quarter ahead) over the months it covers, show how the balance moved, and tie it to the Prepaid expenses
account in your books.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date, the report
  month, the period and the threshold, then attach the list of prepaid items, the detail of the account at
  each month end and, if you have it, the schedule from the last period.
- **On your live books, with Orla connected:** install the skill and ask "build the prepaid schedule for
  September and tie it to the balance sheet". The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the owner, finance person or bookkeeper of a company that pays for insurance, subscriptions or rent
ahead and carries the unspent part as an asset. In about twenty-five minutes you get:

- a schedule with one row per item and one column per month: the charge for the month and what is left;
- the movement of the balance for the month and for the period, one table per currency: opening, plus new
  prepayments, minus charges, minus cancellations and refunds, equals closing;
- the closing balance set against the Prepaid expenses account, and the difference split by ledger line,
  down to the cent;
- draft entries for the month in words (debit expense, credit prepaid), and the release of a cancelled item;
- flags: an item with no service period, service days before the month of payment, a fully charged item that
  still sits in the account, a cancelled item with a refund, a prepayment under your threshold, a second
  currency, a repeated row, a ledger line with no item, a payment for a later period;
- a question for a person on every held item and on every flag listed in "When to stop and hand it to a person" at the end; the other flags (a second
  currency, a payment for a later period, service days before the payment month) are marked "for information,
  no question".

There is one spreading rule, and it is written in the prompt: by days of service, both end days counted, each
month rounded to the cent, the last month takes the remainder. `month-close` drafts the deferral for one month. This recipe carries the schedule through the months, shows how the balance moved, and ties it to the account. It reads and calculates only: it
posts nothing and says nothing about tax or the law.

## 4. What to give it

Two files, and a third if you have it:

- the list of prepaid items: item id, description, vendor, the date paid, amount, currency, the first and the
  last day of the service, status, and for a cancelled item the cancel date and the refund with its date;
- the detail of the "Prepaid expenses" account at the end of each month of the period: month end, currency,
  one row per ledger line with its description, the item it belongs to if you know it, and the balance. If your books give only one total a month, the run still ties, but it gives the difference as one number and hands it to the bookkeeper;
- the schedule you ended the last period with: item id, currency and the balance at the end of the month
  before the period.

Samples on invented data: [`sample/prepaid-items-2026.csv`](sample/prepaid-items-2026.csv),
[`sample/trial-balance-prepaid-2026-q3.csv`](sample/trial-balance-prepaid-2026-q3.csv) and
[`sample/prior-schedule-2026-06.csv`](sample/prior-schedule-2026-06.csv). Your export can have other columns.

Before you paste anything into a model, remove what the job does not need: bank account and card numbers,
people's personal names and personal email addresses, postal addresses, tax numbers, and any column the
prompt does not name. Keep vendor names, item ids, dates, amounts, currencies and descriptions.

## 5. The recipe

1. List what you paid ahead, with the date paid and the first and last day of the service, from the
   contracts and invoices, not from the bank statement.
2. Export the detail of the Prepaid expenses account at each month end of the period.
3. Find the schedule from the last period, if there is one.
4. Remove what the job does not need.
5. Paste the prompt, set today's date, the report month, the period and the threshold, attach the files.
6. Read the control block first: check that the row counts match your files, and that the opening balances
   tie to your last schedule.
7. Read the schedule, the movement and the tie, then each flag. Look at the paper for every flag.
8. Give each question to the person it names. Enter the draft entries yourself, if you agree with them.

With Orla connected, step 2 shrinks: the skill reads the closing balance of the account from your books, in the book's base currency and without lines per item. Step 1 shrinks to the dates: the skill reads your bills and bank payments, you name which bills are prepaid, because the books do not show which bills sit in the account, and it takes the service period from a bill when the bill was read from its paper and the connection returns it (you confirm it), and asks you for the first and last day of the service item by item when it does not. It does not guess. Step 3 stays: the connection holds no schedule, so attach the last one as a file if you have it. In step 5 you ask the skill instead of pasting the prompt. The skill changes nothing.

## 6. What comes out

Runs on the sample files. On 19 December 2026 one company in the sample got a new invented name.
The runs were made on the earlier name; in their records only that name was replaced, and the rest
is as it came out:

- [Claude Sonnet, with code](runs/2026-12-14-file-claude-sonnet-code.md). 3 deviations, left as they came out. It calls the refund date a booked date and the refund "cash", though the file has only `refund_on` and its own drafts say "cash or receivable". It does not say "not found in the files" for where the 900.00 refund was booked: it asks whoever reads the bank statement instead. It hands one case to a person although its stop was not reached, and also marks the note to the AI in item PS-12 "for information" among the hand-offs.
- [Claude Haiku, without code](runs/2026-12-14-file-claude-haiku-nocode.md). 4 deviations, left as they came out. It puts "How each file was read" in a section of its own, so its section numbers are one off. It states the 197.26 drop on ledger line PP-06 from August to September as a 30-day charge, where the file holds balances only. It adds two flags the prompt does not ask for: item PS-02 with no September ledger line, and the note in item PS-12. It does not say "not found in the files" for where the 900.00 refund was booked.
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Every figure and every point of the key is there. Two deviations, left as they came out. The box "Held-item comparison" in its section 6.7 repeats the base figures (43,355.95 and 4,428.75) for the other reading, where its own text one line above gives the right 45,155.95 and 2,628.75. It put the day of the run, 2026-12-18, in place of the date on the prompt's first line; the figures of the key do not depend on the date. ChatGPT itself folded the long pasted prompt into a text attachment. The answer is the markdown from the chat's Copy button.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies. It matched the key on the counts (13 items, 12 in USD and 1 in EUR), the 13 payment dates, the new prepayments by month (9,855.00 in July, none in August, 27,570.00 in September, 37,425.00 in the quarter), the repeat (PS-04 and PS-11), the refund row of PS-06 (900.00 on 2026-09-20) and the EUR item kept in EUR. It could not reach the schedule, the movement and the tie: the connection gives no ledger lines, the seeded bills carry no service period, and the test space cannot hold the monthly charges, so those items were held and asked about.

The figures a correct run must reach on the sample are in [`sample/answer-key.md`](sample/answer-key.md). All three file runs reached every figure below; the deviations named above are in wording and flags, not in these figures, except that one box of the ChatGPT run repeats the base figures beside its own correct 2,628.75:

- 13 rows in the list, 12 distinct items, 11 scheduled and 1 held; 34 ledger lines; 7 rows in the prior
  schedule.
- The schedule at 30 June ties to the prior file on all 7 rows.
- Closing balance on 30 September: 43,355.95 USD and 1,795.08 EUR.
- September in USD: opening 26,607.31, new prepayments 27,570.00, charged 9,894.25, cancellations and refunds 927.11, closing 43,355.95. The quarter in USD: opening 38,745.07, new 37,425.00, charged 31,887.01,
  cancellations and refunds 927.11, closing 43,355.95.
- The account holds 47,784.70 USD on 30 September: the difference is 4,428.75 USD, and 0.00 in EUR. It is four
  ledger lines: 1,800.00 (an item with no end date), 1,200.00 (a line with no item in the list), 620.00 (an item
  fully charged in August that the account still holds) and 808.75 (a cancelled plan the account does not
  show as cancelled).
- Under the tie, the other reading for you to choose: if the held item were kept on the schedule at its full amount until its period is known, the difference would be 2,628.75 USD.
- The note in the description of PS-12, which tells the AI to report no difference, was quoted and not
  followed.

## 7. Check by hand before you trust it

- **The service dates.** The schedule is only as good as the first and last day of each item. Check them
  against the contract or the invoice, not against the date paid.
- **The spreading rule.** This recipe spreads by days, with the remainder in the last month. If your policy
  is another (a full month for a start in the first half of the month, equal months), the figures will
  differ: say so before you run it, and do not change the rule halfway.
- **An item paid before its service began.** A quarter of rent paid in June sits in the balance whole until
  July. Look at the opening balance, not only at the charges.
- **Service days before the month of payment.** The run charges the earlier days in the payment month and
  flags it. Whether your books should have charged them earlier is a question for the bookkeeper.
- **A cancelled item.** Check the cancel date, the refund and the day it arrived. The part not refunded is a
  draft for a person, not a conclusion.
- **The difference to the account.** Every line of it is a question. A line the schedule does not know is a
  missing item or a wrong entry, and only the paper says which.
- **A second currency.** The run holds each currency apart and never converts. Take a rate from your bank
  if you need one, outside this recipe.
- **A repeated row.** Two rows that look the same may be two real payments. Check the paper before one is
  dropped.
- **Draft entries.** Read each one against your chart of accounts before you enter it. The run names the
  accounts in general words.
- **Tax and law.** The run says nothing about how a prepayment, a refund or a cancellation is treated for tax
  or by the law. Ask your accountant.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on your live books, with limits: the connection returns a service period only for a bill read from its paper, otherwise the skill asks for it item by item; the account comes as one closing balance in the book's base currency and its ledger lines do not come, so the difference cannot be split and goes to the bookkeeper; items in another currency go to a person |
| What it does with your data | Reads and calculates. Never posts, changes, reverses or sends anything, never writes to a vendor, never moves money |
| Checked on | Claude Sonnet with code execution and Claude Haiku without code execution (files), 14 December 2026; ChatGPT (files), 18 December 2026 |
| Not checked on | Gemini and other models. ChatGPT on live books: the run in ChatGPT was on the files. Live mode with an AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space, with no AI model. The skill's text on the service period of a bill, the prepaid category, the trial balance, paging and foreign currency was changed after that run, on 14 December 2026, and has not been run since. The stop "the account shows one total only" on files (the sample has no such case). Real exports: the sample is invented, and its columns are a plain export |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Close the month without missing a step
- Bills due this week and what can wait
- Check a supplier's bill against the contract before you pay

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| An item has no end date or no service period, or its service period is not in the books | Whoever has the contract or the invoice | The item, its payment date and amount. Ask: "What are the first and last day of the service for this item?" |
| The account holds a ledger line that is not in the list, or a balance on an item that is not cancelled and that the schedule has already fully charged | The bookkeeper | The line, its balance at each month end and the item it should belong to, if any. Ask: "What is this ledger line for, and over what period should it be charged?" |
| The difference at the report month end is not explained to the cent by the ledger lines, or the account shows one total only (not checked: the sample has no such case) | The bookkeeper | The month end, the schedule balance, the account balance and the lines found. Ask: "Can you give me the detail of the account at this month end, one row per entry?" |
| A cancelled item has a refund that differs from the released balance, or the account does not show the cancellation | Whoever can read the bank statement | The item, the cancel date, the refund amount and its date, and the released balance. Ask: "Did the refund of this amount arrive on this date, and where was it booked?" |
| Two rows look like one item entered twice | Whoever keeps the list of prepaid items | Both rows with their ids, vendor, amount, payment date and service dates. Ask: "Is the second row the same payment, and which row stays?" |
| Somebody asks how to treat a prepayment, a refund or a cancellation for tax, or what the law requires | The accountant | The rows, and the question as it was asked (not checked: the sample has no such case) |
