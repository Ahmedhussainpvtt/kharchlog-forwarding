# kharchlog.in to kharchlog.com

Every known Kharch Log URL on `kharchlog.in` soft-redirects to the same path on `kharchlog.com`.
`robots.txt` blocks indexing of `.in` so Search Console keeps the real site on `.com`.

GitHub Pages cannot send a true HTTP 301. For a permanent 301 on every path (best for SEO), put `kharchlog.in` on Cloudflare free DNS and add a redirect rule:
`kharchlog.in/*` -> `https://kharchlog.com/$1` (301).

## DNS (GoDaddy), if still on GitHub Pages

| Type | Name | Value |
|------|------|--------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `Ahmedhussainpvtt.github.io` |

Turn **OFF** GoDaddy Domain Forwarding while using GitHub Pages.
