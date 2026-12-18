# Absolute Attestation website

Static trilingual site (English / Hindi / Marathi) for GitHub Pages.

## Deploy
1. Push all files in this folder to the repository root (keep `.nojekyll` and `CNAME`).
2. Repo **Settings → Pages**: deploy from branch `main`, folder `/ (root)`.
3. Custom domain: `www.absolute-attestation.com`, tick **Enforce HTTPS**.
4. DNS at your registrar: `CNAME www → <github-username>.github.io`; apex `@` A records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
5. Submit `https://www.absolute-attestation.com/sitemap.xml` in Google Search Console and Bing Webmaster Tools.

## Before launch
- Replace placeholder phone `+91 98XXX XXXXX` / `+919800000000` in all files.
- Send a test enquiry from each language (form uses Web3Forms).
