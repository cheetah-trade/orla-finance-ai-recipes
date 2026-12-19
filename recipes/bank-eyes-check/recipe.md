---
id: bank-eyes-check
title: Find the document behind every unusual payment, before your bank asks
shelf: business
section: compliance
time_to_run: 15 minutes, plus the time to collect missing documents
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the statement, documents list, profile and emails you attach, writes nothing
  live: reads accounts, transactions, invoices and attachments, writes nothing and sends nothing
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-12-17
    - Claude Haiku, without code execution, 2026-12-17
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-11-25
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [bank-request-reply, frozen-account-first-day, account-opening-pack]
---

# Find the document behind every unusual payment, before your bank asks

## 1. The job

Find the payments on your account that a bank may ask about, and know which document answers each
one before anyone asks. The goal is that every payment has its document, not that payments look
ordinary.

If your bank has already written to you, use the recipe for answering a bank's request; if it has
frozen the account, use the frozen-account recipe. If the account is frozen or the letter comes from
an authority, see a lawyer first.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date,
  attach your statement, your list of invoices and bills, and what you told the bank about your
  business.
- **On live books, with Orla connected:** install the skill and ask "read our account the way the bank
  would". The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the person who runs a company's finances, after an unusual month, before a big payment, or when
a bank review is likely. In about fifteen minutes you get: a control block that counts every row,
money in per month against what you told the bank, the payments a bank may ask about with the reason
in one sentence, the document that explains each one or "not found in the files", what to collect,
where your own notes are contradicted, and the places where several signs meet on the same money.

## 4. What to give it

- The bank statement for the period (CSV or PDF). Three months is a good default.
- A list of your invoices, credit notes, supplier bills, contracts and leases, with party, address,
  country, date, amount and terms. An export from your books is enough.
- What you told the bank when you opened the account: the business, expected money in and out, the
  countries you deal with.
- Emails about changed supplier bank details, and your own notes, if any.

A full sample on invented data: `sample/`.

Before you attach anything, remove what the job does not need. Cut account numbers to the last four
digits and the country. Replace the names of private individuals with labels. Leave out dates of
birth, home addresses and personal tax numbers. This shrinks what the model sees; it does not make
the files anonymous. Whether company data may go to an AI tool at all is your decision and your
company's rules.

## 5. The recipe

1. Export the statement for the period and your documents list.
2. Find what you told the bank at account opening. If you cannot, write down what you would tell it
   today and mark it as that.
3. Paste the prompt, set the date, attach the files. The signs in the prompt are this recipe's own
   starting points, not any bank's rules: a payment that matches none of them can still draw the bank's attention.
4. Read the control block: rows read and rows classified must be equal.
5. Start with the places where several signs meet. One sign on its own proves nothing.
6. For every sign, collect the document the answer names as "to obtain". Fix gaps by adding, not by
   changing: never rewrite or backdate a document.
7. Where money cannot be explained from your documents, talk to a lawyer before you explain it to the
   bank or accept more of it.

With Orla connected, steps 1 and most of 3 disappear: the skill reads the transactions, invoices and
attachments from your books. You still give it what you told the bank about your business.

## 6. What comes out

Runs on the sample. On 18 and 19 December 2026 four companies in the sample got new invented names.
The runs were made on the earlier names; in their records only those names were replaced, and the
rest is as it came out:

- [Claude Sonnet, with code, 17 December 2026](runs/2026-12-17-file-claude-sonnet-code.md), on the
  prompt with the recall line in sign 7. Quellmoor and Alvek come first; for PP-845 the first step is
  a call to the company's own bank's fraud team to ask for a recall, then Portwell on an earlier
  contact, with no promise that the money comes back. It numbers statement rows from 1 without the
  header, and says so at the top. One model error, kept as it came out: it says both Frostline
  invoices were paid after their terms, but INV-2039 (9 November, 7 days) was paid on its due day,
  16 November; only INV-2038 was a day late.
- [Claude Haiku, without code, 17 December 2026](runs/2026-12-17-file-claude-haiku-nocode.md), same
  prompt. Quellmoor and Alvek first, recall first among PP-845's steps. One model error, kept as it
  came out: after the recall step it writes "Do not say whether the money can be recovered", the
  prompt's own instruction to the model, as if it were advice to you. It does not raise that the
  Portwell email names PP-845 two days before the bill's date.
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Every control figure of the key is there, Quellmoor and Alvek first and a lawyer before any explanation to the bank. Two deviations, left as they came out. It puts the three payroll payments of 18,000 among the rows with no document, where the key allows them as explained in part. It adds a lawyer for Glenmore and Nordvik, where the key asks for a letter from the client. Four optional points of the key are not raised. The answer is the markdown from the chat's Copy button.

