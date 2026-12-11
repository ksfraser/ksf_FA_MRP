# UC-MRP-001 — Run material requirements planning

@BABOK Related: UC-MRP-001, BR-MRP-001, FR-MRP-001-001, FR-MRP-001-002, FR-MRP-001-003, FR-MRP-001-004, FR-MRP-001-005, FR-MRP-001-006, FR-MRP-001-007

Status: Draft — design only
Module: ksf_FA_MRP

## Summary
MRP computes net requirements from demand (sales orders, forecasts), explodes
BOMs, sizes lots, generates planned orders and emits action messages so
purchasing/production can cover shortages.

## Actors
- Production planner / purchaser

## Preconditions
- Items, BOMs, on-hand quantities and open orders exist.

## Main flow
1. Admin sets MRP parameters (FR-MRP-001-001).
2. Demand is aggregated across orders and forecasts (FR-MRP-001-002).
3. BOMs explode demand into component requirements (FR-MRP-001-003).
4. Net requirements = gross requirements − on hand − scheduled receipts
   (FR-MRP-001-004).
5. Lot sizing groups requirements into order quantities
   (FR-MRP-001-005).
6. Planned purchase/production orders are generated (FR-MRP-001-006).
7. Action messages (expedite, defer, cancel) are raised (FR-MRP-001-007).

## Alternate flows
- **2a. No demand:** empty plan, no orders.
- **4a. Sufficient on hand:** net requirement is zero.

## Postconditions
- Planned orders and action messages cover all net requirements.

## Acceptance
- Parameter setup, demand aggregation, BOM explosion, net requirements,
  lot sizing, planned orders and action messages per UAT-MRP-001 and
  UT-MRP-001-001-001.

## Relationships

**Parent:** `ksf_FA_MRP/ProjectDcs/BR/BR-MRP-001-mrp-system.md`
**Children:** _none_
**Requirements covered:** BR-MRP-001, FR-MRP-001-001, FR-MRP-001-002, FR-MRP-001-003, FR-MRP-001-004, FR-MRP-001-005, FR-MRP-001-006, FR-MRP-001-007
**Tests:** UAT-MRP-001, UT-MRP-001-001-001
