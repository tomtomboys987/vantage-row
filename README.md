# Vantage Row (demo vehicle marketplace)

A static website: one `index.html` file. No build step, no installs.

- React 18.3.1, Three.js r128 and htm 3.1.1 load from public CDNs inside index.html
- Fonts: Google Fonts (Syne, Manrope)
- Navigation uses URL hashes (#browse, #listing-3), so no server rewrites are needed

## Deploy on Vercel
Framework Preset: Other | Build Command: (empty) | Output Directory: (empty, project root) | Install Command: (empty)

## Demo status
Listings are sample data. Login, forms, dashboards and payments are interface-only.
To go live later, replace the RAW inventory array and the Demo form component in index.html
with calls to your database, auth provider and payment gateway.
