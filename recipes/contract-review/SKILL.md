---
name: orla-recipe-contract-review
description: "Reads contracts for the payment term, automatic renewal, the notice period and how notice must be given, and computes the last day to give notice and how many days are left, with every term quoted from its clause. Works on any contract the person attaches; on live books through the Orla MCP connection it also compares what Orla holds for a client contract (payment days, end date, rates) and for a supplier contract (renewal date, notice, last day to say no, amount) with the paper. Use when the user asks when a contract renews, how to get out of a contract, the notice deadline, the payment terms of a contract, or to check a contracts register. It gives no legal advice."
---

# Read a contract for payment terms, automatic renewal and the last day to cancel

It reads, quotes and computes dates. It never sends a notice, never cancels, signs or changes a
contract, and never says whether a clause is enforceable.

## Pick the mode

1. Ask for the contracts and their amendments as files: the wording is the source of every answer,
   and the Orla connection does not hand over a contract's text.
2. Call `orla_whoami`. If the Orla tools are there and a space is in reach, also compare **client
   contracts** and **supplier contracts** with what Orla holds for them (below). Client contracts
   are the ones the space bills under; supplier contracts are the ones it pays under, kept on the
   Bills page (Contracts). If there are no Orla tools, skip that comparison: the files are enough
   for the recipe.
3. Ask for today's date if the person did not give it. Then follow `prompt.md` in this folder word
   for word for every contract.

## Live books, for client contracts

All calls take the `space_id` from `orla_whoami`. If more than one business space is in reach, ask
which one.

1. `orla_list_contracts`, with `q` set to the client's name, for each client contract the person
   attached. If two come back, show both and ask which one; never pick one yourself. If none comes
   back, say Orla holds no contract for that client.
2. `orla_get_contract` for each one. Compare with the paper, field by field:
   - `terms.due_days` against the contract's payment term;
   - `starts_on` and `ends_on` against the contract's term;
   - `terms.rates`, `terms.lines` and `amount_per_period` against the contract's prices;
   - `currency` against the contract's currency;
   - `pending_amendment`: a change in Orla waiting to be confirmed.
3. List every difference as "Orla holds" against "the contract says", with the clause. A difference
   in payment days means Orla's reminders and due dates follow the wrong term: the person corrects
   the contract in Orla themselves (`open_in_orla`).

## Live books, for supplier contracts

1. `orla_list_supplier_contracts`, with `q` set to the supplier's name, for each supplier contract
   the person attached. If two come back, show both and ask which one; never pick one yourself. If
   none comes back, say Orla holds no contract with that supplier: the person adds it on the Bills
   page, and Orla then reminds them before the last day to say no.
2. Compare with the paper, field by field:
   - `renews_on` against the renewal date your reading of the paper gives;
   - `notice_days` against the notice clause;
   - `notice_deadline` against the last day to give notice you computed: if they differ, give both
     and say which input differs; `days_left` is counted on the space's own day;
   - `auto_renews` against the automatic renewal clause;
   - `amount`, `currency` and `term_months` against the contract's price and term.
   Orla does not keep which of its fields the paper stated and which were filled in when the
   contract was set up, so every field is checked against the paper, none is taken as read from it.
3. Say `answer` as it is: `open` (nobody answered for this term), `renewing`, `not_renewing` (Won't
   renew: Orla ends its planned payments at the renewal date) or `ended`. With `open` and the last
   day near, say the date first. Answering for the term and telling the supplier are the person's,
   on the row in Orla (`open_in_orla`); `orla_get_supplier_contract` with the id shows the planned
   payments the contract is the reason for.
4. List every difference as "Orla holds" against "the contract says", with the clause. A wrong
   renewal date or notice means Orla reminds the person on the wrong day: they correct it in Orla.

Stop there. That is the end of the recipe.

## What the connection does not show

- The text of a contract, its renewal and notice clauses: they come from the person's files.
- Which supplier contract fields came from the paper and which were filled in when it was set up.
- Supplier contracts tied to planned payments on an account hidden from the person, or all of them
  when the Bills section is hidden from them.
- Changing a contract in Orla: only the person, on its page.

## Never

- Never send, draft as sent, or schedule a notice of non-renewal or termination.
- Never change, end or amend a contract in Orla, and never answer "Renew" or "Won't renew" for it.
- Never say whether a clause is valid or enforceable, or what a missed deadline costs. Send the
  person to a lawyer with the facts.
