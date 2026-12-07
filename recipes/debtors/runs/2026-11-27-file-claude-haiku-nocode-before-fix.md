Run: file mode, Claude Haiku, no code execution, 2026-11-27 (the prompt's today: 2026-11-25). Prompt with the not-due-yet total per currency (owner's decision 27.11.2026).

Control block
- Rows in file: 14
- Rows counted as overdue: 8
- Rows not due yet: 2 (INV-1058, INV-1059)
- Rows left out: 4 (paid: INV-1044, INV-1050; draft: INV-1060, no due date in file; credit: CN-0007, not applied)
- Overdue total per currency: USD 30,800.00; EUR 6,750.00 (gross, CN-0007 not netted)
- Check: 8 + 2 + 4 = 14. Today taken as 2026-11-25 from the prompt.
- Columns used: invoice_number, client, contact_email, due_date, amount, currency, paid_amount, status, last_reminder_date, notes. All expected columns are present. Days late = calendar days from due date to 2026-11-25, counted by hand.

Overdue by client (largest and oldest first, no currency conversion)

| # | Invoice | Client | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|---|---|
| 1 | INV-1038 | Marlow & Reyes Architects | USD 12,600.00 | 2026-09-14 | 72 | 2026-10-01 | Disputed: line 3 (extra revision round). No reminder. Settle the dispute first. See question 3. |
| 2 | INV-1041 | Kestrel Freight Ltd | USD 8,400.00 | 2026-09-27 | 59 | 2026-10-20 | Unapplied credit CN-0007 (-400). Reconcile first, write to client after. Then firm reminder asking for a payment date, and phone them this week (over 30 days). |
| 3 | INV-1047 | Kestrel Freight Ltd | USD 3,150.00 | 2026-10-30 | 26 | none | Same client, same hold as INV-1041. Then firm reminder asking for a payment date. |
| 4 | INV-1033 | Harbor Lane Design | USD 1,250.00 | 2026-08-19 | 98 | 2026-10-01 | Two reminders (1 Sep, 1 Oct), no reply. Stop repeating the email: phone call and a second, more senior contact. Escalation note below. Over 90 days: flagged for your decision. |
| 5 | INV-1049 | Osprey Robotics GmbH | EUR 6,750.00 | 2026-11-04 | 21 | none | Firm reminder asking for a payment date. Draft below. |
| 6 | INV-1052 | Juniper Dental Group | USD 2,700.00 (4,200 less 1,500 paid) | 2026-10-31 | 25 | 2026-11-10 | Partial payment received 12 Nov. Client promised the rest by month end. No reminder today. Check on 2026-12-01. |
| 7 | INV-1055 | Tidewater Events | USD 1,980.00 | 2026-11-19 | 6 | none | Friendly reminder, assume it was missed. Draft below. |
| 8 | INV-1056 | "kestrel freight" (name variant, see question 1) | USD 720.00 | 2026-11-24 | 1 | none | Friendly reminder by the ladder, but held until question 1 is answered. |

Kestrel Freight Ltd client totals (CN-0007 unapplied, not netted):
- Overdue invoices: USD 11,550.00
- With CN-0007 (-400): USD 11,150.00
- Without CN-0007: USD 11,550.00

Aging per currency (overdue invoices, still owed)

| Bucket | USD | EUR |
|---|---|---|
| 1-30 days | 8,550.00 (INV-1047, 1052, 1055, 1056) | 6,750.00 (INV-1049) |
| 31-60 days | 8,400.00 (INV-1041) | 0.00 |
| 61-90 days | 12,600.00 (INV-1038) | 0.00 |
| Over 90 days | 1,250.00 (INV-1033) | 0.00 |
| Total | 30,800.00 | 6,750.00 |

Not due yet (per currency)
- INV-1058, Lumen Bakery Co, USD 950.00, due 2026-12-03
- INV-1059, Juniper Dental Group, USD 4,200.00, due 2026-12-10
- Total: USD 5,150.00; EUR 0.00
- Left out: INV-1044 and INV-1050 (paid), INV-1060 (draft, due date "no data"), CN-0007 (credit, not an overdue invoice, see client totals above).

Reminder drafts (only clients with a reminder today, plus the escalation note)

Draft 1: Osprey Robotics GmbH
Subject: Overdue: INV-1049, EUR 6,750.00 still owed
To: rechnung@ospreyrobotics.example

Hello,

Our records show this invoice is overdue:
- Invoice: INV-1049
- Still owed: EUR 6,750.00
- Due date: 2026-11-04
- Days late: 21

[payment link or bank details]

Please reply with the date the payment will be sent. If you have already paid, please reply with the payment reference so we can match it.

Thank you,
[Your name]

Draft 2: Tidewater Events
Subject: Overdue: INV-1055, USD 1,980.00 still owed
To: finance@tidewaterevents.example

Hello,

We assume this invoice was missed:
- Invoice: INV-1055
- Still owed: USD 1,980.00
- Due date: 2026-11-19
- Days late: 6

[payment link or bank details]

Is anything holding the payment up? Please reply with the date the payment will be sent. If you have already paid, please reply with the payment reference so we can match it.

Thank you,
[Your name]

Draft 3: Escalation note, Harbor Lane Design (not a reminder email; adapt before use)
Subject: Overdue: INV-1033, USD 1,250.00 still owed
To: hello@harborlane.example; senior contact: no contact on file

Hello,

Two earlier reminders (1 September and 1 October) about the invoice below have not been answered:
- Invoice: INV-1033
- Still owed: USD 1,250.00
- Due date: 2026-08-19
- Days late: 98

[payment link or bank details]

We would like to speak with you by phone this week. Please reply with a time that suits you, or with the date the payment will be sent.

Thank you,
[Your name]

Held, no draft today
- Kestrel Freight Ltd (INV-1041, INV-1047): reconcile CN-0007 first, nothing written to the client until then.
- "kestrel freight" (INV-1056): same hold, plus the name question.
- Marlow & Reyes (INV-1038): disputed, no reminder.
- Juniper Dental (INV-1052): promise not yet passed, no reminder until 2026-12-01.

Questions for you and what I could not work out from the file
1. Is "kestrel freight" (INV-1056) the same company as Kestrel Freight Ltd? Same email domain (ap@kestrelfreight.example), one spelling shorter. Shown separately until you answer.
2. Apply credit CN-0007 (-400 USD, against INV-1041, not applied yet)? If applied, Kestrel Freight Ltd owes USD 11,150.00; if not, USD 11,550.00.
3. Marlow & Reyes (INV-1038): the notes say the client disputes line 3 (extra revision round). The file has no line amounts and no record of whether the extra round was agreed. What do you want to do about line 3? A reminder dated 2026-10-01 is logged, though the dispute is noted; please check that it was not sent in error.
4. Harbor Lane Design (INV-1033) is 98 days late, flagged for your decision. The file has no senior contact, so the escalation note needs a name and email from you.
5. Kestrel Freight Ltd (INV-1041): the file shows one reminder date (2026-10-20). If there were two reminders, the escalation path applies. Please confirm how many were sent.
6. Juniper Dental (INV-1052): I read "month end" as 2026-11-30 and set the check for 2026-12-01. Please confirm.
7. Osprey Robotics (INV-1049): INV-1044 was paid for the same amount (EUR 6,750.00). Please confirm INV-1049 is a separate invoice and not a duplicate.
8. Blank values: INV-1060 has no due date ("no data"). CN-0007 has no due date ("no data"). Neither is overdue, so they do not change the totals.
