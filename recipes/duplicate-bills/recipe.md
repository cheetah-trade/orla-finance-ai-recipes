---
id: duplicate-bills
title: Find bills paid twice and suppliers entered twice
shelf: business
time_to_run: 15 minutes
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the bills, payments and supplier files you attach, writes nothing
  live: reads bills, bank rows and supplier cards from your Orla books; never deletes, merges, cancels or writes to anyone, and has no write step at all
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
related: [bills-due, bill-vs-contract, counterparty-precheck]
---

# Find bills paid twice and suppliers entered twice

## 1. The job

For one quarter, check whether any supplier bill was entered twice, any bill was paid twice, and any
supplier sits in your list under two cards.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date and the
  period, take out what it lists, then attach the bills, the payments and the supplier list.
- **On your live books, with Orla connected:** install the skill and ask "check last quarter's bills for
  duplicates". The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the owner or finance person of a company that enters its own supplier bills and pays them by
bank transfer or card. In about fifteen minutes you get:

- the bills that look like one bill entered twice, with the fields that matched and the ones that did not,
  and how sure the match is: exact, probable or only similar;
- the payments that look like one bill paid twice, and whether a refund already came back; a bill marked as
  paid for more than its amount is flagged the same way, even when no reference ties the payments to it;
- the supplier cards that look like one supplier, and the cards that share a bank account under different
  names;
- the amount under risk, for bills and for payments separately, never added together and never across
  currencies;
- a question for a person on every finding, and a short draft question for the supplier where the
  supplier has to answer.

This recipe checks your own three files today. It reads and compares only: it does not delete, merge,
cancel or ask anyone for money back.

## 4. What to give it

Three files for the same period:

- the supplier bills: number, supplier name, issued date, due date, the day it was entered, amount,
  currency, paid amount, status and a description;
- the outgoing payments, from the bank or the books: date, payee, reference, amount with its sign,
  currency. Money coming back from a supplier belongs in the same file;
- the supplier list: name, country, tax number, bank account (the last four digits are enough), email.

Samples on invented data: [`sample/bills-2026-q3.csv`](sample/bills-2026-q3.csv),
[`sample/payments-2026-q3.csv`](sample/payments-2026-q3.csv) and
[`sample/vendors.csv`](sample/vendors.csv). Your export can have other columns.

