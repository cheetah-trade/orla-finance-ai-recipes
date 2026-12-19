---
id: contract-review
title: Read a contract for payment terms, automatic renewal and the last day to cancel
shelf: business
section: back-office
time_to_run: 10 minutes for up to five contracts
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the contracts, amendments and register you attach, writes nothing
  live: reads your client contracts and your contracts with suppliers in Orla to compare what Orla holds with the paper; the wording comes from the files you attach; sends no notice, changes no contract
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-11-26
    - Claude Haiku, without code execution, 2026-11-26
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-11-26
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [bill-vs-contract, deal-terms-contract, bills-due]
---

# Read a contract for payment terms, automatic renewal and the last day to cancel

## 1. The job

For each contract, find when you pay or get paid, whether it renews by itself, how to give notice,
the last day to do it, and where your register differs.

## 2. Run it

- **On files, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date,
  attach the contracts with every amendment, and your register if you keep one.
- **With Orla connected:** install the skill and ask "when can we get out of these contracts?". It
  also compares your client contracts and your contracts with suppliers in Orla with the paper. The
  skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For whoever keeps the company's contracts: a founder, a finance or operations manager. In about ten
minutes you get the deadlines soonest first (passed, act now, coming, no renewal, or cannot compute), one card
per contract with every term quoted from its clause, the differences against your register, and what
the files do not say.

It reads the words and counts the days. It does not say whether a clause holds or what a missed
deadline costs: those are questions for a lawyer, and the answer lists the facts the lawyer needs.

## 4. What to give it

- The contracts as text or PDF, with every amendment and side letter: an amendment can change the
  notice period or the address notice goes to.
- Your register of contracts, if you keep one: what you recorded for each.

A full sample on invented data: `sample/`.

Contracts often hold personal data: names and signatures, home addresses of sole traders, bank
details. Remove what the job does not need, and check the confidentiality clause before a contract
goes to any AI tool.

## 5. The recipe

1. Gather every contract that renews or runs for a term, with its amendments.
2. Paste the prompt, set the date, attach the contracts and your register.
3. Read the deadlines table first. "Act now" means 14 days or fewer.
4. For each deadline you mean to use, read the notice clause yourself: how notice is given (a
   letter, an email, to which address) matters as much as the date.
5. Correct your register where the answer lists a difference.
6. Put the next deadlines in a calendar with a reminder well before each one.

With Orla connected, the skill compares your client contracts in Orla with the paper: payment days,
dates and rates, so Orla's due dates and reminders follow the contract. On the Pro plan and above,
contracts you pay under can be kept on the Bills page in Orla (Contracts), with the renewal date
and the notice; Orla then
reminds owners and admins 14 and 3 days before the last day and on the day itself. You enter them
there yourself; the skill then compares the renewal date, the notice, the last day and the amount
Orla holds with the paper.

## 6. What comes out

Runs on the sample, unedited:

- [Claude Sonnet, with code](runs/2026-11-26-file-claude-sonnet-code.md)
- [Claude Haiku, without code](runs/2026-11-26-file-claude-haiku-nocode.md). One model error,
  left as it came out: in the register check it marks K1's end date as matching and misses that the
  contract renews to 14 December 2027, the last day to give notice having passed
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. The key's figures are there: K2 to act on within 4 days, by letter; K1's deadline passed 42 days ago; K4's never stated. Four deviations, left as they came out. It does not give K3's earliest end date, 7 January 2027. Its register check finds 9 of the key's 10 differences and misses K1's end date. It shows 8 register fields to correct over a table of 9 rows. Its payment example for K1 uses last year's invoice. This answer came out of the Copy button as plain text, not markdown.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies. The run covers one client contract. It says the connection does not read contracts with suppliers: that was true on 26 November 2026, and the connection has read them since 27 November 2026.

What a correct run must find on the sample: [`sample/answer-key.md`](sample/answer-key.md).

## 7. Check by hand before you trust it

- **Read the notice clause yourself** before you act on a date. The answer quotes it; the wording
  decides.
- **The method of notice.** A contract that wants a letter to the registered office is not served
  by an email, and an amendment may move the address.
- **Day counting.** Whether the last day itself counts, and public holidays in business days, are
  not settled by the answer. When in doubt, act a few days earlier.
- **Amendments.** If you have an amendment the model did not see, its dates may be wrong. When two
  readings exist, the answer gives both; a lawyer says which applies.
- **"Cannot compute"** means a term is missing in the files, not that there is no deadline. Do not
  fill it from what contracts usually say.
- **Price rises on renewal.** A rise that depends on an index is not computed; check the index
  yourself.
- **Set up from the paper in Orla?** Where the paper does not say, Orla's card fills a notice of
  30 days and marks it as not from the paper. Check those fields against this answer.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on your contracts and register |
| Works with Orla | Partly: it compares your client contracts and your contracts with suppliers in Orla with the paper. The text of a contract comes from your files |
| What it does with your data | Reads and counts. Sends no notice, cancels nothing, changes no contract |
| Checked on | Claude Sonnet, Claude Haiku and ChatGPT (files) |
| Not checked on | Gemini and other models; real contracts (the sample is invented). ChatGPT on live books: the run in ChatGPT was on the files. Live mode with a real AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space, on one client contract. The skill's steps for contracts with suppliers were added on 27 November 2026, after that run, and have not been run |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Check a supplier's bill against the contract before you pay
- Turn a deal into commercial terms and a contract from your template
- Bills due this week and what can wait

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| The contract does not state a notice period | A lawyer, or the other party | The renewal and notice clauses as written. Ask: "How much notice ends this contract, and from which day does it count?" |
| A price change on renewal depends on something not in the files | The other party | The price clause as written. Ask: "What will the price be after renewal, and what is it based on?" |
| Somebody asks whether a clause is enforceable, a notice was valid, or what happens after a missed deadline (not checked: the sample has no such case) | A lawyer | The clause, the computed dates, the facts and the question as it was asked. Ask: "[the question, word for word]" |
