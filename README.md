# Store Pulse

A one-screen weekly check-up for small Shopify stores. Upload your orders export and get:

- **A headline:** is revenue up or down over the last 30 days?
- **Weekly revenue chart** with the last 4 weeks' average marked
- **Vitals:** revenue, orders, average order value, repeat-customer rate, with a toggle for the last 30 days or this week (each vs the period before)
- **Best sellers** and how concentrated revenue is in your top 3 products
- **Cooling off:** steady sellers whose units fell 20% or more
- **3 things to focus on this week:** plain-English actions, each with the numbers behind it (Why) and a next step (Do this)

**Live tool:** https://amancherla04.github.io/store-pulse/
**Case study:** https://docs.google.com/document/d/1xqimc-zoX6uKDkuhDTC14taNRDTRqQe1Ee0IdJkJDhI/edit

## Why

Small merchants have plenty of data but no clear answer to "what should I do this week?" Store Pulse turns the export they already have into a short list of actions. See the case study for the research, decisions and what I left out.

## How to use

1. In Shopify admin, go to **Orders → Export → Plain CSV file**.
2. Open the tool and click **Upload orders CSV** (or drop the file on the page).
3. Or click **Use sample store** to see it with made-up data.

Your file is read in the browser only. Nothing is uploaded or stored.

## How it works

- Single `index.html`, plain JavaScript, no libraries or build step.
- Parses the CSV in the browser and groups line items by order `Name`.
- Skips refunded and voided orders.
- Compares the latest 30 days to the 30 days before.
- Flags "cooling off" only for products with at least 5 units in the earlier period, so tiny sellers don't trigger false alarms.

Columns used: `Name`, `Created at`, `Total`, `Email`, `Financial Status`, `Lineitem name`, `Lineitem quantity`, `Lineitem price`.

## Run locally

Open `index.html` in any browser.

---

Independent side project by Gowri Amancherla. I scoped and designed it as the PM and built it with AI coding tools. Not affiliated with Shopify.
