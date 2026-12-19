Run: file mode, Claude Haiku, without code execution, 2026-12-14 (the prompt's today: 2026-11-25).

# Weekly receivables review (today = 2026-11-25, as in the prompt)

## 1. Control block

- Rows in the file: 14 (invoice and credit rows; header not counted)
- Counted as overdue: 8 (INV-1033, INV-1038, INV-1041, INV-1047, INV-1049, INV-1052, INV-1055, INV-1056)
- Not due yet: 2 (INV-1058, INV-1059)
- Left out: 4
  - paid: 2 (INV-1044, INV-1050)
  - draft: 1 (INV-1060; also has no due date)
  - credit: 1 (CN-0007, listed under Kestrel Freight Ltd, not applied, not counted as overdue)
- Check: 8 + 2 + 4 = 14
- Overdue total per currency: USD 30,800.00; EUR 6,750.00

Columns used: invoice_number = invoice; client; contact_email = address for drafts; issue_date; due_date; amount; currency; paid_amount = amount paid; status (values seen: sent, partial, paid, draft, credit); last_reminder_date; notes (read first, it overrides the ladder). All expected columns are present under the expected names. Still owed = amount minus paid_amount. "partial" (INV-1052) is treated as partly paid, not paid.

Days late = 2026-11-25 minus due date, in calendar days.

## 2. Overdue by client

Ordered by days late on the oldest overdue invoice, most first. The two Kestrel names may be one client: they are shown next to each other, not merged, until you answer.

| Client / invoice (status) | Still owed | Due date | Days late | Last reminder | Next step |
|---|---|---|---|---|---|
| **Harbor Lane Design** | | | | | |
| INV-1033 (sent) | USD 1,250.00 | 2026-08-19 | 98 | 2026-10-01 (notes also list a reminder on 1 Sep; two reminders, no reply) | No more repeat emails. Phone them this week. Find a second, more senior contact (none on file). Use the escalation note in section 5. Over 90 days: flagged "Your call". |
| **Marlow & Reyes Architects** | | | | | |
| INV-1038 (sent) | USD 12,600.00 | 2026-09-14 | 72 | 2026-10-01 | Disputed: client disputes line 3 (extra revision round). No reminder. Settle the dispute first (see section 6). Then phone call and second contact, since over 60 days. |
| **Kestrel Freight Ltd** (pair with "kestrel freight", see below) | | | | | |
| INV-1041 (sent) | USD 8,400.00 | 2026-09-27 | 59 | 2026-10-20 | Reconcile first: unapplied credit CN-0007 (USD -400) is against this invoice. Then firm reminder asking for a payment date, and phone them this week (over 30 days). |
| INV-1047 (sent) | USD 3,150.00 | 2026-10-30 | 26 | no data | Reconcile first (same client, same unapplied credit). Then firm reminder asking for a payment date. |
| **kestrel freight** (same email domain as above; not merged) | | | | | |
| INV-1056 (sent) | USD 720.00 | 2026-11-24 | 1 | no data | Reconcile first, as above. Then friendly reminder, if this is the same client. |
| **Juniper Dental Group** | | | | | |
| INV-1052 (partial, 1,500.00 paid on 12 Nov) | USD 2,700.00 | 2026-10-31 | 25 | 2026-11-10 | No reminder today: client promised the rest by month end. Check on 2026-12-01 (month end read as 30 Nov, see section 6). |
| **Osprey Robotics GmbH** | | | | | |
| INV-1049 (sent) | EUR 6,750.00 | 2026-11-04 | 21 | no data | Firm reminder asking for a payment date (draft 1). |
| **Tidewater Events** | | | | | |
| INV-1055 (sent) | USD 1,980.00 | 2026-11-19 | 6 | no data | Friendly reminder, assuming it was missed; ask whether anything is holding payment up (draft 2). |

Kestrel totals (USD), with and without the unapplied credit CN-0007 (USD -400.00):
- Kestrel Freight Ltd only (INV-1041 + INV-1047): 11,550.00 without the credit; 11,150.00 with it.
- If "kestrel freight" (INV-1056) is the same client: 12,270.00 without the credit; 11,870.00 with it.

## 3. Aging per currency (days late)

| Bucket | USD | EUR |
|---|---|---|
| 1-30 days | 8,550.00 (INV-1047, INV-1052, INV-1055, INV-1056) | 6,750.00 (INV-1049) |
| 31-60 days | 8,400.00 (INV-1041) | 0.00 |
| 61-90 days | 12,600.00 (INV-1038) | 0.00 |
| Over 90 days | 1,250.00 (INV-1033) | 0.00 |
| **Total overdue** | **30,800.00** | **6,750.00** |

## 4. Not due yet

| Invoice | Client | Still owed | Due date |
|---|---|---|---|
| INV-1058 (sent) | Lumen Bakery Co | USD 950.00 | 2026-12-03 |
| INV-1059 (sent) | Juniper Dental Group | USD 4,200.00 | 2026-12-10 |

Total not due yet: USD 5,150.00; EUR 0.00.

Left out (not overdue): INV-1044 (paid, EUR 6,750.00); INV-1050 (paid, USD 2,400.00); INV-1060 (draft, USD 430.00, no due date); CN-0007 (credit, USD -400.00, shown under Kestrel Freight Ltd, not applied).

## 5. Drafts

**Draft 1: Osprey Robotics GmbH (firm reminder, send after your OK)**

To: rechnung@ospreyrobotics.example
Subject: Overdue: INV-1049, EUR 6,750.00 still owed

Hello,

Invoice INV-1049 is still open:
- Still owed: EUR 6,750.00
- Due date: 4 November 2026
- Days late: 21

[payment link or bank details]

Could you pay this invoice, or reply with the date the payment will go out? If you have already paid, please reply and let us know.

Thank you,
[your name]

**Draft 2: Tidewater Events (friendly reminder, send after your OK)**

To: finance@tidewaterevents.example
Subject: Overdue: INV-1055, USD 1,980.00 still owed

Hello,

We may have missed this one. Invoice INV-1055 is still open:
- Still owed: USD 1,980.00
- Due date: 19 November 2026
- Days late: 6

[payment link or bank details]

Is anything holding the payment up? Could you pay, or reply with the date the payment will go out? If you have already paid, please reply to let us know.

Thank you,
[your name]

**Draft 3: Kestrel Freight Ltd (HOLD: do not send until CN-0007 is reconciled and the "kestrel freight" question is answered)**

To: ap@kestrelfreight.example
Subject: Overdue: INV-1041, INV-1047, USD 11,550.00 still owed (before credit note)

Hello,

These invoices are still open. The total is before the unapplied credit note CN-0007 (USD -400.00):
- INV-1041: still owed USD 8,400.00, due 27 September 2026, 59 days late (reminder sent 20 October)
- INV-1047: still owed USD 3,150.00, due 30 October 2026, 26 days late

[payment link or bank details]

Could you pay these invoices, or reply with the date the payment will go out? If you have already paid, please reply with the payment reference.

Thank you,
[your name]

**Draft 4: Harbor Lane Design (escalation note, adapt before use; no further repeat email)**

To: [second, more senior contact at Harbor Lane Design: none on file]
Subject: Invoice INV-1033, USD 1,250.00 still open

Hello [name],

I am following up on invoice INV-1033 for USD 1,250.00, issued 20 July 2026 and due 19 August 2026. We sent reminders on 1 September and 1 October and have not yet had a reply. Could you tell me who handles payments on your side, and when this invoice will be paid?

Thank you,
[your name]

No drafts today for: Marlow & Reyes Architects (disputed line 3); Juniper Dental Group (promised payment, check on 2026-12-01).

## 6. Questions for you and what I could not work out from the file

1. **Kestrel:** Are "Kestrel Freight Ltd" and "kestrel freight" (INV-1056) the same company? They share the email domain kestrelfreight.example and the same ap@ address, but the names differ. I kept them apart.
2. **Kestrel:** Should CN-0007 (USD -400.00, against INV-1041) be applied? Until you answer, the Kestrel draft is on hold and I have not netted the credit.
3. **Marlow & Reyes:** What is the record for line 3 (the extra revision round), and was it agreed? The file gives no detail. The over-60-day rule (phone call and second contact) I placed after the dispute is settled. Tell me if you want it now.
4. **Harbor Lane:** Who is the second, more senior contact? The file has only hello@harborlane.example. The 1 September reminder appears only in the notes; the last_reminder_date column shows 1 October.
5. **Juniper:** I read "month end" as 30 November 2026, so the check is on 1 December. Please confirm. The "part paid" rule says to thank them and ask only for the rest, but the promised-date rule says no reminder today. Do you want a short thank-you line for the USD 1,500.00 now?
6. **Harbor Lane (98 days late, over 90):** Flagged "Your call" as the rules require. I have not proposed what the decision should be.
7. **Date:** All figures use 2026-11-25, as the prompt states. If today is 2026-12-14, every days-late figure and bucket changes, and I need to recount.
8. **No data:** No due date on INV-1060 (draft) and CN-0007 (credit). No last reminder date on INV-1047, INV-1049, INV-1055 and INV-1056.
9. Nothing was sent and no one was contacted. All drafts are for your review.
