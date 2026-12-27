# bencepor.com

A static site: `index.html`, `style.css` and a self-hosted font. There is no build step.

Preview locally with `python3 -m http.server` in this folder.

## Hosting on GitHub Pages

1. In the repository, open Settings > Pages, deploy from the `main` branch, and set the custom domain to `bencepor.com`.
2. In Cloudflare DNS, add `A` records for `@` to 185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153, and a `CNAME` for `www` to `bencepor.github.io`. Set them to "DNS only".
3. When GitHub offers it, turn on Enforce HTTPS.
