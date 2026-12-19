---
id: supplier-statement
title: Reconcile a supplier statement with your books
shelf: business
time_to_run: 15 minutes
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the supplier's statement and your own list of that supplier's bills, credit notes and payments, changes nothing, and drafts a letter for you to send yourself
  live: reads the supplier's bills and the payments to it from your Orla books and the statement you attach; never books, voids, pays or changes a row, and sends nothing
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-12-13
    - Claude Haiku, without code execution, 2026-12-13
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-12-13
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [bill-vs-contract, bills-due, month-close]
---

# Reconcile a supplier statement with your books

## 1. The job

Compare a supplier's statement for one month with what your books say you owe. Find every row that is on
one side only or differs, and explain the gap between the two balances to the cent.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date and the
  period, take out what it lists, then attach the statement and your own list for the same period.
- **On your live books, with Orla connected:** install the skill and ask "reconcile the November statement
  from <supplier> with my books", with the statement attached. The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the owner or finance person of a company that receives statements from its suppliers and wants to know
why the supplier's balance differs from the one in its books. In about fifteen minutes you get:

- one result for every row of the statement: matched, matched with the number written differently, matched
  with the date in another month, amount differs, payment applied to another invoice, or not in your books;
- one result for every row of your own list, including a bill entered twice, a bill the supplier does not
  show and a payment that may be on its way;
- every credit note on the statement that you do not have;
- the two opening balances side by side, with the gap and what the files cannot explain;
- a bridge from your balance to the supplier's closing balance, line by line, to the cent;
- a draft letter to the supplier with the questions. Nobody sends it but you.

The recipe only reads and compares. It does not say which side is right, whether to pay, or what a gap
means for tax.

## 4. What to give it

Two files for the same supplier and the same period:

- the supplier's statement of account, as a CSV (the sample is one; a PDF statement has not been checked):
  date, type (invoice, credit note, payment received), document
  number, your reference (your purchase order or payment reference), debit, credit and the running balance,
  with the opening and closing balances on the first lines;
- your own list for that supplier from your books, as a CSV: date, type (bill, credit, payment), the
  supplier's document number as you recorded it, the amount, the status, the payment reference and the
  invoice each payment was meant for, with your balance at the start and at the end of the period if you
  have them.

Samples on invented data: [`sample/supplier-statement-2026-11.csv`](sample/supplier-statement-2026-11.csv)
and [`sample/our-ledger-2026-11.csv`](sample/our-ledger-2026-11.csv). Your files can have other columns.

Before you paste anything into a model, remove what the job does not need: the supplier's bank details,
your own bank account and card numbers, contact names, email addresses and phone numbers. Keep document
numbers, your purchase order and payment references, dates, types, statuses, amounts, currencies, the
opening and closing balances, and the descriptions. Any other column can go.

## 5. The recipe

1. Ask the supplier for the statement of account for the month, if you do not have it.
2. Export your own bills, credit notes and payments for that supplier for the same month.
3. Find your balance owed to that supplier at the start and at the end of the month.
4. Remove what the job does not need.
5. Paste the prompt, set today's date and the period, attach the two files.
6. Read the control block first: do the row counts match your files, and do both balances add up.
7. Read every row that is not matched, then the bridge, then the draft letter.
8. Decide who can answer each question, and send the letter yourself, edited as you want.

With Orla connected, step 2 disappears: the skill reads the supplier's bills and your payments to it from
your books, so they must be there. Step 3 mostly goes too: the connection gives no balance for one
supplier, so the skill adds it up from the rows and asks you for the opening balance only when it needs
rows from before the month. In step 5 you ask the skill instead of pasting the prompt. The statement still
comes from you. The skill changes nothing.

## 6. What comes out

Runs on the sample files, unedited:

- [Claude Sonnet, with code](runs/2026-12-13-file-claude-sonnet-code.md). One wrong figure, left as it came out: in both tables of results it gives the matched invoices as 10,805.20. The matched invoices total 8,966.25, and its own column total, 22,055.70, only adds up with that figure. It also adds a paragraph on the date of INV-1079 that the format does not ask for.
- [Claude Haiku, without code](runs/2026-12-13-file-claude-haiku-nocode.md). Slips, left as they came out. It answers in Russian, though the prompt is in English, except for the letter and the closing line. It gives the three kinds of match as one figure, 8 rows for 15,191.85 (the right sum of the three), where the prompt asks for one line per result. It puts the results inside the control block and numbers its sections its own way. It hands the payment on its way to a person, which the recipe does not ask for.
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Every result, every figure and the bridge of the key are there, to the cent. Four deviations, left as they came out. Its draft letter is signed "Fernway Goods LLC", where the prompt asks to leave the sender's name blank. For the payment of 880.00 applied to another invoice it does not say what follows (INV-1060 looks unpaid at the supplier, INV-1052 is left with 82.00). It adds a visual bridge and a checklist. It put the day of the run, 2026-12-18, in place of the date on the prompt's first line; the figures of the key do not depend on the date. ChatGPT itself folded the long pasted prompt into a text attachment. The answer is the markdown from the chat's Copy button.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies, and it reaches the same results and the same bridge as the key.

