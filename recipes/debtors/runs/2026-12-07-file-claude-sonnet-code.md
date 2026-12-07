Run: file mode, Claude Sonnet, with code execution, 2026-12-07 (the prompt's today: 2026-11-25). Prompt with the rule for invoice and bill statuses it does not know.

Computed with Python from receivables.csv. Today = 2026-11-25, as written in your message (the line says to replace it with today's date; I kept it because the file's dates fit it. Tell me if the real date is different and I will redo the counts).

**Columns used.** All expected columns are there under these names: invoice_number = invoice number, client, contact_email, issue_date, due_date, amount, currency, paid_amount = amount paid, status, last_reminder_date = date of last reminder, notes. Statuses in the file: sent, partial, paid, draft, credit. Empty values are shown as "no data".

## 1. Control block

| | Rows |
|---|---|
| Rows in the file | 14 |
| Counted as overdue | 8 (INV-1033, 1038, 1041, 1047, 1049, 1052, 1055, 1056) |
| Not due yet | 2 (INV-1058, INV-1059) |
| Left out | 4: INV-1044 paid, INV-1050 paid, INV-1060 draft (also no due date), CN-0007 credit note (no due date) |
| Check | 8 + 2 + 4 = 14 |

**Overdue total: USD 30,800.00 and EUR 6,750.00.** (Status of the overdue rows: sent for seven, "partial" for INV-1052.)

## 2. Overdue by client

Ordered by what to do first: largest amounts and oldest debts on top.

**Marlow & Reyes Architects** (accounts@marlowreyes.example), USD 12,600.00

| Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1038 | USD 12,600.00 | 2026-09-14 | 72 | 2026-10-01 | Disputed. No reminder. Settle the dispute first. |

Disputed: line 3, "extra revision round". I need from you: the line 3 amount (not in the file), whether the extra round was agreed with the client and where, and whether you want to hold or defend the line. The other lines are not marked as disputed, but the file does not say whether the client would pay them on their own.

**Kestrel Freight Ltd** (ap@kestrelfreight.example), USD 12,270.00 without the credit note

| Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1041 | USD 8,400.00 | 2026-09-27 | 59 | 2026-10-20 | Reconcile first (see below). Afterwards a firm reminder asking for a payment date, plus "phone them this week". |
| INV-1047 | USD 3,150.00 | 2026-10-30 | 26 | no data | Reconcile first, then a firm reminder asking for a payment date. |

Unapplied credit: CN-0007, USD -400.00, credit note against INV-1041, not applied yet. It is not an overdue invoice and I have not netted it. Client total without the credit: USD 11,550.00 (INV-1041 + INV-1047). With the credit: USD 11,150.00. Applying it would make INV-1041 USD 8,000.00. Question for you: apply the credit note to INV-1041? Nobody writes to the client until this is reconciled. No draft today.

**Kestrel name variant, shown next to the above, not merged:** "kestrel freight" (lower case, same email ap@kestrelfreight.example)

| Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1056 | USD 720.00 | 2026-11-24 | 1 | no data | Waiting for your answer on whether it is the same company. If yes, it joins the Kestrel reconciliation. |

If it is the same company, the Kestrel total is USD 12,270.00 without the credit and USD 11,870.00 with it.

**Harbor Lane Design** (hello@harborlane.example), USD 1,250.00

| Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1033 | USD 1,250.00 | 2026-08-19 | 98 | 2026-10-01 | More than 90 days late: flagged for your decision. Also two reminders (1 Sep and 1 Oct) with no reply, so no third copy of the same email: phone call and a second, more senior contact (no senior contact in the file: no data). Escalation note below. |

**Osprey Robotics GmbH** (rechnung@ospreyrobotics.example), EUR 6,750.00

| Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1049 | EUR 6,750.00 | 2026-11-04 | 21 | no data | Firm reminder asking for a payment date (draft below). INV-1044 (EUR 6,750.00) is paid and left out. |

**Juniper Dental Group** (billing@juniperdental.example), USD 2,700.00

| Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1052 | USD 2,700.00 (4,200.00 minus 1,500.00 paid) | 2026-10-31 | 25 | 2026-11-10 | The client paid 1,500 on 12 Nov and promised the rest by month end. That date has not passed: no reminder today. Check on 2026-12-01. When you do write, thank them for the 1,500 and ask only for the 2,700.00. |

**Tidewater Events** (finance@tidewaterevents.example), USD 1,980.00

| Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| INV-1055 | USD 1,980.00 | 2026-11-19 | 6 | no data | Friendly reminder, assume it was missed (draft below). INV-1050 is paid and left out. |

## 3. Aging per currency

| Bucket | USD | EUR |
|---|---|---|
| 1-30 days | 8,550.00 (INV-1047, 1052, 1055, 1056) | 6,750.00 (INV-1049) |
| 31-60 days | 8,400.00 (INV-1041) | 0.00 |
| 61-90 days | 12,600.00 (INV-1038) | 0.00 |
| Over 90 days | 1,250.00 (INV-1033) | 0.00 |
| Total | 30,800.00 | 6,750.00 |

CN-0007 (USD -400.00) is not in these figures.

## 4. Not due yet

| Invoice | Client | Still owed | Due | Status |
|---|---|---|---|---|
| INV-1058 | Lumen Bakery Co | USD 950.00 | 2026-12-03 (due in 8 days) | sent |
| INV-1059 | Juniper Dental Group | USD 4,200.00 | 2026-12-10 (due in 15 days) | sent |

Total not due yet: USD 5,150.00. No EUR.
Left out of this list: INV-1060 (draft, USD 430.00, no due date).

## 5. Drafts

Nothing has been sent. Two clients get a reminder today.

**Draft 1: Osprey Robotics GmbH**
To: rechnung@ospreyrobotics.example
Subject: Overdue: INV-1049, EUR 6,750.00

Hello,

Our records show this invoice is still open:

- INV-1049: EUR 6,750.00 still owed, due 2026-11-04, 21 days late

[payment link or bank details]

Please pay it, or reply with the date the payment will go out. If you have already paid, please reply and let us know so we can match it.

Thank you,
[your name]

**Draft 2: Tidewater Events**
To: finance@tidewaterevents.example
Subject: Overdue: INV-1055, USD 1,980.00

Hello,

A quick note: this invoice may have been missed.

- INV-1055: USD 1,980.00 still owed, due 2026-11-19, 6 days late

[payment link or bank details]

Is anything holding the payment up? Please pay, or reply with the date it will go out. If you have already paid, please reply and let us know.

Thank you,
[your name]

**Escalation note to adapt: Harbor Lane Design (INV-1033), not a reminder**
To: no contact on file (a second, more senior contact at Harbor Lane is needed; the file has only hello@harborlane.example)
Subject: Overdue: INV-1033, USD 1,250.00

Hello [name],

I am writing to you directly because two reminders to your team (1 Sep and 1 Oct) have had no reply. INV-1033, USD 1,250.00, was due on 2026-08-19 and is 98 days late. Could you tell me who handles this on your side, or the date the payment will go out? If it has been paid, please let me know. I am also happy to call.

[payment link or bank details]

[your name]

No drafts for Marlow & Reyes (dispute), Kestrel (reconcile first), Juniper (promised date not passed).

## 6. Questions for you and what I could not work out

1. **Date.** I used 2026-11-25 as written. Is that today?
2. **Kestrel name.** "Kestrel Freight Ltd" and "kestrel freight" share the email ap@kestrelfreight.example. Same company? I kept them apart until you answer.
3. **Credit note CN-0007 (USD -400.00).** Apply it to INV-1041? Until then I did not net it.
4. **Marlow & Reyes, INV-1038.** What is line 3's amount, was the extra revision round agreed, and how do you want to approach it? The file has no more detail.
5. **Harbor Lane, INV-1033, 98 days late.** Flagged for your decision. I am not proposing one. Do you have a second, more senior contact at the client? There is none in the file.
6. **Juniper, INV-1052.** The note says "the rest by month end", without naming the month. I read it as 30 Nov 2026 and set the check for 1 Dec. Correct?
7. **Missing in the file:** phone numbers for any client (needed for "phone them this week" on INV-1041), the Kestrel reminder history for INV-1047 (no data), the line-level amounts for INV-1038, and your name and the payment details for the drafts (left as placeholders).
8. **Phone this week:** INV-1041 (59 days) once the reconciliation is done, and Harbor Lane (98 days).
