# Nexus Strategic Group LLC — Corporate Website

Static corporate website for **Nexus Strategic Group LLC** (`nexusstrategicgroupllc.com`), designed for GitHub Pages deployment and B2B wholesale distributor / brand partnership vetting.

## Files

- `index.html` — Main landing page (Hero, Credentials, About, Capabilities, Categories, Brand Protection & MAP Standards, Onboarding Steps, Contact & Trade Inquiry Form).
- `styles.css` — Responsive design system matching the Nexus Strategic Group LLC 60-30-10 palette (`#ffffff` white, `#1b2a4a` navy, and `#e4572e` accent).
- `logo.png` — Primary horizontal brand wordmark.
- `favicon.svg` — Browser tab icon.
- `CNAME` — Custom domain configuration (`nexusstrategicgroupllc.com`) for GitHub Pages.
- `robots.txt` & `sitemap.xml` — Search engine indexing metadata.

## Before Publishing (Quick Checklist)

1. **Verify Business Emails:** Confirm that `purchasing@nexusstrategicgroupllc.com` and `info@nexusstrategicgroupllc.com` are active in your domain email host (e.g., Google Workspace, Zoho Mail, or Cloudflare Email Routing), or replace them in `index.html` with your active domain email.
2. **Optional — Add Business Phone & Registered US Address:** Many US wholesale distributors like seeing a US business phone number and registered LLC address in the `#contact` card. You can add them directly inside `.contact-details` in `index.html`.
3. **Optional — Server-Side Form Submissions:** The contact form currently opens a pre-filled `mailto:` draft so it works with zero backend on GitHub Pages. If you prefer direct form submissions without opening an email client, point the `<form>` action to a free Formspree or Web3Forms endpoint.
