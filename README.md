# NSCTO – holding page (nscto.com)

A temporary "website coming soon" page for the National Specialist Canine Training Organisation. It's a static site with no build step and no JavaScript, about 40 KB in total (about 25 KB actually loaded by a browser).

```
index.html               the page
styles.css               all styling
favicon.svg              browser-tab icon, red "N" on black (/favicon.ico is routed to it)
robots.txt               allows all crawling
vercel.json              serves 503 + Retry-After for every page URL
assets/logo.png          supplied logo, cropped and compressed (640×620, ~16 KB)
assets/apple-touch-icon.png
assets/og-image.png      1200×630 social share image
```

---

## 1. Placeholders to fill in before going live

Search the project for `[` to find every token.

| Token | File | What to put | Required? |
|---|---|---|---|
| `[EMAIL]` (2 places: `href="mailto:[EMAIL]"` and the visible text) | index.html | Public contact email | **Yes** |
| `[PHONE_INTERNATIONAL]`, `[PHONE_DISPLAY]` | index.html (commented out) | e.g. `+441234567890` / `01234 567 890`. Uncomment the block to show it | Optional |
| `[SOCIAL_1_URL]`, `[SOCIAL_1_NAME]` | index.html | e.g. `https://www.linkedin.com/company/…` / `LinkedIn` | Optional. Delete the `<ul class="social">` if you have none |
| `[SOCIAL_2_URL]`, `[SOCIAL_2_NAME]` | index.html | As above | Optional |
| Brand colours | styles.css `:root` | Currently black `#111111` + red `#B30000`, sampled from the logo (the red is darkened slightly so text passes WCAG AA). Swap in exact brand hex codes if you have them | Optional |

Don't deploy with `[EMAIL]` still in place: visitors would see a broken link.

---

## 2. Deploy to Vercel (as its own project)

**Option A: CLI (fastest)**

```bash
cd nscto
npx vercel@latest          # first run: log in, choose "create new project", name it e.g. nscto-holding
npx vercel@latest --prod   # deploy to production
```

When it asks about settings, choose Framework **Other**, leave the Build Command empty and set the Output Directory to `.`.

**Option B: Git**
Push this folder to a new GitHub repo, then in Vercel go to **Add New… → Project → Import** that repo and choose Framework preset **Other** with no build command. Every push to `main` then redeploys.

### Add the domain
Go to Project → **Settings → Domains**, add `nscto.com` and `www.nscto.com`, and set one to redirect to the other. `nscto.com` should be primary, to match the canonical tag. Vercel then shows the exact DNS records it wants.

---

## 3. DNS records

> **Before anything else, confirm who controls the DNS for nscto.com** (registrar, the old web host, an IT provider or Cloudflare). Get the login, or get that person on standby. Also find out whether **email** runs on this domain: you'll only be changing the web records, and the MX/TXT records must stay as they are.

Add or replace these at the current DNS host. **Don't change the nameservers.** Moving nameservers to Vercel would drop your existing email records unless you recreate them all.

| Type | Name / Host | Value | Notes |
|---|---|---|---|
| A | `@` (nscto.com) | `76.76.21.21` | Replace any existing A/AAAA records for `@`. Newer Vercel dashboards may show a different IP (e.g. `216.198.79.1`). **Use whatever Vercel's Domains page shows** |
| CNAME | `www` | `cname.vercel-dns.com` | Again, Vercel may show a project-specific value like `xxxx.vercel-dns-0xx.com`. Use that |

Tips:
- If you can, lower the TTL on the existing records to 300 seconds a few hours before the switch.
- If there's a **CAA** record, it must allow `letsencrypt.org`, or Vercel can't issue the SSL certificate.
- If the DNS is on Cloudflare, set these records to **DNS only** (grey cloud).
- Vercel's Domains page turns green and issues SSL automatically, usually within minutes of DNS propagating.
- Leave **MX, SPF/DKIM/DMARC TXT** and any other records alone.

---

## 4. The 503 setup and how to verify it

`vercel.json` uses the `routes` syntax, which is the one that supports `status`:

- `/robots.txt`, `/favicon.svg`, `/favicon.ico`, `/styles.css` and `/assets/*` are served normally with **200**. This matters for robots.txt in particular: if robots.txt returns a 5xx, Google stops crawling the whole site.
- **Every other path**, including `/` and all your old URLs, returns `index.html` with **`503 Service Unavailable`**, **`Retry-After: 86400`** and `Cache-Control: no-store`.

Browsers render a 503 body normally, so the page displays exactly as it would with a 200. That's why the 503 approach was kept rather than falling back to a 200.

Verify after deploying. Test the `*.vercel.app` production URL first, then the real domain:

```bash
curl -I https://nscto.com/
```
Expect: `HTTP/2 503`, `retry-after: 86400`, `content-type: text/html…`

```bash
curl -I https://nscto.com/some-old-page
```
Expect: `HTTP/2 503` (any path serves the holding page)

```bash
curl -I https://nscto.com/robots.txt
```
Expect: `HTTP/2 200`

```bash
curl -I https://nscto.com/styles.css
```
Expect: `HTTP/2 200`

```bash
curl -sI https://www.nscto.com/ | grep -i -E '^(HTTP|location)'
```
Expect: a redirect to `https://nscto.com/`

### Important caveats about 503
1. **It's only for a short gap.** Google treats a 503 as temporary for roughly a few days. If it carries on for **more than about 1–2 weeks**, Google starts treating it as a hard error and drops URLs from the index, which is the opposite of what you want. If the redesign is more than a week or two away, switch to a 200 (see below) and accept that Google will index the holding page in the meantime.
2. **Lighthouse SEO will flag it.** On the live 503 URL, Lighthouse's SEO audit "Page has unsuccessful HTTP status code" fails and the SEO score drops below 95. That's expected and harmless. The page itself scores **100/100/100/100** (Performance, Accessibility, Best Practices, SEO) when served with a 200, which was tested locally.
3. **Social link previews** (LinkedIn, Facebook, Slack) may not render a preview card for a URL that returns 503.

**To switch to a normal 200:** in `vercel.json`, delete the `"status": 503,` line and the `"Retry-After"` header, then redeploy.

---

## 5. Swapping in the full redesign without downtime

Recommended: build the redesign as a **separate Vercel project**, in the same Vercel team as this one.

1. Deploy the redesign and test it fully on its own `*.vercel.app` URL. Make sure it returns **200** (no copy of this `vercel.json`) and includes 301 redirects from any old URLs that are changing.
2. Open the redesign project and go to **Settings → Domains**, then add `nscto.com` and `www.nscto.com`. Vercel sees they belong to the holding project and offers to **move** them. Confirm.
3. The switch happens at Vercel's edge in seconds. **No DNS change is needed**, because both projects use the same Vercel IP and CNAME, and the SSL certificate carries over.
4. Run `curl -I https://nscto.com/`. It should now return `HTTP/2 200`.
5. **Rollback** is the same move in reverse: add the domains back to the holding project.
6. Afterwards, submit the new sitemap in Google Search Console. Keep the holding project for a week or two in case you need to roll back, then delete it.

The alternative is to deploy the redesign into **this same** project, by pushing it to the same repo or running `vercel --prod` from the redesign folder. That works too, and Vercel's **Instant Rollback** gives you a one-click undo. Either way, make sure the 503 `vercel.json` doesn't ship with the redesign.
