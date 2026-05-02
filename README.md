# 263 N Castilian Ave — Y Realty Luxury Listing

Static landing page for 263 N Castilian Ave, Thousand Oaks, CA 91320.

- **Listing Agent:** Mark Rader · DRE #01958566 · Y Realty
- **Co-Listing:** Tristan Ahumada
- **MLS:** V1-36056
- **Price:** $1,175,000 · 4 bd / 3 ba · 2,015 sqft · 10,103 sqft lot
- **Production domain:** https://263castilian.com

## Deploy

This is a fully static site — just `index.html` plus the `photos263_clean/` folder.

Deployed to Vercel as a static project. No build step required.

### Vercel settings
- Framework Preset: **Other** (static)
- Build Command: *(leave empty)*
- Output Directory: *(leave empty — root)*
- Install Command: *(leave empty)*

### Custom Domain
Add `263castilian.com` (and `www.263castilian.com`) under Project → Settings → Domains.

DNS at GoDaddy:
- A `@` → `76.76.21.21`
- CNAME `www` → `cname.vercel-dns.com`
