# Tilt.one — Landing Page

This is the simple landing page for [tilt.one](https://tilt.one), deployed on [Vercel](https://vercel.com).

## 🚀 Features
- Clean static landing page (`index.html` + `style.css`)
- Hosted for free on Vercel
- Domain managed on GoDaddy
- Professional email with Zoho Mail (e.g., `hello@tilt.one`)

## 📂 Project Structure
```
tilt-one-site/
├── index.html   # Main page
├── style.css    # Styling
├── vercel.json  # Vercel config
└── README.md    # Project info
```

## ⚡ Deployment
1. Push the repo to GitHub.
2. Go to Vercel → **New Project** → import this repo.
3. Add the domain `tilt.one` and `www.tilt.one` in Project → Settings → Domains.
4. Point DNS in GoDaddy:
   - A Record → `76.76.21.21`
   - CNAME (www) → `cname.vercel-dns.com`
5. Verify domain in Vercel. SSL will be auto-enabled.

## 📧 Email Setup
- MX, SPF, DKIM, DMARC configured via Zoho Mail.
- Create mailboxes like `hello@tilt.one` in Zoho Admin.
