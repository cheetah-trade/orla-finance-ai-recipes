Run: file mode, Claude Sonnet, code execution allowed, 2026-11-27 (the prompt's today: 2026-11-25). Prompt with the not-due-yet total per currency (owner's decision 27.11.2026).

**Column mapping:** all expected columns are present (invoice_number, client, contact_email, issue_date, due_date, amount, currency, paid_amount, status, last_reminder_date, notes). Empty values are shown as "no data". Days late and totals were computed with code.

## 1. Control block (today 2026-11-25)

- Rows in file: 14
- Overdue: 8 (INV-1033, 1038, 1041, 1047, 1049, 1052, 1055, 1056)
- Not due yet: 2 (INV-1058, 1059)
- Left out: 4
  - Paid: INV-1044, INV-1050
  - Draft: INV-1060 (no due date)
  - Credit note: CN-0007
- Check: 8 + 2 + 4 = 14.
- Overdue total, still owed:
  - USD: 30,800.00
  - EUR: 6,750.00

## 2. Overdue by client (in the order to act)

| Client | Invoice | Still owed | Due | Days late | Last reminder | Next step |
|---|---|---|---|---|---|---|
| Marlow & Reyes Architects | INV-1038 | 12,600.00 USD | 2026-09-14 | 72 | 2026-10-01 | Disputed (line 3, extra revision round). No reminder. Settle the dispute first. I need from you: the line 3 amount (not in the file), what scope was agreed, and your position. |
| Kestrel Freight Ltd | INV-1041 | 8,400.00 USD | 2026-09-27 | 59 | 2026-10-20 | Reconcile first (see CN-0007 below). No email until you answer. |
| Kestrel Freight Ltd | INV-1047 | 3,150.00 USD | 2026-10-30 | 26 | no data | Same: reconcile first. |
| "kestrel freight" (lowercase, same email) | INV-1056 | 720.00 USD | 2026-11-24 | 1 | no data | Possibly the same company. Shown separately until you answer. Reconcile first. |
| Harbor Lane Design | INV-1033 | 1,250.00 USD | 2026-08-19 | 98 | 2026-10-01 | Over 90 days and two reminders (1 Sep, 1 Oct) with no reply: flagged for your decision. Phone call and a senior contact (escalation note below). |
| Osprey Robotics GmbH | INV-1049 | 6,750.00 EUR | 2026-11-04 | 21 | no data | Firm reminder asking for a payment date (draft below). |
| Juniper Dental Group | INV-1052 | 2,700.00 USD (4,200 minus 1,500 paid) | 2026-10-31 | 25 | 2026-11-10 | The client promised the rest by month end (read as 2026-11-30, not passed). No reminder today. Check on 2026-12-01. When you do, thank them for the 1,500 paid on 12 Nov and ask only for the 2,700 rest. |
| Tidewater Events | INV-1055 | 1,980.00 USD | 2026-11-19 | 6 | no data | Friendly reminder (draft below). |

**Unapplied credit note, Kestrel Freight Ltd:** CN-0007, -400.00 USD, issued 2026-11-02, noted as "credit note against INV-1041 and not applied yet". It is not an overdue invoice and I have not netted it.
- "Kestrel Freight Ltd" (INV-1041 + 1047): 11,550.00 USD without the credit, 11,150.00 USD with it.
- Including INV-1056 under the lowercase name: 12,270.00 USD without the credit, 11,870.00 USD with it.

Do you want me to apply the credit?

Harbor Lane: the decision is yours. I am not proposing one.

## 3. Aging per currency

**USD**

| Bucket | Invoices | Total |
|---|---|---|
| 1-30 days | INV-1047, 1052, 1055, 1056 | 8,550.00 |
| 31-60 days | INV-1041 | 8,400.00 |
| 61-90 days | INV-1038 | 12,600.00 |
| Over 90 days | INV-1033 | 1,250.00 |
| Total | | 30,800.00 |

**EUR**

| Bucket | Invoices | Total |
|---|---|---|
| 1-30 days | INV-1049 | 6,750.00 |
| 31-60 days | none | 0.00 |
| 61-90 days | none | 0.00 |
| Over 90 days | none | 0.00 |
| Total | | 6,750.00 |

## 4. Not due yet

- INV-1058, Lumen Bakery Co, 950.00 USD, due 2026-12-03
- INV-1059, Juniper Dental Group, 4,200.00 USD, due 2026-12-10
- Total: 5,150.00 USD (no EUR)

## 5. Drafts (nothing sent)

**To: rechnung@ospreyrobotics.example**
Subject: Overdue INV-1049, 6,750.00 EUR

Hello,

Our records show this invoice is still open:
- INV-1049: 6,750.00 EUR still owed, due 2026-11-04, 21 days late.

[payment link or bank details]

Please pay it, or reply with the date the payment will go out. If you have already paid, please let us know and we will check on our side.

Thank you,
[your name]

**To: finance@tidewaterevents.example**
Subject: Overdue INV-1055, 1,980.00 USD

Hello,

This is a friendly note: the invoice below seems to have slipped through.
- INV-1055: 1,980.00 USD still owed, due 2026-11-19, 6 days late.

[payment link or bank details]

Could you pay it, or reply with the date the payment will go out? If something is holding it up, please tell us. If you have already paid, please reply and we will check on our side.

Thank you,
[your name]

**Escalation note, Harbor Lane Design (adapt before use; to hello@harborlane.example, or a senior contact you name)**
Subject: Overdue INV-1033, 1,250.00 USD

Hello,

We wrote on 1 Sep and 1 Oct about INV-1033 (1,250.00 USD still owed, due 2026-08-19, 98 days late) and have not had a reply. We would like to resolve it directly. Could you or a colleague who handles payments call us this week, or tell us who we should speak with?

[payment link or bank details]

If it has already been paid, please let us know.

Thank you,
[your name]

Also: phone Harbor Lane this week.

## 6. Questions for me and gaps

1. **Kestrel name:** "Kestrel Freight Ltd" and "kestrel freight" share the email ap@kestrelfreight.example. Are they the same company? Until you answer, I keep them separate.
2. **CN-0007:** apply the 400.00 USD credit against INV-1041? Who confirms it is valid?
3. **Marlow & Reyes:** what is the line 3 amount, and what scope was agreed? The file only says "extra revision round".
4. **Harbor Lane (98 days, two reminders, no reply):** this is your decision. Do you want me to prepare options as questions?
5. **Juniper:** I read "month end" as 2026-11-30. Is that right? Was the 1,500 paid on 12 Nov matched to the bank, given the last reminder was 10 Nov?
6. **Osprey:** INV-1044 (6,750.00 EUR) is paid and INV-1049 has the same amount and is unpaid. Please confirm that payment was not meant for INV-1049 before the reminder goes out.
7. **INV-1060** (Lumen Bakery, 430.00 USD) is a draft with no due date. I left it out. Nothing else was guessed.
