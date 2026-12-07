# D2C Profit Calculator (COD + GST)

Single-file calculator for Indian D2C / COD ecommerce. No build step, no dependencies.

## Publish on GitHub Pages
1. Create a repo (e.g. `profit-calculator`) and upload `index.html` + `README.md`.
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
3. Live at `https://<your-username>.github.io/profit-calculator/` in ~1 minute.

## Logic (same as the Excel)
- Confirmed = Orders × Confirm %; Delivered = Confirmed × Delivery %; RTO = Confirmed − Delivered
- All prices/costs divided by (1 + GST) to get ex-GST values
- Product cost on delivered; forward courier + packaging on confirmed; RTO courier on RTO; ads = CPP × total orders
- Breakeven CPP = (Revenue − non-ad costs) ÷ Orders × (1 + GST)
- Signal: CPP < 80% of breakeven → STRONG SCALE; < breakeven → SAFE SCALE; else STOP SCALING
- Net profit = ex-GST revenue − ex-GST costs. Net GST payable is shown for information only (it is pass-through, not a cost).