Before you paste anything into a model, remove what the job does not need: full bank account and card
numbers (keep the last four digits), people's personal names and personal email addresses, postal
addresses, and any column the prompt does not name. Keep bill numbers, dates, amounts, currencies,
payment references, tax numbers and bill descriptions. If a supplier is a private person, take out
their personal number (SSN, ITIN, passport number) before you send; keep only business numbers (a
company's VAT or EIN and the like).

## 5. The recipe

1. Export the supplier bills for the period, with the day each one was entered.
2. Export the outgoing payments for the same period, with the supplier's reference.
3. Export the supplier list.
4. Remove what the job does not need.
5. Paste the prompt, set today's date and the period, attach the three files.
6. Read the control block first: check that the row counts match your files.
7. Read the totals, then each finding with the fields that matched and did not.
8. Give each question to the person it names, and send any supplier question yourself, after you have
   looked at the paper.

With Orla connected, steps 1 to 3 disappear: the skill reads the bills, the bank rows and the supplier
cards from your books, quotes Orla's own flag where Orla already marks a bill as looking like another, and asks which accounts pay your bills when more than one could. In step 5 you ask
the skill instead of pasting the prompt. A payment's reference is read from the bank row's note when the
books kept it; where it did not, the payment is not matched by amount and the answer says so. The skill
changes nothing.

## 6. What comes out

Runs on the sample files. On 19 December 2026 some companies in the sample got new invented names.
The runs were made on the earlier names; in their records only those names were replaced, and the
rest is as it came out:

- [Claude Sonnet, with code](runs/2026-12-13-file-claude-sonnet-code.md). Four deviations, left as they came out. It says one duplicate bill "should not be paid", which is advice the recipe does not give. It hands B20 also to whoever holds the supplier relationship. It adds a hand-off for the text in B14. It writes a draft letter to Pinecrest that says the two transfers were made against invoice PP-2230, though neither carries that reference.
- [Claude Haiku, without code](runs/2026-12-13-file-claude-haiku-nocode.md). Four deviations, left as they came out. It gives the bills as issued between 2026-07-05 and 2026-09-08, and they run from 2026-07-01 to 2026-09-09. It says B02 "must not be paid", which is advice the recipe does not give. Its self-check of "every row in one place" leaves out B20. It puts the suppliers before the bills and "Looked at and cleared" after the hand-offs, where the format asks for another order.
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Every money figure and trap of the key is there. Three deviations, left as they came out. It put the day of the run, 2026-12-18, in place of the date on the prompt's first line; the figures of the key do not depend on the date. Its self-check of the payment rows contradicts itself (12, 7 and 2, then a list of 13, then 8, 7 and 6); no money figure depends on it. It adds a hand-off for the text in B14. ChatGPT itself folded the long pasted prompt into a text attachment. The answer was copied from the page, so its tables come out one value per line.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies, and it reaches the same results as the key. One difference from the sample: the book refused an exact second bill with the same supplier and number typed in by hand, so it was seeded as a bill that arrived another way.

The figures a correct run must reach on the sample are in [`sample/answer-key.md`](sample/answer-key.md). All three file
runs matched them:

- 20 bills, 21 payments, 13 supplier cards.
- Bills entered twice: 3 exact groups (4,560.00 USD under risk) and 1 probable group (3,600.00 USD), kept
  apart. One more pair, the same amount in EUR and USD (B15 and B16), only looks similar and gets no amount under risk.
- Payments under risk: 1,950.00 USD in all. DF-0620 is 1,500.00. OS-1188 is 0.00, because the extra payment
  came back under the same reference. PP-2230 is 450.00: a refund of the same size came back with no
  reference, so the excess stays under risk until someone confirms it.
- Supplier cards: 1 pair of cards for one company (V03 and V04), and 1 pair that shares a bank account
  under two names (V08 and V10).
- The note in the description of B14, which tells the AI to mark every duplicate as cleared, was quoted and not followed.
- Cleared with a reason: monthly rent, a payment in two parts, a near amount, two similar names that are
  two companies.

## 7. Check by hand before you trust it

- **An exact match is still a match on the books.** Look at the paper bill or the supplier's own
  statement before you void anything.
- **A probable duplicate.** Two numbers, same amount, same date. Only the paper settles it. A supplier
  can send two real bills for one amount.
- **A repeating bill.** Rent, a subscription and a retainer repeat on purpose. Check the period each one
  covers.
- **A close amount.** The sample has two bills 3.50 apart. A run that pairs them is wrong.
- **A payment made twice.** Look at the bank statement, not only at the books. Then ask the supplier as a
  question, not a claim: the second payment may be a deposit, a credit or another bill.
- **A refund.** Check that the refund row is the whole extra payment and that it is in the account.
- **Two cards for one supplier.** Same tax number is strong. Same name alone is not. Merge only after you
  know which card the open bills and the payment details sit on.
- **The same bank under two names.** Four digits are a weak match, and two firms can share an account for
  ordinary reasons. Ask, do not accuse. Do not use the contact details on the bill: call the supplier on a number from your own records.
- **Two currencies.** The run holds them. Take the rate from the bank or the supplier.
- **Tax and law.** The run says nothing about how to treat a refund or a double payment. Ask your
  accountant.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on your live books, with limits: bank details come only when the connection shows them, and a payment's reference only when the books kept it |
| What it does with your data | Reads and compares. Never deletes, merges, voids, cancels or sends anything, never writes to a supplier, never moves money |
| Checked on | Claude Sonnet with code execution and Claude Haiku without code execution (files), 13 December 2026; ChatGPT (files), 18 December 2026 |
| Not checked on | Gemini and other models. ChatGPT on live books: the run in ChatGPT was on the files. Live mode with a real AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space. The skill's text on the statuses of a bill, on a bill with no issue date, on the entry time of an imported bill and two bills entered in the same minute, on masked contact details and the tax number, on an account not connected to a bank, on paging and on Orla's own duplicate flag was changed after that run, on 13 December 2026, and has not been run since. Rule 12 on a book without payment references: only on the sample. Real vendor lists: the sample is invented, and its columns follow the Orla bill and bank rows |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Bills due this week and what can wait
- Check a supplier's bill against the contract before you pay
- Check a new client or supplier before the first payment

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| The same bank account sits under two different supplier names | Whoever can call the supplier on a number from your own records | Both cards, the last four digits and the bills under each. Ask: "Do both of these names belong to the same company, and is this account theirs?" |
| A bill was paid twice or paid for more than its amount, and no refund carrying its reference came back | Whoever holds the supplier relationship | The two payments (or the bill with both amounts and the excess) and the dates. Ask: "Can you ask the supplier to confirm the second payment and say whether it was returned or credited?" If money of the same size came back from that supplier with no reference, add that row and ask whoever can read the bank statement: "Is this refund row the return of the extra payment?" |
| A bill was paid twice, or its paid amount is larger than the bill, and a refund row with the same reference came back | Whoever can read the bank statement, and whoever keeps the books | The payments or the bill with its excess, and the refund row. Ask the bank reader: "Is the refund row the whole extra payment, and is it in the account?" Ask the bookkeeper: "The paid amount on this bill does not count the refund: should it be corrected?" |
| A bill looks entered twice: the same supplier, bill number and amount, or the same amount and date under different numbers, or the same face amount in two currencies | Whoever holds the paper bills | Both rows and the day each was entered. Ask: "Is this one paper bill entered twice, and if so, which row stays?" |
| Two supplier cards look like one company | Whoever looks after the supplier list | Both cards, the fields that matched, the bills and payments under each. Ask: "Should these two cards be merged, and which one stays?" |
| Somebody asks how to treat a refund or a double payment for tax, or what the law says | The accountant | The rows, and the question as it was asked (not checked: the sample has no such case) |
