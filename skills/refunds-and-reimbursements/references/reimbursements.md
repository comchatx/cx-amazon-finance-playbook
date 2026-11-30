# FBA inventory reimbursements

## What is covered

- FBA inventory reimbursement covers units lost or damaged in a fulfilment centre, shipments missing from inbound, and removals lost or damaged. (P-ref-12)
- It covers customer returns that were refunded but not returned, or returned unsellable through Amazon's fault. (P-ref-12)
- Returns damaged by the customer are not reimbursed. (P-ref-12)
- Amazon's US and UK policy texts ask for an account in normal status; a UK staff post of 2026-04-06 allows pending status and excludes blocked, terminated or fraud. (P-ref-12)
- In the US, units in shipments created from 2026-01-01 that arrive without proper prep and labelling and are then damaged or untraceable are not reimbursed. (P-ref-12)
- From 2026-03-31, when commingling ends, stock that is not correctly labelled may be untraceable and not eligible for reimbursement (Amazon's Chinese pages). (P-ref-38)

## Paid without a claim

- Amazon reimburses most warehouse-lost, warehouse-damaged and customer-return cases without a claim, and records them in the Reimbursements report; a UK staff post of 2026-04-06 says UK warehouse-lost units need a claim. (P-ref-13)
- Every removal claim is still filed manually. (P-ref-13)
- The IDR portal leaves out missing-from-inbound, removals and warehouse disposals. (P-ref-13)
- Amazon announced this automation from 2024-11-01 in the US and Canada and from 2025-01-15 in the UK, reading each post's own store field. (P-ref-13)
- Amazon's Chinese pages say the IDR portal covers warehouse lost, warehouse damaged and customer-return defects, with three statuses: eligible to file, resolved, and in review. (P-ref-37)
- The Chinese FBA FAQ says warehouse-damaged units cannot be removed and are reimbursed automatically and written off. (P-ref-37)

## Cash or units

- A reimbursement is paid in cash, as units put back in stock, or both, in the report's `quantity-reimbursed-cash`, `quantity-reimbursed-inventory` and `quantity-reimbursed-total`. (P-ref-17)

## Claim windows, page by page

- A claim window is a dated fact, and Amazon's pages state different windows. (P-ref-16)
- News posts of 2024-07-24 and 2024-10-10 and a Sweden post of 2025-01-15 state, store by store: fulfilment-centre lost or damaged, counted from the loss report; customer returns, a band after the customer refund or replacement date that differs between the US and the others; removals lost in transit, counted from shipment creation; other removals, counted from delivery back to the seller. (P-ref-16)
- An Australia News post of 2025-08-14, effective 2025-10-15, gives another set, adds removal grading and re-evaluation windows, and names no missing-from-inbound window. (P-ref-16)
- An Amazon staff post of 2026-08-13 gives a third set, with a missing-from-inbound window that opens once the shipment is closed. (P-ref-16)
- Policy text relayed by a seller on 2025-04-14 says a unit not returned within a stated period after the refund is reimbursed. (P-ref-16)
- Amazon's Chinese pages (gs.amazon.cn, 2025-03 and 2025-08) state a US missing-from-inbound window counted from delivery to the fulfilment centre. (P-ref-37)
- The Chinese FBA FAQ says the original unit of a free replacement order must reach the warehouse within a stated period, or Amazon reimburses under the policy. (P-ref-37)
- Which of these windows Amazon's claim forms enforce is read in Amazon's documents, not yet seen on a live account. (P-ref-16)
- The windows are read from Amazon's page FBA inventory reimbursement policy (G200213130) as the seller's own store shows it and from the latest Seller Forums News post on claim windows; no SP-API operation gives a window. (P-ref-16, P-tool-22)
- research/areas/refunds-reimbursements-adjustments.md, P-ref-16, holds each page's figures as read.
- Helium 10's 2024 blog gives the customer-returns window of Amazon's US post of 2024-07-24; the Canada and UK posts give another. (P-tool-22)
- GETIDA and Helium 10 MRS still advertise long audit look-backs after Amazon shortened the windows (2024-10-23 in the US). (P-tool-22)

## The Reimbursements report

- `GET_FBA_REIMBURSEMENTS_DATA` can only be requested and is updated daily. (P-ref-19)
- Its columns: `approval-date`, `reimbursement-id`, `case-id`, `amazon-order-id`, `reason`, `sku`, `fnsku`, `asin`, `product-name`, `condition`, `currency-unit`, `amount-per-unit`, `amount-total`, `quantity-reimbursed-cash`, `quantity-reimbursed-inventory`, `quantity-reimbursed-total`, `original-reimbursement-id`, `original-reimbursement-type`. (P-ref-19)
- It needs the Pricing or Amazon Fulfillment role; that it answers on Pricing without Amazon Fulfillment is read in Amazon's documents, not yet seen on a live account. (P-ref-19, P-ref-28)
- Amazon publishes no list of its `reason` values. (P-ref-19)
- Values seen in one public India report and in audit code are `CustomerReturn`, `CustomerServiceIssue`, `Lost_Warehouse`, `Damaged_Warehouse`, `Lost_Inbound`, `Damaged_Inbound`, `Lost_Outbound`, `Damaged_Outbound`, `ReturnAdjustment` and `Reimbursement_Reversal`. (P-ref-35)
- On reversal rows, `original-reimbursement-type` names the reason being reversed. (P-ref-35)
- A reimbursement ties back to its cause through `amazon-order-id` (customer-return and post-order cases), `case-id` (manual claims), `fnsku` / `sku` / `asin` (the unit), and `reimbursement-id` with `original-reimbursement-id` (reversals). (P-ref-20)

## The same reimbursement in other reads

- Practitioners' sources (wording not confirmed against Amazon) show the ledger naming a loss by a one-letter `Reason`, the Reimbursements report by a CamelCase `reason`, and the settlement report and Finances by UPPER_SNAKE descriptions. (P-ref-36)
- Practitioners match ledger `M` (misplaced) to `Lost_Warehouse` and `E` / `H` to `Damaged_Warehouse` by FNSKU and currency, and say no event id links them. (P-ref-36)
- Ledger `F` / `N` (found) and the reconciliation outcome "Reimbursed" are the ledger side of a reimbursement or its reversal, in practitioners' reading. (P-ref-36)
- In the settlement report, reimbursements arrive as `other-transaction` / `FBA Inventory Reimbursement` with a reason in `amount-description` (`WAREHOUSE_LOST`, `WAREHOUSE_DAMAGE`, `MISSING_FROM_INBOUND`, `REVERSAL_REIMBURSEMENT`, `COMPENSATED_CLAWBACK`, `FREE_REPLACEMENT_REFUND_ITEMS`, …), values seen in public files. (P-ref-33)
- In Finances v0 the model's reimbursement type is the `AdjustmentType` `FBAInventoryReimbursement`. (P-ref-21)
- In Finances v2024-06-19 public pulls show `FBAInventoryReimbursement` as a `transactionType`, with the reason in `description`. (P-ref-34)
