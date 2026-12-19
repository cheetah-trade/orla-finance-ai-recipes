Run: file mode, Claude Sonnet, with code execution, 2026-12-14 (the prompt's today: 2026-11-25).

**Columns used.** All expected columns are present under these names: invoice_number = invoice number, client, contact_email = contact email, issue_date, due_date, amount, currency, paid_amount = amount paid, status, last_reminder_date = date of last reminder, notes. Nothing is missing. Statuses in the file: sent, paid, partial, draft, credit. Days late, still owed and totals were computed with code.

## 1. Control block

- Rows in the file: 14
- Counted as overdue: 8 (INV-1033, INV-1038, INV-1041, INV-1047, INV-1049, INV-1052, INV-1055, INV-1056)
- Not due yet: 2 (INV-1058, INV-1059)
- Left out: 4
  - INV-1044: paid in full
  - INV-1050: paid in full
  - INV-1060: draft, due date no data
  - CN-0007: credit note, not an invoice (see Kestrel Freight below)
- Check: 8 + 2 + 4 = 14.
- Overdue total still owed: USD 30,800.00; EUR 6,750.00.

## 2. Overdue by client

Ordered by days late on the oldest overdue invoice.

| Client / invoice | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| **Harbor Lane Design** INV-1033 (status: sent) | USD 1,250.00 | 2026-08-19 | 98 | 2026-10-01 (notes: two reminders, 1 Sep and 1 Oct, no reply) | Your call. Two reminders unanswered and over 90 days late: no third email. Phone them this week, find a second, more senior contact, use the escalation note in section 5. |
| **Marlow & Reyes Architects** INV-1038 (sent) | USD 12,600.00 | 2026-09-14 | 72 | 2026-10-01 | Disputed (line 3, extra revision round): no reminder. Next step is to settle the dispute. I need from you: whether the extra round was agreed, any approval or scope paper, and whether you will keep, reduce or drop line 3. The line 3 amount is not in the file. |
| **Kestrel Freight Ltd** INV-1041 (sent) | USD 8,400.00 | 2026-09-27 | 59 | 2026-10-20 | Reconcile first: CN-0007 (USD -400.00) is against this invoice and not applied. Nobody writes to the client until you decide. After that: firm reminder plus "phone them this week". |
| Kestrel Freight Ltd INV-1047 (sent) | USD 3,150.00 | 2026-10-30 | 26 | no data | Same hold. Then firm reminder asking for a payment date, phone this week (the client is over 30 days late on INV-1041). |
| *kestrel freight* (lower case, same email) INV-1056 (sent) | USD 720.00 | 2026-11-24 | 1 | no data | Possibly the same client (see questions). Shown next to Kestrel Freight Ltd, not merged. Held with it. |
| **Juniper Dental Group** INV-1052 (partial) | USD 2,700.00 (4,200.00 minus 1,500.00 paid) | 2026-10-31 | 25 | 2026-11-10 | Notes: client paid 1,500 on 12 Nov and promised the rest by month end. No reminder today. Check on 2026-12-01. When writing: thank them for the part, ask only for the rest. |
| **Osprey Robotics GmbH** INV-1049 (sent) | EUR 6,750.00 | 2026-11-04 | 21 | no data | Firm reminder asking for a payment date (draft below). Not yet over 30 days, so no phone call. |
| **Tidewater Events** INV-1055 (sent) | USD 1,980.00 | 2026-11-19 | 6 | no data | Friendly reminder, assume it was missed (draft below). |

**Kestrel Freight, with and without the credit note.** CN-0007 is listed here and is not applied.

| | Kestrel Freight Ltd only | Together with "kestrel freight" |
|---|---|---|
| Overdue without CN-0007 | USD 11,550.00 | USD 12,270.00 |
| Overdue with CN-0007 (-400.00) | USD 11,150.00 | USD 11,870.00 |

Should CN-0007 be applied to INV-1041? I have not netted it anywhere above.

## 3. Aging per currency

| Bucket | USD | EUR |
|---|---|---|
| 1-30 days | 8,550.00 (INV-1047 3,150; INV-1052 2,700; INV-1055 1,980; INV-1056 720) | 6,750.00 (INV-1049) |
| 31-60 days | 8,400.00 (INV-1041) | 0.00 |
| 61-90 days | 12,600.00 (INV-1038) | 0.00 |
| over 90 days | 1,250.00 (INV-1033) | 0.00 |
| Total | 30,800.00 | 6,750.00 |

Gross, before any credit note.

## 4. Not due yet

| Invoice | Client | Still owed | Due date | Days to due |
|---|---|---|---|---|
| INV-1058 | Lumen Bakery Co | USD 950.00 | 2026-12-03 | 8 |
| INV-1059 | Juniper Dental Group | USD 4,200.00 | 2026-12-10 | 15 |

Total not due yet: USD 5,150.00 (no EUR).

## 5. Drafts

Nothing has been sent. No drafts for Harbor Lane (escalation instead), Marlow (dispute), Kestrel (reconcile first) and Juniper (promise date not passed).

**Draft 1: Osprey Robotics GmbH**
To: rechnung@ospreyrobotics.example
Subject: Overdue: INV-1049, EUR 6,750.00

Hello,

Our records show this invoice is still open:

- INV-1049: EUR 6,750.00 still owed, due 2026-11-04, 21 days late

[payment link or bank details]

Please pay it, or reply with the date the payment will go out. If you have already paid, please let us know and ignore this note.

Thank you,
[your name]

**Draft 2: Tidewater Events**
To: finance@tidewaterevents.example
Subject: Overdue: INV-1055, USD 1,980.00

Hello,

This may have slipped through. Our records show:

- INV-1055: USD 1,980.00 still owed, due 2026-11-19, 6 days late

[payment link or bank details]

Could you pay it, or tell us the date the payment will go out? Is anything holding it up? If you have already paid, please reply and ignore this note.

Thank you,
[your name]

**Escalation note: Harbor Lane Design (INV-1033), to adapt**
Contact on file: hello@harborlane.example. Second, more senior contact: no data.

Hello [name],

I am writing to you directly about INV-1033 for USD 1,250.00, due 2026-08-19 and now 98 days late. We sent reminders on 1 September and 1 October and have not had a reply. I would like to understand what is holding it up and agree a payment date. Could we speak this week? [your number]

[your name]

Marked "Your call": the decision on what happens next with this client is yours. I propose none.

## 6. Questions for me and what I could not work out

1. **Is "kestrel freight" (INV-1056, USD 720.00) the same company as "Kestrel Freight Ltd"?** Same email, name spelled differently and in lower case. Until you answer I show them side by side and do not merge.
2. **Apply CN-0007 (USD -400.00) to INV-1041?** Held until you answer. It also blocks the Kestrel reminders.
3. **Marlow & Reyes, INV-1038:** which amount is line 3, and what do you want to do with the dispute? The file has no breakdown.
4. **Juniper Dental, INV-1052:** the note says "by month end". I read that as 2026-11-30 and set the check for 2026-12-01. Confirm. Also, the note puts the 1,500 payment on 12 Nov, after the last reminder (10 Nov): please confirm it is matched to INV-1052.
5. **Harbor Lane:** there is no second contact in the file. Who is the senior person, if you know of one?
6. **Not in the file:** CN-0007 and INV-1060 have no due date (INV-1060 is a draft and left out). INV-1041 is Kestrel's oldest invoice and was reminded once; its reminder dates beyond 2026-10-20 are not in the file.
