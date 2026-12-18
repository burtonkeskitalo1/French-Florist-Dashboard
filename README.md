# French Florist — Franchise Breakeven & Ops Model

Static site. No build step, no dependencies to install.

    index.html        the page
    vendor/d3.min.js  charting library (vendored, no CDN call)
    data/*.csv        the seven sample datasets

## Deploy to Vercel

**Option A — CLI (fastest)**

    npm i -g vercel
    cd <this folder>
    vercel            # answer the prompts; accept "Other" as framework
    vercel --prod

**Option B — Git**

Create a repo, commit this folder at the root, then in Vercel:
New Project → Import the repo → Framework Preset **Other** →
leave Build Command and Output Directory empty → Deploy.

## IMPORTANT — the data is illustrative

The 23 store names come from the public location list on frenchflorist.com.
Every number attached to them is a modelled assumption, as are the unit cost
structure and corporate overhead. The banner at the top of the page says so.
Do not remove it.

To swap in real figures, replace the CSVs in data/ keeping the same column
headers. Nothing else needs to change.
