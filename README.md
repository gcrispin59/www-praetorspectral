# www-praetorspectral

Redirects `www.praetorspectral.com` (via GoDaddy CNAME chain) to [https://praetorspectral.com](https://praetorspectral.com).

## DNS (grahamcrispin.com zone at GoDaddy)

| Host | Type | Value |
|------|------|-------|
| `www.praetorspectral.com` | CNAME | `praetorspectral.grahamcrispin.com` |
| `praetorspectral` | CNAME | `www-praetorspectral.netlify.app` |

See [docs/DNS.md](docs/DNS.md).

## Deploy

GitHub: `gcrispin59/www-praetorspectral` → Netlify site `www-praetorspectral`.

**Note:** Visiting https://www-praetorspectral.netlify.app redirects to https://praetorspectral.com (expected).
