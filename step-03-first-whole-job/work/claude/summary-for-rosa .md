# Payments week 44: matching summary for Rosa

Prepared by Claude (draft). Checked against `payments-week-44.csv`, `invoices.csv` (the ledger before last week's payments), `customers.csv` and the Credit and Collections Policy v4.0. Nothing has been applied, sent or changed. A person needs to review this before anything is posted.

## Numbers

| | Payments | Amount |
| --- | --- | --- |
| Received (26 to 30 Oct 2026) | 42 | 31,367.91 |
| Matched exactly | 34 | 25,784.54 |
| Need a person | 8 | 5,583.37 |

A payment is "matched" only when the payer is the invoice's customer, the reference is the invoice number, the invoice is open, and the amount equals what is still open on it. Anything else is not applied (policy 8.1).

## Payments that need a person

| Payment | Payer and amount | What I think it is | What Rosa should do |
| --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House, 50.49 | Part payment of INV-4247 (open 100.99, short by 50.50). | Leave INV-4247 open. Ask the customer whether the rest is coming (8.1, 8.2). |
| PAY-9036 | Station Square Kiosks, 401.05 | Overpayment of INV-4242 (open 281.05, over by 120.00). | Record the 401.05 as unallocated. Ask what the extra 120.00 is for. Any refund needs your approval and goes only to the bank account on file (8.1, 8.2, 8.3). |
| PAY-9037 | Riverside Deli, 495.46 | Reference "OCT STATEMENT" names no invoice. The amount equals open invoice INV-4220 exactly, but that is only a possible link. | Record as unallocated. Ask the customer to confirm it is for INV-4220 before applying (8.1, 8.2). |
| PAY-9038 | Westgate College Catering, 2,838.61 | One payment naming two invoices, INV-4256 and INV-4197. Their open balances add up to exactly 2,838.61. | Record as unallocated. Confirm with the customer that it covers both, then allocate (8.1, 8.2). |
| PAY-9039 | Sunny Side Diner, 792.45 | Looks like a duplicate of PAY-9001 (same payer, amount and INV-4215, three days later). INV-4215 is already covered by PAY-9001. | Check the bank statement for two real receipts. If both arrived, treat the second as an overpayment and contact the customer (8.1, 8.2, 8.3). |
| PAY-9040 | Quarry Lane Café, 152.91 | INV-4122 is already fully paid. Possible duplicate or overpayment. | Record as unallocated. Ask the customer what it is for. Refund only with your approval (8.1, 8.2, 8.3). |
| PAY-9041 | KESTREL EVENTS LTD, 640.00 | Unknown payer. The name is not in `customers.csv` and "KESTREL 2211" is not an invoice number. | Record as unallocated. Do not guess a customer. Contact the payer to find out what it is for (8.1, 8.2). |
| PAY-9042 | Little Fern Café, 212.40 | Reference INV-9999 does not exist. Little Fern's open invoices are 156.56 and 431.80, so the amount fits neither. | Record as unallocated. Ask the customer which invoice they meant (8.1, 8.2). |

The Credit Controller should contact the customer within 5 working days for each unallocated payment (8.2).

## Notes and limits

- **PAY-9001 and PAY-9039:** both exactly match INV-4215 (792.45). Only one can pay it. I marked the earlier one, PAY-9001 (27 Oct), as matched and the later one as needing a person. That choice is mine, so please confirm it against the bank statement.
- **Emails not reviewed.** The customer emails in `copperleaf/emails/` were not provided to me, so nothing above uses them. They may explain some of these payments.
- No payment was applied to a disputed invoice. No customer was contacted.
