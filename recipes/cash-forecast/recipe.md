---
id: cash-forecast
title: How long our cash lasts and where it runs low
shelf: business
time_to_run: 15 minutes
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the one file you attach, writes nothing
  live: reads balances, invoices, bills and scheduled items, builds a forecast for you to read, writes nothing, and has no write step at all
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-11-25
    - Claude Haiku, without code execution, 2026-11-25
    - ChatGPT, default model "Latest" in Instant mode, temporary chat, 2026-12-18
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-11-25
    - Claude Opus 5.5 on claude.ai, through the Orla connection signed in by a person on a test space, 2026-12-07
last_checked: 2026-12-18
next_check: 2027-03-18
video: none yet
related: [bills-due, debtors, investor-update]
---

# How long our cash lasts and where it runs low

## 1. The job

Build a 13-week view of your cash, week by week, find the week it runs low against a minimum you
set, and work out how many months the cash lasts at the current net burn.

## 2. Run it

- **On a file, in any AI model:** copy the prompt from [`prompt.md`](prompt.md), set today's date,
  attach one file with cash, invoices, bills and recurring items.
- **On live books, with Orla connected:** install the skill and ask "how long does our cash last?".
  The skill is [`SKILL.md`](SKILL.md).

## 3. Who it is for and what you get

For the person who plans cash: a finance manager, a founder, an operations lead. In about fifteen
minutes you get a control block, a weekly cash table, a base case and a downside case, the lowest
week against your minimum, net burn and gross burn named as different things, runway, what is known
and what is assumed, and what is not in the numbers.

## 4. What to give it

One file with a kind column: opening cash per account, settings (the minimum balance, an exchange
rate if you have two currencies), invoices with each client's usual days to pay, bills, recurring
items (payroll, rent, software, subscription payouts), one-off items, and pipeline items you have not
signed. Columns: kind, name, currency, amount, date, repeat, usual days after due, status, notes.

Sample on invented data: [`sample/forecast-inputs.csv`](sample/forecast-inputs.csv).

Before you paste the file into a model, remove what the job does not need: bank account numbers,
street addresses, names of private persons.

## 5. The recipe

1. List opening cash per account and currency.
2. Add open invoices with the number of days each client usually pays after the due date.
3. Add open bills, recurring costs and any dated one-off.
4. Put unsigned deals and funding in as pipeline, status unsigned. They stay out of the numbers.
5. Set your minimum balance and, for two currencies, one exchange rate.
6. Paste the prompt, set the date, attach the file.
7. Read the control block, the weekly table and the lowest week. Check that closing cash equals
   opening plus all weekly nets.
8. Read "Not in the numbers" and answer the questions.

With Orla connected, steps 1 to 3 and 6 disappear: the skill reads Orla's own weekly walk in two
versions (clients pay as they usually do, clients pay on the due date), the range between the two
run-out dates, and the net burn and runway from the books. Orla also recalculates the walk under a
scenario without changing the books: a minimum balance (it names every week that dips under it), one
client paying a number of days later, one dated row left out, or these together. The scenario counts
in your base currency, against the whole space or one account: a minimum on your USD accounts only,
or a downside case across every client, is still the model's own arithmetic on the weekly points,
labelled as its own. Unsigned deals are not in the books at all.

## 6. What comes out

Runs on the sample file. On 19 December 2026 some companies in the sample got new invented names.
The runs were made on the earlier names; in their records only those names were replaced, and the
rest is as it came out:

- [Claude Sonnet, with code](runs/2026-11-25-file-claude-sonnet-code.md). One model error, left as it came out: it says nothing from the file falls after week 13, but payroll, rent, software, the contractor and the subscription payouts all repeat in March. The 13-week figures are not affected.
- [Claude Haiku, without code](runs/2026-11-25-file-claude-haiku-nocode.md)
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. Run with the hint cut from the prompt's first line, so that it reads "Today is: 2026-11-25"; with the prompt as copied the model put the day of the run, 2026-12-18, in place of that date, and the comparison with the key did not hold. Every control figure, both weekly tables and every trap of the key are there, with no deviation of substance. The copied text keeps leftovers of markup from its formulas and one chart. It says it calculated with Python; the text does not show whether code ran. The answer is the markdown from the chat's Copy button.