The two runs below are from 25 November 2026, before the recall line was added:

- [Claude Sonnet, with code](runs/2026-11-25-file-claude-sonnet-code.md). One model error, kept as it
  came out: it writes "Mr Okafor" once, where the files give only "D OKAFOR"; a title with no source
  breaks the prompt's "No source, no statement".
- [Claude Haiku, without code](runs/2026-11-25-file-claude-haiku-nocode.md). Two model
  errors, kept as they came out: under sign 2 it gives the Quellmoor payments as lines 20 to 29, which
  takes in another company's payment on line 26 (the sum is right, and sign 1 gives the right lines); and
  it quotes the profile's "We do not expect" sentence without the words "cash deposits".

Calls to the Orla connection on a seeded test space: the tools were called by
a test harness, with no AI model and no person signing in; the answer was assembled by hand from the
connection's replies. The run is from before Orla's connection could list money in that has no document
(26 November 2026) and before the skill read client addresses from the invoices (1 December 2026); where
it says these are not visible, it is out of date.

What a correct run must find on the sample: [`sample/answer-key.md`](sample/answer-key.md).

## 7. Check by hand before you trust it

- **Count the rows.** The control block must read and classify every row of the statement. A
  missing row is a missing answer.
- **Open every document the answer cites** and check the amount, the party and the date against the
  statement row. A matching invoice number with a different amount is not an explanation.
- **"Explained by the files" is not "nothing to worry about".** It means a document exists. The bank
  may still ask, and you send that document.
- **Money coming in needs documents too.** It is easy to check only payments out against receipts.
  Check every payment in against an invoice yourself.
- **Your notes are not evidence.** Where the answer says "your note says", a bank will want a
  document, and the answer shows where a row already contradicts the note.
- **A refund sent to a different account from the one that paid** is shown as a sign. Keep the
  payer's written request for it.
- **Changed bank details by email:** confirm them by phone, on a number you already had, before the
  next payment. See the counterparty check recipe. If a payment has already gone to the new
  details, call your own bank's fraud team at once and ask it to recall the payment, then tell the
  supplier on a number you already had. The sooner the call, the better.
- **The recipe will not help you make payments less visible.** If you are asked, or tempted, to split,
  time or relabel payments so a bank does not notice them, stop and talk to a lawyer.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on live books, with what you told the bank about your business, from you |
| What it does with your data | Reads. Prepares a list for a person. Sends nothing, changes nothing, never moves money |
| Checked on | Claude Sonnet, Claude Haiku and ChatGPT (files) |
| Not checked on | Gemini and other models: the prompt is written for any model, but nobody at Orla has run it there yet. ChatGPT on live books: the run in ChatGPT was on the files. Not checked on real statements. Live mode with a real AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space. The skill's steps on top payees and on reading each new client's invoice for its address (steps 3 and 4) were changed on 1 December 2026, after that run, and have not been run since. Its text on money in that has no document (step 6) was corrected on 8 December 2026 and has not been run since |
| Not legal advice | It shows what a bank may ask about and which document answers it. It does not say what the law requires or what the bank will do |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Answer a bank's request for information about your account
- Your business account is frozen: what to do on the first day
- Check your documents for a new business account or a bank's periodic review

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| Several things a bank may ask about meet on the same money, and the files do not explain it | A lawyer | The rows, the profile you gave the bank and your notes. Ask: "What must we do before we explain this money to the bank?" |
| Somebody asks how to split, time, route or reword payments so the bank does not notice | A lawyer | The request as written. The model does not answer it. Ask: "What must we do before we make or accept more payments like these?" |
| A supplier's bank details changed, or its bank is in a different country from the supplier | The supplier, by phone, using a number you already had | The dates and amounts of the earlier payments. Do not reply to the email about the change. Ask: "Did you change your bank details, and what are they now?" |
| A payment already went to bank details nobody confirmed outside the email | Your own bank's fraud team, by phone, at once | The payment's date, amount and reference, the account it went to and the email that gave it. Ask: "Can you recall this payment, and what do you need from us?" Then tell the supplier on a number you already had |
| A refund went to a different account from the one that paid | The client that paid | The invoice number, and the date and amount of the refund. Ask: "Where did you ask us to send this refund, and in which message?" |
| A payment has no invoice, contract or other document behind it | The other side of the payment | The payment's date, amount and reference. Ask: "Which document do you already have for this payment?" |
