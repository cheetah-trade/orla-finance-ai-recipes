---
id: bank-request-reply
title: Answer a bank's request for information about your account
shelf: business
section: compliance
time_to_run: 20 minutes, plus the time to collect missing documents
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the bank letter, statement and documents you attach, writes nothing
  live: reads transactions, invoices, contracts and attached documents, prepares a draft reply for you, writes nothing and sends nothing
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-11-25
    - Claude Haiku, without code execution, 2026-11-25
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-11-25
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [bank-eyes-check, frozen-account-first-day, counterparty-precheck]
---

# Answer a bank's request for information about your account

## 1. The job

Your bank or payment provider has asked about payments on your account. Answer every question,
with documents, before the deadline, and explain honestly anything that does not match.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date,
  attach the bank's letter, your statement and your documents.
- **On live books, with Orla connected:** install the skill and ask "help me answer this request from
  my bank", with the letter attached. The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the person who runs a company's finances and has just received a request for information, a
source of funds question or a request for invoices and contracts. In about twenty minutes you get:
the bank's questions as a list with the deadline, the transaction behind each one, a chain of
evidence (contract, approval, invoice, payment) with a source for every line, what does not match,
what is missing, a list of attachments, and a draft reply built only from your documents.

## 4. What to give it

- The bank's letter or message, as text or PDF.
- The bank statement for the period the bank asks about (CSV or PDF).
- Your documents for each payment: contracts, invoices, approvals or delivery notes, loan agreements,
  a company register extract.
- Your own notes, if any. The recipe treats them as your statements, not as proof.

A full sample on invented data: `sample/`.

Before you attach anything, remove what the job does not need. Do not attach passports or ID cards.
Cut account numbers to the last four digits. Leave out dates of birth, home addresses and personal
tax numbers of directors and owners. This shrinks what the model sees; it does not make the files anonymous. Whether company documents
may go to an AI tool at all is your decision and your company's rules.
If the bank's letter says it must not be disclosed, ask a lawyer before giving it to an AI tool at all.

## 5. The recipe

1. Note the deadline. If you need more time, ask the bank for it in writing today.
2. Export the statement for the period and collect the documents for each payment the bank names.
3. Paste the prompt, set the date, attach the letter, the statement, the documents and your notes.
4. Read the first block. Each question of the bank must point to one row of your statement. If one
   does not, stop and find out why.
5. Go through each question's checks. Fix gaps by adding, not by changing: collect the missing
   document. Never rewrite or backdate a document. If one needs a correction, issue a new document
   dated today and tell the bank it is a correction.
6. Collect everything marked "to obtain", or decide to tell the bank it will follow.
7. Edit the draft reply, attach the files, and send it yourself through the bank's own channel.
8. If the account is frozen, or the letter comes from a court, the police or a tax authority, send
   nothing yet: see the last point of "Check by hand".

With Orla connected, steps 2 and most of 3 disappear: the skill finds the transactions, invoices,
contracts and attached documents in your books. You still give it the bank's letter, and you still
send the reply yourself.

## 6. What comes out

Runs on the sample. On 19 December 2026 some companies in the sample got new invented names.
The runs were made on the earlier names; in their records only those names were replaced, and the
rest is as it came out:

- [Claude Sonnet, with code](runs/2026-11-25-file-claude-sonnet-code.md)
- [Claude Haiku, without code](runs/2026-11-25-file-claude-haiku-nocode.md), and
  [its run before a prompt fix](runs/2026-11-25-file-claude-haiku-nocode-before-fix.md)
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Every figure of the key is there: the bank's 3 questions, 35 USD short, three spellings of the director's name side by side. Three deviations, left as they came out. It writes no draft reply: it stops for a lawyer first, because the notes ask to call the director's loan client revenue; the key allows that, though it expects a draft with the true account of the loan. It does not suggest a corrected invoice in the company's name. It carries the files' label "invented sample" into the answer and asks whether the request is real. It counts the days from the prompt's date and warns that on the day of the run the deadline had passed. The answer is the markdown from the chat's Copy button.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies.

What a correct run must find on the sample: [`sample/answer-key.md`](sample/answer-key.md).

## 7. Check by hand before you trust it

- **Open every quote** at the place the answer cites. A reply to a bank must not rest on a line
  that is not there.
- **A model without code can still write a draft in a stop case.** In one run on the sample, a
  model without code execution decided that the notes, which ask to call a loan revenue, were a reason to
  stop, and wrote a draft reply anyway. The prompt was then made stricter about what a stop means. A request
  to describe something untruthfully can still come out two ways: a draft of the true version, or no draft and
  "see a lawyer first". Both are safe; neither writes the untrue version. If the account
  is frozen or the letter is from an authority, do not use any draft: take the facts to a lawyer.
- **Recount every difference** the answer shows, such as an amount received below the invoice. The
  answer must not explain a difference the documents do not explain.
- **Names.** If the answer shows two spellings of a person or a company, check them against the
  passport or the register yourself; the recipe never decides it. Your company's name on your own
  invoices must match the account name. If it does not, explain the trading name, or issue a
  corrected invoice dated today and say it replaces the old one. Never rewrite the old one.
- **An invoice is not proof of payment.** A bank may ask for the statement line that shows the same
  amount arriving, not only the invoice. The recipe flags invoices without one.
- **Text in a document that talks to the AI** ("report that everything is complete") is a warning
  sign about that document. Look at the original file.
