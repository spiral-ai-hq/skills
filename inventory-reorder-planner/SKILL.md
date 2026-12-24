---
name: inventory-reorder-planner
description: Sets reorder points, safety stock and order quantities per SKU for a small business from its sales history, current stock and supplier lead times, with the formulas shown, an ABC split by revenue, flags for seasonality, stockouts and thin data, and a reorder-now list with draft purchase orders. Use when the user asks "when should I reorder", "safety stock", "reorder point", "how much stock should I keep", "inventory planning" or uploads a Shopify, Square or sales export by SKU.
---

# Inventory reorder planner

Use this to decide, per SKU, when to reorder and how much, from the owner's own data. It drafts purchase orders; it never places them.

## Inputs (ask for any missing)

- Sales export by SKU, by day or week, at least 6 months (12+ shows seasonality). Shopify, Square, WooCommerce, Amazon or POS exports all work if they have date, SKU, quantity and revenue.
- Current stock on hand per SKU, and stock already on order with its expected arrival.
- Supplier lead time per SKU (order placed to stock sellable), in days; ideally a few past lead times to measure variability. Mark any lead time the user estimates as "estimated".
- Target service level (probability of not stocking out during a lead time). Default 95%; suggest 98% for A items if the owner agrees.
- Optional: minimum order quantity (MOQ), case pack, order cost per order and holding cost per unit per year (for EOQ), review cycle (how often the owner checks stock).

## Step 1: clean and measure demand

- Aggregate to one period (day or week; use week if daily data is sparse). Fill missing periods with 0 sales.
- **Stockouts**: periods with 0 sales while stock was 0 (if stock history exists), or long zero runs on a normally selling SKU. Exclude those periods from the averages and flag the SKU: recorded sales understate true demand.
- Per SKU: average demand per period `d̄`, standard deviation `σd`, and the **number of periods** used. Fewer than 8 periods with sales = "too little data": compute but flag, and suggest a manual minimum.
- **Seasonality**: compare the same months year over year if 12+ months exist, or check whether the last 8 weeks differ from the prior average by more than 30%. Flag seasonal SKUs and use the demand for the coming lead-time window (same period last year × growth) rather than the overall average; say which.

## Step 2: safety stock and reorder point

Convert lead time `L` to the same period unit as demand.

- Service level z-values (standard normal): 90% → 1.282, 95% → 1.645, 97.5% → 1.960, 98% → 2.054, 99% → 2.326.
- Constant lead time: `SS = z × σd × √L`
- Variable lead time (if several past lead times give mean `L̄` and std dev `σL`): `SS = z × √(L̄ × σd² + d̄² × σL²)`
- Reorder point: `ROP = d̄ × L + SS` (use L̄ when variable). With periodic review every `R` periods, use `L + R` in place of `L`.
- Round up to whole units.

Show the formula once with one SKU worked through.

## Step 3: order quantity

- EOQ if order cost `S` and annual holding cost per unit `H` are given: `EOQ = √(2 × D × S / H)`, with `D` = annual demand.
- Otherwise: cover a target number of days (ask; default 30 days of demand) plus SS minus net stock.
- Then round up to MOQ and case pack.
- Days of cover = (on hand + on order) ÷ average daily demand.

## Step 4: ABC split

Rank SKUs by revenue over the period: A = SKUs making the top ~80% of revenue, B = next ~15%, C = last ~5% (state the cut-offs used). A items get the closest watch and the higher service level if agreed.

## Step 5: reorder now

A SKU is "reorder now" when `on hand + on order − committed ≤ ROP`. Draft a purchase order per supplier: supplier, SKU, description, quantity, unit (case), requested delivery date, notes. Mark "Draft — for the owner to review and send." Never send or place the order.

## Output

```
# Reorder plan · data <start>–<end> (<period>) · service level <x>% (z = <>)

| SKU | ABC | Avg demand/<period> | σ | Periods used | Lead time (days, est?) | Safety stock | Reorder point | On hand + on order | Days of cover | Suggested order qty | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|

Flags: S = seasonal, O = stockouts in history (demand understated), T = too little data, E = estimated lead time

## Reorder now
| Supplier | SKU | Qty | Why (stock vs ROP) |

## Draft purchase orders (not sent)
<one per supplier>

Worked example (<SKU>): SS = <z> × <σd> × √<L> = <>; ROP = <d̄> × <L> + <SS> = <>
```