The figures a correct run must reach on the sample are in [`sample/answer-key.md`](sample/answer-key.md). All three file runs reached every result and every figure below, row by row, apart from the slips named above:

- 16 rows on the statement and 16 in the list; every row in exactly one result.
- The supplier's balances 18,430.00 to 30,944.17, ours 17,780.00 to 30,171.35: 650.00 apart at the start, 772.82 at the end.
- Three documents the supplier has and your books do not: two invoices (962.00 and 1,185.55) and a credit
  note (420.00). One amount that differs by 0.27. One payment of 880.00 applied to another invoice.
- A bill of ours the supplier does not show (1,725.00), an invoice entered twice (880.00) and a payment
  on its way (1,000.00).
- The bridge from 30,171.35 to 30,944.17, difference 0.00, with the items inside it still open.

## 7. Check by hand before you trust it

- **A document the supplier has and you do not.** Search your inbox and your bills for the number, for a
  scan not yet entered, and for the same invoice under another supplier name before you write to the supplier.
- **An amount that differs by a small number.** In the sample, 0.27 comes from two swapped digits. The
  run may say so, as a guess, and cannot say which side is right. Read the paper.
- **A close amount is not the same paper.** The sample has an invoice 0.05 away from another one. A run
  that pairs them on the amount hides a missing invoice.
- **A bill that is in your books twice.** The sample has one. Open both entries in your books before anyone
  removes one: either may carry the payment or the status.
- **A payment applied to another invoice.** The balances do not move, so a run that looks only at the
  closing balance misses it. The supplier then chases an invoice you paid.
- **A payment in transit.** A payment sent on the 30th may not be on the statement yet. Check the bank for the date
  it left, and the next statement for its arrival.
- **The edge of the period.** In the sample, an invoice dated 1 December by the supplier and 30 November
  by you is on both closing balances. In your files it may sit on one side only: check which month each side
  puts it in.
- **Opening balances.** A gap here, with no row to explain it, needs the statement of the month before. The
  run cannot find it in these two files.
- **A bridge that adds up.** It proves that every row has a place, not that every item is solved.
- **Tax and disputes.** The run says nothing about tax, about holding a payment or about a dispute. That is
  for your accountant or whoever approves payments.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on your live books, with limits: the bills and the payments come from Orla, the statement comes from you, and the balance owed is added up from the rows |
| What it does with your data | Reads and compares. Never books, voids, pays or changes anything, and sends nothing. The letter is a draft |
| Checked on | Claude Sonnet with code execution and Claude Haiku without code execution (files), 13 December 2026; ChatGPT (files), 18 December 2026 |
| Not checked on | Gemini and other models. ChatGPT on live books: the run in ChatGPT was on the files. A credit of yours that the supplier's statement does not show: the sample has none, so the recipe has never met one. Real statements from a supplier: the sample's columns are an ordinary layout, not a supplier's own. Live mode with a real AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space. The skill's text on the statuses of a bill, on keeping only the supplier's own bills and on an account not connected to a bank was changed after that run, on 13 December 2026, and has not been run since |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Check a supplier's bill against the contract before you pay
- See which bills are due and what can wait
- Close the month without missing a step

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| An invoice or credit note is on the statement and not in your books | Whoever receives and books the bills | The statement row. Ask: "Did we ever receive this document, and can the supplier send a copy?" |
| The same document number carries two different amounts | Whoever holds the paper of that bill | Both rows and the gap. Ask: "Which amount is on the paper?" |
| A payment is applied to another invoice, or not counted | The supplier's accounts department | Your payment reference, its amount, and the invoice you meant. Ask: "Can you apply this payment to the invoice we named, and if not, why?" |
| The opening balances differ and no row explains it | Whoever can ask the supplier for the statement of the month before | Both opening balances and the gap. Ask: "Which documents make up the opening balance on your statement?" |
| A bill of yours is not on the statement, or is in your books twice | Whoever books the bills | The row, or both entries if the bill is in twice. Ask: "Is this bill real, and which entry stays in the books?" |
| A credit of yours is not on the statement (not checked: the sample has no such case) | Whoever booked that credit | The credit, its bill and the amount. Ask: "Which credit note from the supplier is this, and what is its number?" |
| Somebody asks whether to hold a payment, how to treat a gap for tax, or what a dispute means (not checked: the sample has no such case) | The accountant, or whoever approves payments | The bridge and the question as it was asked |