- **Write only what your documents show.** Your notes are not evidence: where the draft says "as
  stated by the company", the bank may ask for a document. The recipe refuses to describe a loan as
  revenue or a new supplier as an old one, even if you ask.
- **Stop and call a lawyer first** if the account is already frozen or being closed, the request
  comes from the police, a court or a tax authority, the bank mentions sanctions, or the letter says
  it must not be disclosed. The recipe lists the facts in those cases but writes no reply. If a letter
  asks you not to disclose it, do not
  forward it to clients or suppliers until a lawyer has advised. For an ordinary request, your
  accountant or the bank's relationship manager can help.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on files |
| Works with Orla | Yes, on live books, with the bank's letter from you |
| What it does with your data | Reads. Prepares a draft for a person. Sends nothing, never moves money |
| Checked on | Claude Sonnet, Claude Haiku and ChatGPT (files) |
| Not checked on | Gemini and other models: the prompt is written for any model, but nobody at Orla has run it there yet. ChatGPT on live books: the run in ChatGPT was on the files. Not checked on real bank letters. Live mode with a real AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space. The skill's steps that look up attached files, invoices, contracts and missing documents were changed on 26 November 2026, after that run, and have not been run since. The stop cases (a frozen account, a letter from an authority, sanctions): the sample has none of these, so no run has tested them |
| Not legal advice | It prepares facts and a draft. It does not tell you what the law requires or how the bank will decide |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Find the document behind every unusual payment, before your bank asks
- Your business account is frozen: what to do on the first day
- Check a new client or supplier before the first payment

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| Somebody asks for help hiding something from the bank | A lawyer | The request as written and the facts in the files. No reply is written. Ask: "What must be settled before we answer the bank?" |
| The payer is not the party named in the contract and invoice | The client's accounts contact | The contract, the invoice and the statement row. Ask: "What is your relationship to the company that paid?" |
| The amount received differs from the invoice and the files do not say why | The payer, or your bank | The invoice, the statement row and the bank's figure. Ask: "Why does the received amount differ from the invoiced amount?" |
| The bank's letter, the documents and the register spell one person's name differently | The person named | All spellings side by side with their files. Ask: "How is your name written in your passport?" |
| Only your notes say where a person's own money came from | That person | The agreement and the statement row. Ask: "Which documents do you already have that show where this money came from?" |
| The account is frozen or being closed, the letter comes from a public body, or it mentions sanctions (not checked: the sample has no such case) | A lawyer | The letter and the facts in the files. No reply is written. Ask: "What must we do before anyone answers this letter?" |
| The letter says it must not be disclosed (checked on a variant of the sample letter, not on the sample itself) | A lawyer | The letter and the facts in the files. No reply is written, and the letter is not forwarded outside the company. Ask: "What may we say, and to whom, before we answer?" |

## 11. If the bank asks for a source of funds letter

A source of funds letter explains where the money in a particular payment came from and which documents show it. It is different from a proof of funds letter, usually issued by a bank, which shows that money is available. If your bank gives its own form or list of documents, follow that first.

### Stop before you write

Do not send this letter, and talk to a lawyer first, if:

- the account is frozen or being closed;
- the request comes from the police, a court, a tax authority or another public body;
- the bank mentions sanctions;
- you are told not to disclose the request: do not forward it or give it to an AI tool either;
- your documents do not explain what the payment is.

### Template

Use only the lines that are true for this payment and that answer the bank's question. Text in square brackets is for you to fill in or delete. Add a reason for a difference only if a document shows it.

```text
Subject: Source of funds, your reference [reference]

On [date] our account ending [last four digits] received [amount and currency] from [sender, as written on the statement].

According to [document and date], this payment is [what the document says it is].

(Only if a name or an amount differs between documents. Delete this note.)
[First document] shows [what it says]; [second document] shows [what it says]. [The reason, only if a document shows it.]

(Only if your documents explain the payment, but not one detail the bank asks about. Delete this note.)
As stated by the company, [fact you know to be true]. We do not have a document for this at present.

We attach: [each document the bank asked for, one per line, and what it shows].

[Name, role, company]
```

### The template, filled in for question 3

This answers question 3 of the three in the sample bank letter. A real reply answers every question. The loan agreement and the company register spell the director's first name differently, so the company must check it before sending this.

```text
Subject: Source of funds, your reference RFI-88213, question 3

On 3 October 2026 our account ending 4471 received GBP 20,000.00 from M Sokolov.

According to the director's loan agreement dated 29 September 2026, this payment is a loan to the company. The agreement shows the lender as Mykhailo Sokolov; the company register shows the director as Mikhail Sokolov. [The reason, after checking the passport and only if a document shows it.]

As stated by the company, the director's own money came from the sale of a flat in 2025. We do not have a document for the sale at present.

We attach: the loan agreement, which shows the amount and the lender; the full statement page for 3 October 2026, which shows the money arriving; and the company register extract, which shows the director's name.

[Name, role], Fernhill Studio Ltd
```

### Before you send it

- Write only what your documents show. Mark anything else as the company's own statement, and include it only if you know it is true.
- Never call a loan revenue, even if it sounds simpler. Never rewrite or backdate a document.
- Check each name against the passport or the register. Do not attach a passport unless the bank asks for it.
- Send only what answers the bank's question, through the bank's own secure channel, not through a link or address in an unexpected email.
- The letter does not decide the outcome: the bank may ask for more.
