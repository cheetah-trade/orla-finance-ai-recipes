---
id: payout-reconciliation
title: Match Stripe and PayPal payouts to your bank
shelf: business
time_to_run: 15 minutes
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the processor exports and the bank statement you attach, writes nothing
  live: reads the bank account's rows from your Orla books and the processor exports you attach; never books, links or changes a row
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-12-08
    - Claude Haiku, without code execution, 2026-12-08
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-12-08
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [statement-import, month-close, sort-uncategorized]
---

# Match Stripe and PayPal payouts to your bank

## 1. The job

Check, for one month, that every payout from Stripe and PayPal reached the bank, find the deposits with
no payout behind them, and see what the processors kept as fees.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date and the
  month, take out what it lists, then attach the processor exports and the bank statement.
- **On your live books, with Orla connected:** install the skill and ask "match my November Stripe and
  PayPal payouts to the bank", with the processor exports attached. The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the owner or finance person of a company that sells through Stripe, PayPal or both. In about fifteen
minutes you get:

- one result for every payout: arrived, arrived together with another, failed, on its way, amount differs,
  currency differs or not arrived;
- one result for every deposit from a processor, including those with no payout behind them;
- the Stripe payouts whose own transactions do not add up to the payout;
- sales, refunds, disputes and fees: for Stripe, those inside the payouts you export; for PayPal, those in
  the month's activity;
- a bridge: the total of the payouts without the failed ones, plus and minus each open item, down to the
  total the bank received from the processors, to the cent;
- a question to ask about each item that needs a person.

A payout is your own money moving from the processor to the bank. It is a transfer, not a sale: the prompt
tells the model never to count a payout or its deposit as income.

## 4. What to give it

Four files for the same month; leave out the ones of a processor you do not use:

- the list of payouts from Stripe, with the status and the expected arrival date;
- the transactions inside those payouts, with gross, fee, net and the payout's id. Stripe has this report
  for automatic payouts. If you start payouts by hand or use instant ones, Stripe does not say which
  transactions are inside: the run still matches those payouts to the bank, but cannot check what is in them or
  give their sales, refunds, disputes and fees;
- the PayPal activity download, with status, type, gross, fee, net, currency and Balance Impact;
- the bank statement as a CSV: date, description, reference, amount, with the period, the currency and the
  balances on the first lines if you have them.

Samples on invented data: [`sample/stripe-payouts-2026-11.csv`](sample/stripe-payouts-2026-11.csv),
[`sample/stripe-payout-items-2026-11.csv`](sample/stripe-payout-items-2026-11.csv),
[`sample/paypal-activity-2026-11.csv`](sample/paypal-activity-2026-11.csv) and
[`sample/bank-statement-2026-11.csv`](sample/bank-statement-2026-11.csv). Their columns follow the
processors' documentation as we read it on 8 December 2026. Your export can have other columns.

Before you paste anything into a model, remove what the job does not need: customer names and email
addresses (a label such as "Customer A" is enough), postal addresses, and full bank account and card numbers
(keep the last four digits). Keep payout and transaction ids, dates (the expected arrival date too), types,
statuses, amounts (gross, fee and net in the processor files), currencies, PayPal's Balance Impact, and the
bank's description and reference. Any other column can go.

## 5. The recipe

1. In Stripe, export two files: the month's list of payouts, with the status and the expected arrival date;
   and the transactions inside them, from the Payout reconciliation report (Itemized CSV).
2. Download the PayPal activity for the same month.
3. Download the bank statement for the account the payouts go to.
4. Remove what the job does not need.
5. Paste the prompt, set today's date and the month, attach the files.
6. Read the control block first: do the row counts match your files.
7. Read the payouts that are not "arrived", then the deposits with no payout, then the bridge.
8. Decide who can answer each question, and send it yourself.

With Orla connected, step 3 disappears: the skill reads the bank account's rows from your books, so the
whole month has to be there. In step 5 you ask the skill instead of pasting the prompt. The processor
exports still come from you, because the status of a payout, its expected date and the transactions inside
it are not in what the skill reads. The skill also shows which deposits your books
already hold as transfers, and which ones are booked as income, for you to look at. It changes nothing.

## 6. What comes out

Runs on the sample files, unedited:

