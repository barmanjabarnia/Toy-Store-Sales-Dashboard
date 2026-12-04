# 🧸 Toy Store Commercial & Supply Chain Intelligence Dashboard

An executive-level analytical report built in Power BI to evaluate revenue performance, regional retail trends, stock health, and product-line profitability across a multi-branch toy retailer.

---

## 1. Executive Overview

![Dashboard Overview](dashboard-overview.webp)

### Key Performance Indicators (YoY Analysis)
- **Top-Line Growth:** Revenue expanded by **+30.86%** ($6.96M vs. $5.32M LY).
- **Volume Expansion:** Total transaction counts surged **+40.75%** (541K vs. 384K LY), indicating solid market penetration and increased foot traffic.
- **Gross Profit:** Rose by **+16.04%** ($1.82M vs. $1.57M LY).
- **Cost Warning:** Operational and acquisition costs increased by **+37.08%** ($5.14M vs. $3.75M LY).

### Business Insights & Takeaways
1. **The Margin Squeeze:** Costs (+37.08%) outpaced total revenue (+30.86%), which explains why profit growth (+16.04%) lagged volume growth. This highlights an immediate need to re-negotiate vendor purchase prices or adjust retail pricing.
2. **Category Trajectory:** 
   - **Toys** remains the primary cash cow ($2.3M revenue).
   - **Art & Crafts** is the breakout growth category (+251.9% YoY growth to $1.8M), representing the best return on marketing investment.
   - **Electronics** contracted by **-27.8%**, signaling either shifting consumer taste or uncompetitive assortment that needs rationalization.
3. **Footprint Distribution:** **Downtown stores** dominate performance ($4.0M), capturing more than double the revenue of Commercial ($1.6M), Residential ($0.8M), and Airport ($0.6M) locations combined.
4. **Target Tracking:** Current cumulative revenue sits comfortably above pace toward the **$8.0M annual target**, peaking strongly through Q2/Q3 compared to the prior-year baseline.

---

## 2. Store Performance & Regional Drill-Through

![Store Performance](Screenshot%202026-12-03%20194516.webp)

### Regional Distribution & Channel Mix
- **Downtown Dominance:** Captures **56.9%** of store network sales, followed by Commercial corridors (**22.7%**) and Residential zones (**11.5%**).
- **Store-Level Momentum:** Outlying branches such as *Culiacan 1* (+104% YoY), *Puebla 1* (+90% YoY), and *Monterrey 3* (+81% YoY) lead network growth rates, proving substantial headroom outside the capital city.

### Operational Inventory Health
- The embedded inventory monitor translates daily velocity into **Days of Stock Remaining** to protect revenue continuity:
  - **Fast Order (Red / Critical):** Products like *Mini Ping Pong Set*, *Magic Sand*, and *Playfoam* sit at **0 days of stock on hand**, representing immediate lost sales and replenishment emergencies.
  - **Order (Amber / Urgent):** High-velocity items like *PlayDoh Playset* (1 day remaining) and *Nerf Gun* (2 days remaining) require proactive supplier re-orders before stockouts hit.
  - **OK (Green):** Stable items like *Teddy Bear* (3 days) and *PlayDoh* (7 days) indicate balanced inventory turns.

---

### Interactive Map Tooltip & City Drill-Through

![City Drill-Through - Oaxaca](Screenshot%202026-12-03%20194623.webp)
![City Drill-Through - Hermosillo](Screenshot%202026-12-03%20194606.webp)

- **Hover Tooltip (Local Context):** Hovering over regional clusters exposes local revenue splits and monthly seasonality without cluttering the screen.
- **Drill-Through (Root-Cause Investigation):**
  - **Local Assortment Profiling:** In *Oaxaca*, Toys drive **41.59%** of revenue, with *Lego Bricks* generating $51K at the top end, while items like *Plush Pony* generate only $0.3K.
  - **High-Margin Anchors:** In *Hermosillo*, top-line revenue is dominated by *Colorbuds* ($148K revenue, generating a strong $79K profit) and *Lego Bricks* ($146K revenue, yielding $18K profit).
  - **Commercial Decision:** Store managers can eliminate regional bottom-5 underperformers and reallocate shelf space to products with proven regional demand.

---

## 3. Product Portfolio & Custom Visual Indicators

![Products Performance](ToystoreProducts.webp)

### Revenue vs. Volume Dynamics
- **Volume Drivers vs. Profit Drivers:** High-volume items like *Barrel O' Slime* (61.2K units sold) generate healthy traffic, but premium products like *Lego Bricks* ($1.06M YTD revenue) and *Colorbuds* ($0.23M YTD profit) drive enterprise liquidity.

### Custom Inline Visual Measures (Business Readout)
Rather than relying on raw numbers, integrated micro-visuals deliver instant performance assessments:

1. **Profit Progress Bar:**
   - Visualizes **Profit Margin (%)** against product revenue.
   - Shows at a glance which items yield high margin efficiency (e.g., *Jenga* at **70.1%**, *Mini Basketball Hoop* at **64.0%**) versus low-margin anchors (e.g., *Dino Egg* at **9.1%**).
   - **Actionable Insight:** Protects teams from over-discounting high-volume products that carry thin margins.

2. **Revenue vs. LY Benchmark Line:**
   - Compares current revenue (horizontal bar) against last year's performance (white benchmark line).
   - **Bar extends beyond the line:** Product has expanded its market share over last year.
   - **Bar falls short of the line:** Product is suffering sales decay and requires promotional support or clearance.

---

## 4. Strategic Executive Summary

| Strategic Pillar | Core Finding | Recommended Action |
| :--- | :--- | :--- |
| **Profitability** | Costs (+37.1%) are eroding revenue gains (+30.9%). | Audit COGS and shipping overhead; renegotiate supplier wholesale price tiers. |
| **Product Portfolio** | Art & Crafts is booming (+251.9%); Electronics is shrinking (-27.8%). | Increase working capital allocation to Art & Crafts and downscale Electronics inventory. |
| **Retail Footprint** | Downtown locations generate 56.9% of all revenue. | Tailor store planograms by tier—prioritize high-margin SKUs in high-rent Downtown flagships. |
| **Supply Chain** | Several key revenue generators show **0 to 1 day** of inventory remaining. | Implement automated stock trigger alerts to avoid frequent out-of-stock events during peak months. |
