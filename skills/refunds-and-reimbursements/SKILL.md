---
name: refunds-and-reimbursements
description: "What refunds, returns, claims and reimbursements do to an Amazon seller's money: customer refunds and which part of the referral fee and the FBA fee comes back (less the refund administration fee), returnless and partial refunds, restocking fees and return labels, A-to-z Guarantee claims, chargebacks and SAFE-T claims, FBA inventory reimbursements for lost or damaged inventory, missing inbound, customer returns and removals (IDR portal, claim windows), the Reimbursements report GET_FBA_REIMBURSEMENTS_DATA, refund, chargeback and reimbursement lines in Finances and the settlement report, and Grade and Resell, donations, liquidation defaults and Amazon Resale. For any seller question about what a refund or return cost, what Amazon reimbursed or did not, lost inventory, an A-to-z claim or chargeback, or where refunds and reimbursements show in their Amazon money."
---

## Refunds

- A refund reverses the sale's charge lines and promotions (`ItemChargeAdjustmentList`, `PromotionAdjustmentList`). (P-ref-1)
- The referral fee comes back minus a refund administration fee per line item, capped per store. (P-ref-2)
- Practitioners report the FBA fulfilment fee does not come back; no Amazon page read says so. (P-ref-3)
- Returnless and partial FBA refunds are seller-funded; no reimbursement follows. (P-ref-8)

## Claims

- An assigned A-to-z claim debits the seller or cancels a future payment. (P-ref-9)
- Amazon carries fraud chargebacks, the seller service-related ones. (P-ref-10)
- SAFE-T reimburses seller-fulfilled refunds the seller did not cause. (P-ref-11)

## FBA reimbursements

- Covered: fulfilment-centre loss or damage, missing from inbound, lost or damaged removals, customer returns not returned or returned unsellable through Amazon's fault; not customer-damaged returns. (P-ref-12)
- Amazon pays most warehouse-lost, warehouse-damaged and customer-return cases without a claim, though its UK texts differ on warehouse-lost units; removal claims are filed manually. (P-ref-13)
- A reimbursement is booked at the amount paid; how Amazon values one and when it takes one back: @comchatx/cx-amazon-claims-playbook, its claim-value skill. (P-ref-14, P-ref-15, P-ref-18, P-ref-40)
- Amazon's posts state different claim windows; which the claim forms enforce is read in Amazon's documents, not yet seen on a live account. (P-ref-16)

## Reads

- `GET_FBA_REIMBURSEMENTS_DATA` carries a `reason` and cash and inventory quantities; Amazon publishes no list of `reason` values. (P-ref-19, P-ref-17)
- `listTransactions` by `ORDER_ID` finds refunds and adjustments posted days to months later. (P-ref-23)
- No SP-API operation issues a refund, files a claim or enters a sourcing cost. (P-ref-29)

## References

- references/refunds.md: refund lines, fees and where rates are read, who issues a seller-fulfilled refund, dates.
- references/claims.md: A-to-z, chargebacks, SAFE-T, reserve.
- references/reimbursements.md: scope, cash or units, claim windows, the report's columns.
- references/lines-and-reads.md: Finances, settlement, roles.
- references/value-recovery.md: Grade and Resell, donations, Resale.
- references/tools.md: recovery services, tools.
- How a call is made and a report is asked for and landed: the amazon-sp-api skill's references/door.md.
