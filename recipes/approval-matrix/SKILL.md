---
name: orla-recipe-approval-matrix
description: "Checks who in a company can start, send and approve payments, change payees' bank details, book transactions and manage the team, walks the payment approval rules band by band for each proposer, and compares the result with how the owner wants approvals to work: rules that leave a band without a signature, rules that can never be met, switched-off rules that block payments, conflicts of duties, approvers without two-factor and leavers with access. On live books through the Orla MCP connection (owners and admins of the space): reads the team with each person's rights and the approval rules from Orla. On files: the team list and rules the person copies from Orla's Team & access page or another system. Use when the user asks who can approve payments, to check the approval matrix, segregation of duties, signing rules or limits by role. It changes nothing."
---

# Who approves what and who can do what

It reads and explains. It never changes a role, a right or a rule, never invites or removes anyone.

## Pick the mode

1. Call `orla_whoami`. If the Orla tools are there, a family or business space is in reach and the
   person is an owner or an admin of it, use **live books** (below). If more than one such space is
   in reach, ask which one.
2. If there are no Orla tools, or the person is not an owner or an admin of the space, use
   **files**: ask the person to copy the people (role, extra rights, two-factor, last
   sign-in) and the approval rules from the Team & access page in Orla, or from another system. If
   the connection answers that only an owner or an admin reads the team, say so and ask for the same
   tables, or ask an owner or admin to run the recipe.
3. Either way, ask how they want approvals to work, in their words, and for today's date if they
   did not give it. Then follow `prompt.md` in this folder word for word.

## Live books

All calls take the `space_id` from `orla_whoami`.

1. `orla_get_team_access`. Each member comes with `role`, `rights` (every permission key held now),
   `beyond_role` and `below_role` (the switches an owner turned on or off on Team & access),
   `two_factor`, `passkey`, `last_signed_in` and `joined_on`. Name rights by their labels from
   `rights_legend` ("Approve payments", not `payments.approve`). This is the people table of
   `prompt.md`. Waiting `invitations` are people who may join with that role: list them apart. When
   `invitations` is null, the reader does not hold the right to manage the team: say the invitations
   were not checked.
2. `orla_get_approval_rules`. The rules come in the order Orla checks them (`order`). Per rule:
   `switched_on`, the band `from_usd` and `up_to_usd`, `signatures`, `signers` (named people, or
   anyone holding the right to approve payments), `proposers` (named people, matched on their
   spending this month plus the payment, or anybody), `accounts`, `trusted_payees_only`,
   `sent_by_someone_who_did_not_sign`, `people_who_could_sign`. Orla's own warnings come as they
   are: `cannot_be_met`, `nobody_named` and the `note` of a switched-off rule. The first switched-on
   rule that matches a payment decides it; a switched-off rule blocks only what no switched-on rule
   matches. A band is more than `from_usd`, up to and including `up_to_usd`. In a family space the
   answer says approval rules are not used there: report that, not a table. A rule with
   `accounts_hidden_from_you` covers accounts this connection does not reach: say how many, and that
   the check of those accounts needs a connection that reaches them. This is the rules table of
   `prompt.md`.
3. If you want examples of the bands, `orla_get_payment_queue` shows the payments waiting for a
   signature now: who proposed each, the amount and who may sign. Never treat them as the rules.
4. Run `prompt.md` on these two tables and the person's wishes. Each finding names the person or the
   rule as Orla does, and the place to change it is Team & access (`open_in_orla`).

Stop there. That is the end of the recipe.

## What the connection does not show

- To anybody but an owner or an admin of the space: the team, its rights and the rules.
- Email addresses, and the invite link itself.
- Positions and their budgets, and what went out around the rules in the past.
- Changing a role, a right or a rule, inviting or removing a person: only an owner, on Team & access
  in Orla.

## Never

- Never change a role, a right or a rule, never invite or remove a person.
- Never suggest more rights than the person's own wishes say.
- Never name laws or audit standards; this is a check of the company's own wishes.
