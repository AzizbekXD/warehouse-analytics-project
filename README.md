# warehouse-analytics-project
Warehouse Analytics Project using SQL and Power BI
# Warehouse Operations, Inventory & Fulfillment Analytics - synthetic dataset

100% fictional. The process mirrors a wholesale warehouse (receiving, Freigabe, putaway, inventory with MHD/FEFO,
replenishment, picking, loading, delivery), but no real company, customer, product or employee data is used.

## How to use

- `data/` contains 22 CSV files, one year of operations (2025-10-06 to 2026-10-04), about 160 MB.
- To rebuild or change it: `python generate_warehouse_data.py --weeks 52 --out data` (needs Python 3.9+ and numpy, about 25 seconds).
  Use `--weeks 8` for a small test set and `--seed` for a different random version.
- Load order for SQL: dimensions first (`dim_*`, `article_location`), then facts.

## It is a simulation, not random numbers

Stock really moves, so patterns have causes you can find with SQL:

- Orders create picking demand. Pickers take stock FEFO from the pick location (A zone).
- When a pick location cannot cover demand, the picker confirms what is there and the rest is short (`shelf_empty_flag`).
- Replenishment tasks (B/C to A) are created in advance for the next shift and also after a shelf-empty event.
- Replenishment and putaway share one small goods-movement team, so queues form.
- Inbound trucks are planned from the average of the last 14 days of consumption, with minimum order quantities.
- A late or missed Freigabe delays when received goods become available, which delays putaway.
- `date_id` on picking rows is the shift (business) date; timestamps are real. A night shift starts at 22:00.

## Tables (rows in the shipped data)

| Table | Rows | One row = |
|---|---|---|
| dim_date | 839 | calendar day (holiday, season, peak flags) |
| dim_product | 1,200 | article (zone, units per case, shelf life) |
| dim_batch | 49,438 | product + lot + MHD |
| dim_location | 4,125 | location (corridor, house, A/B/C, capacity, distance to dock) |
| article_location | 2,830 | product assigned to a location (primary, secondary, reserve) |
| dim_employee | 40 | fictional employee |
| dim_customer | 450 | fictional customer |
| dim_driver, dim_route, dim_source_warehouse | 10, 8, 2 | |
| inbound_delivery | 1,058 | truck arrival (Freigabe and availability times) |
| fact_receiving | 46,449 | product line on an inbound delivery |
| fact_putaway | 50,386 | putaway task |
| fact_inventory_snapshot | 676,845 | product + batch + location + day |
| fact_replenishment | 54,415 | replenishment task |
| fact_write_off | 2,493 | expired, damaged or wrong-MHD units |
| orders | 43,958 | customer order |
| fact_order_line | 751,132 | product on an order (demand) |
| picking_job | 52,940 | picking job (Reservierung): one trolley, one picker |
| fact_picking | 771,525 | picking position |
| fact_delivery | 44,422 | delivery of an order |
| fact_delivery_line | 751,132 | order line within a delivery |

Keys: `orders.order_id` to `fact_order_line` and `picking_job`; `picking_job.picking_job_id` to `fact_picking`;
`picking_job.delivery_id` to `fact_delivery`. Location and product keys are shared across facts.

## Scale actually produced (differs from the first plan, see below)

- 141 orders per delivery day (Monday to Saturday), about 17 order lines per order.
- About 2,100 picking positions per calendar day (about 2,400 per delivery day) and about 150 picking jobs per day.
- 20 pickers (about 14 on duty per day), about 160 positions per picker shift on average, busiest shifts above 250.
- Goods-movement team of 9: about 150 replenishment and 140 putaway tasks per day.
- 8 delivery routes, 8 regular drivers plus 2 spares, about 14 stops per driver per day.

## Why the numbers changed from the earlier plan

Calibrating the simulation showed the earlier targets (3,600 positions per day) overloaded 20 pickers at about 210
positions per shift, which produced a permanent backlog and 70-90% late deliveries. The model now sizes the workload to
the team. Consequences:

- About 1.2 picking jobs per order, not 1.5; about 4% of orders need 3 or more trolleys and about 1% need 5 or more.
- Full trolleys hold 20-40 positions, but many jobs are smaller because most orders are small.
- Fewer drivers (10 instead of the real 61), because 141 orders a day cannot keep 61 drivers busy.

## Patterns you can find

- **Peak overload:** December, the Easter run-up and summer show lower picking availability, more shelf-empty events and many more late deliveries.
- **Shelf-empty concentration:** a small share of fast-moving products on small pick faces causes most short picks.
- **Freigabe delay:** about 4-7% of trucks have a late Freigabe (higher Tuesday to Thursday), about 1% only the next shift; putaway and stock availability follow.
- **Replenishment queues:** replenishment waiting time depends on the hour, the shift and how many goods-movement staff are on duty.
- **MHD risk:** slow-moving products and minimum order quantities create stock that expires; fresh categories carry most write-offs.
- **FEFO leaks:** about 1% of picks take a later MHD lot (`fefo_followed_flag = 0`).
- **Putaway:** about 8% of putaway tasks go to a different location than the one suggested.
- **Receiving:** about 2% of lines have a quantity difference, about 1.5% damage, a few have a wrong MHD.
- **Location effect:** pick time depends on distance to the dock and shelf level.

## Known simplifications

- Shifts are processed in sequence; workers in different shifts never overlap.
- `delivery_status` is one value: Failed beats Late, Late beats Partial, Partial beats Delivered. Use timestamps and `fact_delivery_line` for exact analysis.
- Unstarted picking jobs at the end of a shift move to the next shift. Some deliveries are therefore late.
- No prices or costs: risk and volume are measured in units.
- Seasonality uses synthetic assumptions (Christmas, Easter, summer, event period), not real measurements.
