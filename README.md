# InvoiceFlow

AI invoice processing for small businesses and bookkeepers.
Upload a supplier invoice, fields are read, totals / duplicates / dates /
missing numbers are checked, problem invoices are flagged for a person to
fix, and approved invoices export as CSV for Xero / QuickBooks.

Less typing. More paid-on-time.

## What's inside
- Landing page with pricing and FAQ
- No-login live demo: dashboard, invoices, upload, review queue,
  suppliers, CSV exports (Generic / Xero / QuickBooks), settings
- Validation: duplicate, totals mismatch, missing number, low confidence,
  future date, due-before-invoice, line-item mismatch
- Seeded fictional demo data, resettable in-app

## Honest demo limits
Extraction in this build is simulated and labelled. Uploaded files are
completed manually in the review queue. Demo data is fictional and held
in the browser tab. For real AI extraction and user accounts, add a
server backend (Next.js API route / Netlify Function) calling an AI
vision model with the API key in environment variables, plus Supabase
Auth/Postgres/Storage. Never put an API key in client code.

## Run locally
```bash
npx serve .
# or
python3 -m http.server 8000
```
Then open http://localhost:8000

## Push to GitHub
```bash
git init
git add .
git commit -m "InvoiceFlow MVP"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/invoiceflow.git
git push -u origin main
```

## Deploy on Netlify
Option A (GitHub): Netlify → Add new site → Import from GitHub →
select this repo → Publish directory: `.` → Deploy.
Option B (drag and drop): Netlify → Sites → drag this folder onto the
deploy area.
`netlify.toml` in this repo already sets the publish directory and
SPA redirect.