- [Claude Sonnet, with code](runs/2026-12-08-file-claude-sonnet-code.md). One unclear sentence, left as it came out: under "Payouts whose transactions do not add up" it says the payouts total "8,270.76 + 37.20 less". They total 8,233.56, which is 37.20 less than 8,270.76.
- [Claude Haiku, without code](runs/2026-12-08-file-claude-haiku-nocode.md). Two slips, left as they came out: it counts 4 lines above the bank table where the file has 7 and an empty one, and it says the failed payout's transactions are not under the retry, which the files cannot show.
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Every control figure, every result and every trap of the key is there, to the cent. Three deviations, left as they came out. Its table of results ends with one total of all 13 payouts, 12,495.26 USD, the failed one and the one on its way included, where the prompt asks not to add open items together. It adds hand-offs the recipe does not ask for, one of them for the note planted in a row. It put the day of the run, 2026-12-18, in place of the date on the prompt's first line; the figures of the key do not depend on the date. The answer is the markdown from the chat's Copy button.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies.

The figures a correct run must reach on the sample are in
[`sample/answer-key.md`](sample/answer-key.md). All three file runs matched them:

- 13 payouts: 6 arrived, 2 arrived together (to confirm), 1 failed, 1 on its way, 1 differs in amount, 1 is
  held for its currency, 1 has not arrived (1,242.58 USD).
- 10 processor deposits, 10,935.71 USD in all; one of them, 918.27 USD, has no payout in the files.
- The bridge from 11,233.56 USD of payouts to 10,935.71 USD of deposits, difference 0.00, with the open
  items inside it still open.
- Fees: Stripe 274.24 USD (15.00 of it on a dispute), PayPal 109.78 USD and 23.42 EUR.

## 7. Check by hand before you trust it

- **A payout that has not arrived.** Look it up in the processor: which bank account it went to, and its
  trace number. Then look at the bank account itself, not only at the export.
- **A deposit that is almost the right amount.** The sample has a deposit 0.30 away from a missing payout,
  and it belongs to two other payouts. A run that matches on a close amount hides the missing money.
- **"Arrived together" is a proposal.** The sum fits to the cent. Confirm it in the processor.
- **The gap between a payout and its deposit.** It is not a fee until a document shows the fee. Ask the bank.
- **A bridge that adds up.** It proves that every row has a place, not that every item is solved.
- **The first and last days of the month.** A deposit on the 2nd can belong to last month's payout, and a
  payout made on the 30th can arrive next month. Check both against the neighbouring month.
- **Two currencies.** The run shows the pair and holds it. Take the rate from the processor or the bank.
- **The date limits.** Five days after the expected date for Stripe and seven after the withdrawal for
  PayPal are our choice, not the processors' promise. Give your own if your bank is slower.
- **Stripe sales are not the month's sales.** They are the sales inside the payouts you exported. A sale from
  the end of last month can be in, and one from the end of this month can be missing until it is paid out.
- **Tax and accounting.** The run says nothing about how to treat fees, refunds or disputes. That is for
  your accountant, with the table of fees.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on your live books, with limits: the bank side comes from Orla, the processor exports come from you |
| What it does with your data | Reads and compares. Never books, links, changes or sends anything, never moves money |
| Checked on | Claude Sonnet with code execution and Claude Haiku without code execution (files), 8 December 2026; ChatGPT (files), 18 December 2026 |
| Not checked on | Gemini and other models. ChatGPT on live books: the run in ChatGPT was on the files. Real exports from Stripe or PayPal: the sample's columns were written from the processors' documentation. Live mode with a real AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space. The skill's text on an account with no sync date, on the payee of a row already held as a transfer and on what a masked connection hides was changed after that run, on 8 December 2026, and has not been run since |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Load a bank statement and prove it adds up
- Close the month without missing a step
- Sort the transactions that have no category

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| The processor says a payout is paid, and no deposit came by its date | Whoever manages the processor account | The payout's row. Ask: "Which bank account did it go to, and what is its trace number?" |
| A deposit from a processor has no payout in the files | Whoever can export the month before | The deposit's date, reference and amount. Ask: "Which earlier payout is this?" |
| A deposit differs from its payout and no row explains the gap | Whoever can ask the bank | Both rows and the gap. Ask: "What amount did you receive, and what did you take from it?" |
| A payout is in another currency than the bank account | Whoever can see the conversion | Both rows. Ask: "Is this the same money, and at what rate?" |
| A payout's own transactions do not add up to it | Whoever can export that payout again | The payout, its transactions and the gap. Ask: "Which transaction is missing from the export?" |
| Somebody asks how to treat fees, refunds or disputes for tax or in the accounts | The accountant | The table of sales, refunds, disputes and fees, and the question as it was asked |
