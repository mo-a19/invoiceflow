# InvoiceFlow: AI Invoice Processing

Less typing. More paid on time.

InvoiceFlow turns supplier invoices into approved records for small businesses and bookkeepers. Upload an invoice, the fields are read, the totals, duplicates and dates are checked, problem invoices go to a person to fix, and approved invoices export as CSV for Xero or QuickBooks.

**Live demo:** https://mo-invoiceflow.netlify.app

![InvoiceFlow landing page](docs/screenshot.png)

## Features

- **No-login live demo:** dashboard, invoices, upload, review queue, suppliers, exports and settings
- **Validation checks:** duplicates, totals mismatch, missing invoice number, low confidence, future date, due date before invoice date, and line-item mismatch
- **Review queue** so no flagged invoice is approved automatically
- **CSV export** in Generic, Xero and QuickBooks layouts
- **Seeded demo data** that can be reset in the app
- **Landing page** with pricing and FAQ

## Tech stack

| Part | Used |
| --- | --- |
| Front end | HTML, CSS, vanilla JavaScript (single page) |
| Data | Held in the browser tab |
| Hosting | Netlify (`netlify.toml` sets the publish folder and SPA redirect) |

## Run locally

No build step.

```bash
git clone https://github.com/mo-a19/invoiceflow.git
cd invoiceflow
python3 -m http.server 8000
```

Open http://localhost:8000.

## Demo limits

- Field extraction is simulated and labelled. Uploaded files are completed by hand in the review queue.
- All suppliers and invoices are fictional.

## Production path

Add a server back end (a Next.js API route or Netlify Function) that calls an AI vision model, with the API key in environment variables, plus Supabase Auth, Postgres and Storage for accounts and files. API keys never go in client code.
