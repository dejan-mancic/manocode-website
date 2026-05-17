# manocode.com

Static landing page for Manocode preduzetnik (the studio behind FitExl).

## Local preview

```bash
# any static server works — examples:
npx serve .
# or
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

- `index.html` — single-page landing
- `style.css` — theme tokens (matches FitExl app: black bg, neon-green accent)
- `favicon.svg` — minimal "M" favicon
- `CNAME` — tells GitHub Pages to serve at `manocode.com`

## Deploying via GitHub Pages

1. Create a public GitHub repo (e.g. `manocode-website`)
2. Push this directory as `main`
3. In repo Settings → Pages:
   - Source: **Deploy from a branch**
   - Branch: **main** / `/` (root)
4. Wait ~1 minute; site appears at `https://<user>.github.io/manocode-website`
5. The `CNAME` file in this repo configures the custom domain `manocode.com`
6. At Porkbun DNS for `manocode.com`, add:
   ```
   A     @    185.199.108.153
   A     @    185.199.109.153
   A     @    185.199.110.153
   A     @    185.199.111.153
   CNAME www  <user>.github.io
   ```
7. In GitHub Pages settings, enforce HTTPS once SSL is provisioned (5–60 min).

## Future

- Add more products as they ship
- Optionally swap the brand wordmark for a real logo
- Add `/privacy` and `/terms` pages if/when Manocode itself (not just FitExl) needs them
