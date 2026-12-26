# ShopLedger

ShopLedger is a Node.js and Express point-of-sale app for a retail or wholesale shop. Staff can record sales, manage customer credit (Khata), print GST invoices, and compare invoice figures with the order ledger.

## Run locally

Install Node.js and npm, then run these commands in a terminal.

```sh
git clone https://github.com/SakshiSharma-1007/ShopLedger.git
cd ShopLedger
npm install
npm start
```

Open [localhost:3000](http://localhost:3000). The server serves the browser interface directly, so there is no separate build step. To use another port in PowerShell, run `$env:PORT = "3001"` before `npm start`.

**Use a disposable copy for experiments.** Orders, cancellations, and settlements write directly to `data/db.json`. Keep a backup before trying these operations. Run the app in a trusted local environment because most routes have no authentication.

## Explore the app

1. Choose products and quantities, then preview the subtotal, coupon discount, and GST.
2. Record a sale or select a registered customer to charge their Khata account.
3. Open the order register to print an invoice. The GST reconciliation report compares invoice tax and totals with the saved order.
4. Use the customer ledger to review balances and record repayments.

## Code map

| Path | Responsibility |
| --- | --- |
| `server.js` | Express startup, static files, API routing, and printable invoices |
| `config.js` | Shop details, HSN tax slabs, coupons, and inventory settings |
| `routes/` | Product, order, customer, and reporting endpoints |
| `lib/` | Pricing, tax, stock, credit, invoicing, reporting, and JSON storage |
| `public/` | HTML, CSS, and browser JavaScript |
| `data/db.json` | Products, orders, customers, settlements, and audit history |

## Fixes and tests

The following changes live on separate branches in this fork. To run a branch's tests, switch to it and run `node --test` with Node.js 22. The `npm test` script on `main` is a placeholder.

| Branch | Upstream pull request |
| --- | --- |
| `fix-invoice-gst` | [Invoice GST and coupon calculations](https://github.com/JayanGupta/ShopLedger/pull/709) |
| `fix-sellable-stock-cancellation` | [Last-unit sales and stock restoration](https://github.com/JayanGupta/ShopLedger/pull/719) |
| `fix-order-history-khata` | [Order dates and Khata settlements](https://github.com/JayanGupta/ShopLedger/pull/714) |

## License

ISC, as specified in `package.json`.
