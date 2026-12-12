# My checks (Step 03)

1. Rows ki ginti: I Open payments-week-44.csv and the AI's payment-matches.csv in spreadsheet. Both have the same number of rows that is 43 lines (header ke saath), 42 payments, and every payment_id appears once.

2. Total: My total is 31,367.91 and Claude summary total is also same.

3. Two matched rows (PAY-9001, PAY-9034): I did these two rows matched : 
PAY-9001: INV-4215, C022 = Sunny Side Diner, 792.45 minus 0.00 = 792.45
PAY-9034: INV-4181, C010 = Riverside Deli, 221.09 minus 0.00 = 221.09

4. Needs a person (8 rows):I check 8 rows 
   - PAY-9035: 100.99 baaki, payment 50.49, 50.50 kam (part payment)
   - PAY-9036: 281.05 baaki, payment 401.05, 120.00 zyada (overpayment)
   - PAY-9037: reference sirf "OCT STATEMENT", invoice number nahi (INV-4220 ki raqam milti hai, par pakka nahi)
   - PAY-9038: reference mein do invoices, 1442.92 + 1395.69 = 2838.61
   - PAY-9039: PAY-9001 jaisi, INV-4215 pehle hi cover
   - PAY-9040: INV-4122 pehle hi fully paid (152.91 minus 152.91 = 0)
   - PAY-9041: Kestrel customers.csv mein nahi mila
   - PAY-9042: INV-9999 invoices.csv mein nahi mila

5. Kuch guess hua? koi payment zabardasti kisi invoice par apply nahi hui (section 8.1).

6. Changes tab (GitHub Desktop): I check only these 3 files change : 
  - step-03-first-whole-job/work/claude/payment-matches.csv
  - step-03-first-whole-job/work/claude/summary-for-rosa.md
  - step-03-first-whole-job/work/my-checks.md