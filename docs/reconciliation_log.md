# Data Reconciliation Log: PasarBaru L4

This log tracks and reconciles changes in row counts across the data cleaning and preparation pipeline to guarantee a mathematically sound dataset structure and rule out data loss.

## Table Count Transitions

| Pipeline Step | Row Count | Rows Excluded | Reason for Change / Action Taken |
|---|---|---|---|
| **Raw orders** | 9,042 | 0 | Initial imported table; contains exact duplicates and overlapping key identifiers. |
| **Remove exact duplicates** | 9,012 | 30 | Removed exact duplicate entries where every single field matched. |
| **Remove key duplicates** | 9,000 | 12 | Kept the records containing real physical delivery timestamps over default Unix epoch placeholder timestamps (`1970-01-01`). |
| **Completed orders only** | 8,710 | 290 | Excluded orders that were cancelled or in progress (retaining only finalized transactions). |
| **Regular customers only** | 8,604 | 106 | Excluded test accounts and premium/admin testing profiles to align with Sinta's business targets. |

## Final Analytics Grain Verification
- **Target Grain:** 1 row = 1 completed order from a regular customer.
- **Final Row Count:** 8,604 distinct `order_id`s.
- **Data Leakage Mitigated:** Excluded post-checkout metrics (`delivered_ts`, `refund_reason`, `refund_channel`) when measuring baseline checkout stats.
