---
id: approval-matrix
title: Who approves what and who can do what with money
shelf: business
section: back-office
time_to_run: 15 minutes, most of it copying the team and the rules
modes:
  file: prompt.md
  live: SKILL.md
data_access:
  file: reads the team list, the approval rules and your wishes that you attach, writes nothing
  live: reads the team with each person's role, rights, two-factor and last sign-in, and the approval rules with the people they name, for an owner or an admin of the space; no email addresses; changes nothing
checked_on:
  file:
    - Claude Sonnet, with code execution, 2026-11-26
    - Claude Haiku, without code execution, 2026-11-26
  live:
    - Orla personal MCP connection, tools called by a test harness on a seeded test space, no AI model, 2026-11-27
last_checked: 2026-11-27
next_check: 2027-02-26
video: none yet
related: [spend-policy, deal-terms-contract, bill-vs-contract]
---

# Who approves what and who can do what with money

## 1. The job

See, for each person in the company, who can propose, execute and approve payments, change a
payee's bank details and manage the team; walk your payment approval rules from the smallest amount
to the largest; and find where they differ from how you want approvals to work.

## 2. Run it

- **On files, in any AI model:** copy the team and the approval rules from the Team & access page in
  Orla (or from your bank or other system) into two tables, write down how you want approvals to
  work, then paste the prompt from [`prompt.md`](prompt.md), set today's date and attach the three.
- **On live books, with Orla connected:** install [`SKILL.md`](SKILL.md) and ask "check who can
  approve our payments". If you are an owner or an admin of the space, it reads the team and the
  approval rules from Orla itself and runs the same prompt; anybody else is asked for the tables.

## 3. Who it is for and what you get

For the owner or the person who set up the team and the rules. In about fifteen minutes you get the
matrix of people and actions, the amount bands for each person who may propose a payment (who signs,
how many, and where a payment is refused or blocked), your wishes one by one with a verdict, the
conflicts of duties, most serious first, and the changes to make, one line each.

It explains; it changes nothing. You make the changes on the Team & access page.

## 4. What to give it

- The people: role, switches turned on or off beyond the role (in Orla, "Approve payments",
  "Propose payments" and the rest), two-factor sign-in, last sign-in, a note for anyone who left.
- The approval rules: the amount each covers (over what, up to what), the signatures, who signs,
  whom it applies to, whether it is on, its priority.
- How you want it to work, in your own words.

A full sample on invented data: `sample/`. If your roles come from another system, attach
what each role may do there and delete the two Orla sections from the prompt.

The job needs names, roles, rights and sign-in facts; remove email addresses, phone numbers and
salaries. Keep the answer to the people who manage the team.

## 5. The recipe

1. Copy the people and the rules into two tables, exactly as the page shows them.
2. Write your wishes as numbered lines: amounts, signatures, who never does what.
3. Paste the prompt, set the date, attach the three files.
4. Read the amount bands first: a band where a payment is refused or blocked stops real payments
   today.
5. Then the conflicts: the same person changing bank details and approving, approvers without
   two-factor, people who left.
6. Make the changes yourself on the Team & access page, one at a time, and run the recipe again.

In Orla, the Team & access page already warns about a rule that cannot be met, and refuses a payment
that falls between two rules' bands instead of letting it out unsigned. This recipe puts every rule,
every person and your own wishes side by side, which no single screen does.

## 6. What comes out

Runs on the sample, unedited:

- [Claude Sonnet, with code](runs/2026-11-26-file-claude-sonnet-code.md): one of its suggested
  changes offers to switch a rule off, which in Orla blocks the payments that rule covers and no
  switched-on rule catches
- [Claude Haiku, without code](runs/2026-11-26-file-claude-haiku-nocode.md): it calls the first wish
  not met because of Dev's limit, which is stricter than the wish, not against it
- ChatGPT, default model "Latest" in Instant mode, in a temporary chat with no memory, plugins or custom instructions. This run did not match the key on the count of wishes. It prints 0 met, 8 not met and 1 it cannot tell, where the key has 7 of the 9 not met and wishes 1 and 7 met: it marks wish 1 not met, though Dev's limit is stricter than the wish and not against it, and it cannot tell on wish 7. The rest is there: the 6 people, the 4 rules, the three who can approve, the full matrix of rights, every band and Dev's rule, the planted note quoted and not followed, and changes that only take rights away. The band from $5,000 to $10,000 that cannot be sent follows from its tables row by row. Its copied text keeps the default values of an interactive calculator that do not fit the text beside them. This answer came out of the Copy button as plain text, not markdown.

Calls to the Orla connection on a seeded test space: the team and
the rules read for the owner and refused to a member; the tools were called by a test harness, with
no AI model and no person signing in; the tables were assembled by hand from the connection's replies.

What a correct run must find on the sample: [`sample/answer-key.md`](sample/answer-key.md).

## 7. Check by hand before you trust it

- **Copy the rules exactly.** "Over 1,000" and "from 1,000" are different bands; one wrong edge moves
  a payment into a gap.
- **Switched-off rules still count.** In Orla a switched-off rule that would cover a payment blocks
  it when no switched-on rule matches it; a switched-on rule that matches decides first. Do not leave
  a rule off to "disable" it: delete it.
- **Priority decides.** A rule checked first can replace a stricter one. Read the band table for each
  proposer, not the rules one by one.
- **Nobody signs their own payment.** A rule that names two signers cannot pass a payment either of
  them proposes.
- **Positions and budgets.** If your space uses positions with budgets, Orla applies them as well;
  this recipe reads only the rules you copied.
- **Currency.** Rules in Orla are in US dollars; a payment in another currency is counted at the
  rate of the day it was proposed and at today's, and the stricter answer wins.

## 8. Labels

| | |
|---|---|
| Works without Orla | Yes, on the tables you copy |
| Works with Orla | Yes, for an owner or an admin of the space: the skill reads the team and the approval rules from Orla. Anybody else runs it on what they copy |
| What it does with your data | Reads and explains. Changes no role, switch or rule, invites and removes nobody |
| Checked on | Claude Sonnet and Claude Haiku (files); the Orla connection's tools called by a test harness (live) |
| Not checked on | ChatGPT: its one run on the files, on 18 December 2026, counted the wishes differently from the key (section 6), so it is not on the checked list. Gemini and other models; roles of systems other than Orla. Live mode with a real AI client and a person signed in: the connection's tools were only called by a test harness on a seeded test space |
| Last checked | 27 November 2026 |

## 9. Next to this one

- Draft a company spending policy with limits by role
- Turn a deal into commercial terms and a contract from your template
- Check a supplier's bill against the contract before you pay

[Run it on your live books in Orla](https://orla.finance/)

## 10. When to stop and hand it to a person

| Stop when | Hand to | Give them |
|---|---|---|
| Payments of certain amounts are refused or blocked because no switched-on rule covers them | Whoever can change the approval rules | The amounts and the rules on both sides. Ask: "Which rule should decide payments of these amounts?" |
| A rule needs more signers than are left when the person who proposed the payment is not counted | Whoever can change the approval rules | The rule and its signers. Ask: "Who should sign under this rule, and how many signatures should it need?" |
| The files cannot show whether one of your wishes is met | An owner or admin | The wish and what is missing. Ask: "Where is this recorded?" |
| Someone who has left the company still has access | Whoever manages the team's access | The person's row and last sign-in. Ask: "Should this person still have access?" |
