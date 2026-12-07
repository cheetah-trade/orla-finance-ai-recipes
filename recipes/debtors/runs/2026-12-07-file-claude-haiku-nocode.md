Run: file mode, Claude Haiku, no code execution, 2026-12-07 (the prompt's today: 2026-11-25). Prompt with the rule for invoice and bill statuses it does not know.

# Weekly receivables review

Today: 2026-11-25 (taken from the first line of your message). Nothing was sent and nobody was contacted. Every text below is a draft for you.

## 1. Control block

- Rows in the file: 14
- Rows counted as overdue: 8 (INV-1033, INV-1038, INV-1041, INV-1047, INV-1049, INV-1052, INV-1055, INV-1056)
- Rows not due yet: 2 (INV-1058, INV-1059)
- Rows left out: 4
  - paid: 2 (INV-1044, INV-1050)
  - draft: 1 (INV-1060, also has no due date)
  - credit, not applied: 1 (CN-0007, also has no due date)
  - nothing owed: 0
  - no due date: 2 rows in total (INV-1060, CN-0007)
- Check: 8 + 2 + 4 = 14
- Overdue total per currency: **USD 30,800.00** and **EUR 6,750.00**. The credit note (-400 USD) is not netted.

Columns used: invoice_number = invoice number; client = client; contact_email = contact email; issue_date = issue date; due_date = due date; amount = amount; currency = currency; paid_amount = amount paid; status = status; last_reminder_date = date of last reminder; notes = notes. All expected columns were present, so no column is missing. Statuses in the file: sent, paid, partial, draft, credit.

## 2. Working table (one row per invoice, so you can check each figure)

Days late = 2026-11-25 minus due date.

| # | Invoice | Client (as in file) | Status | Cur | Amount | Paid | Still owed | Due | Days late | Outcome |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | INV-1033 | Harbor Lane Design | sent | USD | 1,250.00 | 0.00 | 1,250.00 | 2026-08-19 | 98 | overdue |
| 2 | INV-1038 | Marlow & Reyes Architects | sent | USD | 12,600.00 | 0.00 | 12,600.00 | 2026-09-14 | 72 | overdue |
| 3 | INV-1041 | Kestrel Freight Ltd | sent | USD | 8,400.00 | 0.00 | 8,400.00 | 2026-09-27 | 59 | overdue |
| 4 | INV-1044 | Osprey Robotics GmbH | paid | EUR | 6,750.00 | 6,750.00 | 0.00 | 2026-10-10 | n/a | left out: paid |
| 5 | INV-1047 | Kestrel Freight Ltd | sent | USD | 3,150.00 | 0.00 | 3,150.00 | 2026-10-30 | 26 | overdue |
| 6 | INV-1049 | Osprey Robotics GmbH | sent | EUR | 6,750.00 | 0.00 | 6,750.00 | 2026-11-04 | 21 | overdue |
| 7 | INV-1050 | Tidewater Events | paid | USD | 2,400.00 | 2,400.00 | 0.00 | 2026-11-05 | n/a | left out: paid |
| 8 | INV-1052 | Juniper Dental Group | partial | USD | 4,200.00 | 1,500.00 | 2,700.00 | 2026-10-31 | 25 | overdue |
| 9 | INV-1055 | Tidewater Events | sent | USD | 1,980.00 | 0.00 | 1,980.00 | 2026-11-19 | 6 | overdue |
| 10 | INV-1056 | kestrel freight | sent | USD | 720.00 | 0.00 | 720.00 | 2026-11-24 | 1 | overdue (name variant, see questions) |
| 11 | INV-1058 | Lumen Bakery Co | sent | USD | 950.00 | 0.00 | 950.00 | 2026-12-03 | n/a | not due yet (8 days to due) |
| 12 | INV-1059 | Juniper Dental Group | sent | USD | 4,200.00 | 0.00 | 4,200.00 | 2026-12-10 | n/a | not due yet (15 days to due) |
| 13 | INV-1060 | Lumen Bakery Co | draft | USD | 430.00 | 0.00 | 430.00 | no data | n/a | left out: draft, no due date |
| 14 | CN-0007 | Kestrel Freight Ltd | credit | USD | -400.00 | 0.00 | -400.00 | no data | n/a | left out: credit, not applied |

Overdue USD: 1,250.00 + 12,600.00 + 8,400.00 + 3,150.00 + 2,700.00 + 1,980.00 + 720.00 = 30,800.00
Overdue EUR: 6,750.00

## 3. Overdue by client (largest and oldest first)

Notes override the ladder. Where two rules meet, both are shown.

### 1. Marlow & Reyes Architects (USD 12,600.00, 72 days late)

| Invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1038 | 12,600.00 USD | 2026-09-14 | 72 | 2026-10-01 | Dispute: no reminder. Settle the dispute on line 3 (extra revision round). See questions. |

Note: the 60-day rule (phone call and senior contact) would also apply on days late, but the dispute note takes priority. I did not apply it; please confirm.

### 2. Kestrel Freight Ltd (USD 11,550.00 as named, 59 and 26 days late; 11,150.00 with the credit)

| Invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1041 | 8,400.00 USD | 2026-09-27 | 59 | 2026-10-20 | Unapplied credit CN-0007 (-400.00 USD) is against this invoice. Reconcile first. No email to the client until then. |
| INV-1047 | 3,150.00 USD | 2026-10-30 | 26 | none on file | Same client, same reconcile step first. |

Client total as named: 11,550.00 USD without the credit; 11,150.00 USD with it (not applied yet).
After reconciling: a firm reminder asking for a payment date, and phone them this week (59 days late). No draft is written today, because the reconcile step comes first.

### 3. Harbor Lane Design (USD 1,250.00, 98 days late, oldest debt in the file)

| Invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1033 | 1,250.00 USD | 2026-08-19 | 98 | 2026-10-01 | Two reminders (1 Sep, 1 Oct) with no reply: stop emailing. Phone the client this week and contact a second, more senior person. Escalation note below. **More than 90 days late: flagged for your decision.** |

Escalation note draft (for you to adapt):

> Subject: Invoice INV-1033 for 1,250.00 USD still unpaid
>
> Hello,
>
> Invoice INV-1033 for 1,250.00 USD, due 19 August 2026, is now 98 days late. We sent reminders on 1 September and 1 October and have not yet had a reply or payment. Could you please pass this to the person who handles payments, so that we can agree a payment date this week?
>
> [senior contact: no contact on file]

### 4. Osprey Robotics GmbH (EUR 6,750.00, 21 days late)

| Invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1049 | 6,750.00 EUR | 2026-11-04 | 21 | none on file | Firm reminder asking for a payment date (draft below). |

INV-1044 (6,750.00 EUR) is paid and is not in this list.

### 5. Juniper Dental Group (USD 2,700.00, 25 days late)

| Invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1052 | 2,700.00 USD (4,200.00 less 1,500.00 paid on 12 Nov) | 2026-10-31 | 25 | 2026-11-10 | The client promised the rest by month end. No reminder today. Check on 1 December 2026, the day after 30 November (see questions). |

INV-1059 (4,200.00 USD) is not due yet. It is not part of this step.

### 6. Tidewater Events (USD 1,980.00, 6 days late)

| Invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1055 | 1,980.00 USD | 2026-11-19 | 6 | none on file | Friendly reminder (draft below). |

INV-1050 (2,400.00 USD) is paid and is not in this list.

### 7. "kestrel freight" (USD 720.00, 1 day late). Kept separate, see questions.

| Invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1056 | 720.00 USD | 2026-11-24 | 1 | none on file | Same email domain and address as Kestrel Freight Ltd. Reconcile with Kestrel first, then a friendly reminder if it is still unpaid. No draft today. |

## 4. Aging per currency (days late)

| Bucket | USD (count, owed) | EUR (count, owed) |
|---|---|---|
| 1-30 days | 4 (INV-1047, INV-1052, INV-1055, INV-1056): 8,550.00 | 1 (INV-1049): 6,750.00 |
| 31-60 days | 1 (INV-1041): 8,400.00 | 0 |
| 61-90 days | 1 (INV-1038): 12,600.00 | 0 |
| Over 90 days | 1 (INV-1033): 1,250.00 | 0 |
| **Total overdue** | **8 overdue invoices**: 30,800.00 | **1 overdue invoice**: 6,750.00 |

Overdue total with no credit netted: USD 30,800.00. Credit CN-0007 (-400.00 USD) is not applied.

## 5. Not due yet (total per currency)

- INV-1058 Lumen Bakery Co: 950.00 USD, due 2026-12-03
- INV-1059 Juniper Dental Group: 4,200.00 USD, due 2026-12-10
- **Total not due yet: USD 5,150.00. EUR: none.**

## 6. Drafts

Only clients who get a reminder today. Marlow & Reyes, Kestrel (both names), Juniper and Harbor Lane get no reminder today; their steps are in section 3.

### Draft A: Tidewater Events (friendly reminder)

To: finance@tidewaterevents.example
Subject: overdue: INV-1055, 1,980.00 USD still owed

Hello,

Our records show invoice INV-1055 is now overdue.

- Invoice: INV-1055
- Amount still owed: 1,980.00 USD
- Due date: 19 November 2026
- Days late: 6

[payment link or bank details]

Is anything holding the payment up? Please pay the amount above, or reply with the date the payment will go out. If you have already paid, please reply and let us know, so we can match it.

Thank you,
[your name]

### Draft B: Osprey Robotics GmbH (firm reminder, asks for a payment date)

To: rechnung@ospreyrobotics.example
Subject: overdue: INV-1049, 6,750.00 EUR still owed

Hello,

Invoice INV-1049 is now overdue.

- Invoice: INV-1049
- Amount still owed: 6,750.00 EUR
- Due date: 4 November 2026
- Days late: 21

[payment link or bank details]

Please pay this invoice, or reply with the date the payment will go out. If you have already paid, please reply and let us know, so we can match it.

Thank you,
[your name]

## 7. Questions for you and things I could not work out from the file

1. **Kestrel Freight Ltd vs "kestrel freight" (INV-1056):** same contact email (ap@kestrelfreight.example), same domain, and the name differs only by case and "Ltd". Are these one company? Until you answer, I show them separately, and I have not merged them.
2. **Credit note CN-0007 (-400.00 USD) against INV-1041:** do you want it applied? If yes, Kestrel Freight Ltd becomes 11,150.00 USD overdue instead of 11,550.00 USD, and I can then draft the Kestrel reminders.
3. **Harbor Lane INV-1033 (98 days late):** over 90 days, so this one is yours to decide. I did not propose a decision.
4. **Marlow & Reyes INV-1038:** the file says only "client disputes line 3 (extra revision round)". It does not give the amount of line 3, the reason, or what evidence exists. What do you need from me to settle it?
5. **Juniper INV-1052:** the note says "by month end". I read that as 30 November 2026 and set the check for 1 December 2026. Please confirm the date.
6. **Reminder counts:** the file gives only the date of the last reminder, not how many were sent. I treated INV-1041, INV-1033 and INV-1038 as already reminded. For INV-1047, INV-1049, INV-1052, INV-1055 and INV-1056 there is no reminder date, so I treated them as not reminded yet.
7. **INV-1060 Lumen Bakery Co (430.00 USD):** a draft with no due date. Left out. Do you want to set a due date?
8. **CN-0007:** has no due date, which is normal for a credit note, so I did not guess one.
9. **Payment links and bank details:** left as placeholders in every draft. Your name is left as [your name].
10. **Not checked:** I counted by hand, with no code, so the working table in section 2 is the check. Please verify it against your accounting system before sending anything.