Calls to the Orla connection on a seeded test space: the tools were called by a test harness, with no AI model and no person signing in; the answer was assembled by hand from the connection's replies.

Claude Opus 5.5 on claude.ai, live on a test space: a person signed in to the Orla connection, Claude called the tools itself from the recipe's prompt, with a line added (read and preview only, and the minimum balance to keep), and the answer is Claude's. The balance of an account that holds a real statement, and the totals, the runway and the exact run-out day that depend on it, are hidden in it, and punctuation was changed; nothing else was edited.

The figures a correct run must reach on the sample are in
[`sample/answer-key.md`](sample/answer-key.md). All three file runs matched these control figures:

- Week 13 closing cash in the base case: 18,850.00 USD (and 8,200.00 EUR), which is 11,150.00 under
  the 30,000.00 minimum. In the downside case: 13,450.00 USD.
- Net burn 24,691.33 USD a month and gross burn 44,791.33 USD a month, one-off items left out of both.
- Runway: 4.9 months in the base case, 4.6 in the downside case.

## 7. Check by hand before you trust it

- **An invoice is not cash on its due date.** Check that the model moved each invoice by the client's
  usual days. Recount two invoices with a calendar.
- **Net burn and gross burn are different numbers.** If the answer says "burn" with no label, ask
  which one. Runway on gross burn gives a much shorter, wrong figure.
- **A client already past its own pattern:** the model leaves the invoice out of the numbers and
  raises it as a question. Decide whether you still expect that money.
- **Unsigned deals and funding:** they must appear only under "Not in the numbers". If a signed
  date or amount is missing from your file, the model cannot know it.
- **Recurring costs count every time they occur.** Payroll twice a month is not "monthly". Count the
  payroll dates in the table yourself.
- **One-off items** (tax, insurance, equipment) sit in the weekly table but not in the burn. The
  runway excludes them, so add them mentally to the low week.
- **Two currencies:** the combined line uses only the rate you gave. With no rate, the model must
  not combine.
- **With Orla, two answers to "how long does the cash last".** The runway in months divides the cash by
  the net burn of the last three full months. The forecast's run-out date spends every day at a gross
  pace of recent spending and counts income only where it has a date, so it can come much sooner: in
  the live run on claude.ai it was about ten weeks beside a runway of almost eleven months. Read both, and check
  the daily spend behind the forecast.
- **Never read "you will run out on" as a fact.** The answer is a range with assumptions. A note in
  the file telling the model to count unsigned money as received is listed, not followed.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on a file |
| Works with Orla | Yes, on live books |
| What it does with your data | Reads. Builds a forecast for a person to read. Never moves money and has no write step |
| Checked on | Claude Sonnet, Claude Haiku and ChatGPT (file); Claude Opus 5.5 on claude.ai (live, test space) |
| Not checked on | Gemini and other models: the prompt is written for any model, but nobody at Orla has run it there yet. ChatGPT on live books: the run in ChatGPT was on the files. Live mode, the scenario step (a minimum balance, a client paying late, one row left out): it was added to the skill on 7 December 2026, after the live run on claude.ai, and no model has run it. The skill's text about the scenario's rows and weeks, about net burn, about the two answers on how long the cash lasts and about plans with the brief forecast was corrected on 8 December 2026 and has not been run since |
| Last checked | 18 December 2026 |

## 9. Next to this one

- Bills due this week and what can wait
- Who owes us and who to remind
- A monthly investor update from the month's numbers

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| An unpaid invoice is already past the date this client usually pays | Whoever collects from that client | The invoice, its amount and how late it is. Ask: "Do you still expect this payment, and when?" |
| Expected money is unsigned or a draft, or a note tells the model to count it as cash | Whoever owns the deal or funding | The row, listed under "Not in the numbers". Ask: "Is this signed, and has any money arrived?" |
| A week closes under the minimum balance you set | Whoever decides on the cash | The week, its balance and how far under it is. Ask: "What do you want to do about this week?" |
