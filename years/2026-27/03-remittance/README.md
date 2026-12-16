# 03-remittance

withdrawal confirmations, NOCs, bank advices, EDF acknowledgements.

Name files so they sort by date: `YYYY-MM-DD - <what> - <issuer> - <reference>.pdf`.

One credit usually leaves three or four papers. Give each the date and
the reference **it prints itself**, never the day you downloaded it:

| Paper | Name | Date | Reference |
|---|---|---|---|
| The bank's certificate or advice (FIRC, FIRA, BIRC, credit advice) | `YYYY-MM-DD - FIRC - <issuing bank> - <reference>.pdf` | issue date on the paper | the inward or SWIFT number, else the paper's own reference number |
| SWIFT advice of a wire, if your bank mails one | `YYYY-MM-DD - Inward Remittance Advice - <bank> - <sender reference>.pdf` | value date | the sender's reference |
| Deel's withdrawal confirmation | `YYYY-MM-DD - Withdrawal Confirmation - Deel - <transaction id>.pdf` | withdrawal date | the Deel transaction ID |
| The correspondent's NOC | `YYYY-MM-DD - NOC for BIRC - <correspondent bank> - <UTR>.pdf` | the NOC's date | the UTR of the credit |
| EDF acknowledgement | `YYYY-MM-DD - EDF - <bank> - <reference>.pdf` | filing date | the bank's acknowledgement number |

Notes:

- Use `FIRC` for whatever your bank calls its paper, so a year's
  certificates sort and search as one set.
- The issuing bank is not always the bank that was credited: a payout
  routed through a payment aggregator is certified by the aggregator's
  bank (`guide/05-inward-remittance.md`).
- A fee withdrawn in two parts has two withdrawal confirmations and two
  credits; keep both.
- Keep the withdrawal confirmation even when the certificate is in hand.
  It is the paper that shows the invoice amount, the platform's fee and
  the amount sent, and so explains why the certificate shows a little
  less than the invoice.
