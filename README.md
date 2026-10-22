# PassVault

**PassVault** is a self-hosted, minimalist, zero-knowledge
[pastebin](https://en.wikipedia.org/wiki/Pastebin), live at
**https://passvault.info**. Data is encrypted and decrypted **in the browser**
using 256-bit AES in
[Galois Counter mode](https://en.wikipedia.org/wiki/Galois/Counter_Mode) — the
server only ever stores ciphertext and has no way to read your content.

PassVault is a lightly customized fork of
[PrivateBin](https://github.com/PrivateBin/PrivateBin) (itself a fork of ZeroBin
by [Sébastien Sauvage](https://github.com/sebsauvage/ZeroBin)), rebranded and
tuned for a specific deployment. See [Relationship to PrivateBin](#relationship-to-privatebin).

## Current state

| | |
|---|---|
| Live URL | **https://passvault.info** |
| Upstream base | PrivateBin **2.1.0** |
| Runtime | **PHP 8.4** (FrankenPHP) |
| Front-end template | **Bootstrap 5** |
| Storage | Filesystem (`/app/data`, persistent volume) |
| Hosting | [Railway](https://railway.app) via [Railpack](https://railpack.com) + FrankenPHP/Caddy |
| DNS / edge | [Cloudflare](https://www.cloudflare.com) (proxied, SSL/TLS mode **Full**); registrar: Hostinger |
| Analytics | Cloudflare edge — cookieless (visitors, geography, referrers) |
| Language | English only |

## Features (as configured)

- End-to-end encrypted documents; the server has zero knowledge of content.
- **Password protection** for documents (optional per document).
- **Burn-after-reading** (preselected by default).
- **Expiry** options: 1 hour, 1 day, **3 days**, 1 week (default: 1 week).
- Formats: Plain Text, Source Code (syntax highlighting), Markdown (with preview).
- QR code and e-mail sharing of document links.
- Rate limiting (10 s between posts per visitor, keyed off the real client IP —
  see the Cloudflare note under [Configuration](#configuration)).

Disabled in this instance: discussions/comments, file uploads, language
selection, compression, and the URL shortener.

## Security

- Served over **HTTPS** with **HSTS** (`max-age=1y; includeSubDomains; preload`).
- **Security headers on every response** — set at the Caddy layer (not just in
  PHP) so static assets get them too: `X-Content-Type-Options: nosniff`,
  `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`; `X-Powered-By` stripped.
- **No wildcard CORS** — PrivateBin's API sets `Access-Control-Allow-Origin: *`
  for cross-origin tooling; this single-instance deployment is same-origin only,
  so the Caddyfile strips the `Access-Control-*` headers (ZAP "Cross-Domain
  Misconfiguration"). The same-origin UI is unaffected.
- **Two-tier Content-Security-Policy:**
  - HTML pages get PrivateBin's rich policy (`default-src 'none'`,
    `script-src 'self'`, `frame-ancestors 'none'`, sandboxed) with
    **`connect-src 'self'`** (tightened from the upstream `*` default).
  - Every **other** response (static assets, 404s, …) gets a locked-down
    `default-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'; sandbox`.
    The Caddyfile applies this as a *default* (only when the response has no CSP),
    so it covers non-PHP responses without overriding the HTML policy. It
    includes the directives that don't fall back to `default-src`
    (`frame-ancestors`/`base-uri`/`form-action`) and no `unsafe-inline`.
  - `Secure` + `SameSite=Lax` cookies.
- Fronted by **Cloudflare** (proxied, SSL/TLS mode **Full**); TLS is terminated
  at the edge. **Zero-knowledge is preserved** — content is encrypted in the
  browser and the key lives in the URL fragment (`#…`), so neither Cloudflare nor
  Railway ever sees plaintext or decryption keys.
- A custom `Caddyfile` returns **404** for source/metadata paths
  (`*.md`, `composer.*`, `/vendor/*`, `/bin/*`, `/tst/*`, `/cfg/*`, …), since
  Caddy does not honor PrivateBin's `.htaccess` protections.
- Runs a current, supported PHP (8.4) and PrivateBin **2.1.0** (latest; ships
  **DOMPurify 3.4.17**). 2.1.0 removed jQuery (vanilla JS front-end).
- **Markdown `class`/`style` stripping (GHSA‑w873‑3ghv‑hmh6).** This fork
  forbids `class` and `style` on Markdown-rendered HTML so an attacker can't
  apply Bootstrap `modal` classes to forge fake login popups. Note: upstream
  2.1.0's own fix (`ALLOWED_ATTR: ['href']`) is a **no-op** because the config
  keeps `USE_PROFILES: {html:true}`, which makes `ALLOWED_ATTR` additive — so
  we add an explicit `FORBID_ATTR: ['class','style']` (verified against
  DOMPurify 3.4.17). See the customization list below.
- Asset cache-busters (`?v=…`) are an **opaque hash of the file mtime**, not the
  raw Unix timestamp, so they don't disclose deploy times (ZAP "Timestamp
  Disclosure").
- Header/CSP hardening was validated against OWASP **ZAP** scans. The remaining
  findings are by-design and accepted: the `lang` cookie without `HttpOnly` (a
  UI-preference cookie the JS must read — no secret, and already `Secure` +
  `SameSite=Lax`), and missing CSP/anti-clickjacking headers on the
  Cloudflare-generated `http`→`https` **redirect** (a 301 has no rendered body to
  clickjack or inject into). The `content-autofill.googleapis.com` HSTS finding
  is Chrome's own autofill-telemetry request, not this site.

## Configuration

Runtime configuration lives in `cfg/conf.php`. Because Railpack/FrankenPHP's
working directory is not the app root, the config is located via the
**`CONFIG_PATH=/app/cfg`** environment variable (set in Railway), and the data
directory is pinned to the mounted volume with `dir = "/app/data"`.

Deployment-specific settings of note:
- `basepath = "https://passvault.info/"` — used for absolute/OpenGraph URLs.
- `[traffic] header = "CF_CONNECTING_IP"` — because the app sits behind
  Cloudflare's proxy, the real visitor IP arrives in the `CF-Connecting-IP`
  header. Rate limiting keys off that (with a `REMOTE_ADDR` fallback); otherwise
  every request would look like it came from Cloudflare's IP.

Full reference: the [PrivateBin configuration
wiki](https://github.com/PrivateBin/PrivateBin/wiki/Configuration).

## Domain & DNS

`passvault.info` is registered at **Hostinger**, but its **nameservers point to
Cloudflare**, which manages DNS. In Cloudflare:
- Apex `passvault.info` → **proxied (orange-cloud) CNAME** to the Railway target
  (Cloudflare flattens the apex CNAME to an A record automatically).
- `_railway-verify` **TXT** record for Railway's domain verification.
- **SSL/TLS mode must be `Full`** (not Full-strict — it breaks with Railway; not
  Flexible — it causes redirect loops).

Proxying (orange cloud) is what enables the edge analytics and lets Cloudflare
absorb bot traffic; it does not affect the zero-knowledge guarantee.

## Deployment

The Railway service auto-deploys on push to `master`:

```bash
git push origin master
```

Railpack detects PHP from `composer.json`, runs `composer install`, and serves
the app with FrankenPHP using the repository's custom `/Caddyfile`.

Notes for maintainers:
- **PHP version** is pinned in `composer.json` (`require.php` + `config.platform.php`)
  and `composer.lock` (`platform-overrides`). Use a single constraint like
  `^8.4` — Railpack's resolver cannot handle `||` (OR) constraints.
- The persistent data volume is mounted at `/app/data`; documents survive
  redeploys. Existing PrivateBin filesystem data is read as-is (no migration).

## Editing bundled assets (important)

Every bundled `js/` (and `css/`) file has a **Subresource Integrity** hash in
`lib/Configuration.php`. If you edit an asset without updating its hash, the
browser silently refuses to load the script and the app hangs on *"Loading…"*.
After changing any asset, regenerate the hashes:

```bash
python3 bin/update-sri.py          # rewrite stale hashes
python3 bin/update-sri.py --check  # verify (non-zero exit if stale) — good for CI
```

## Relationship to PrivateBin

PassVault tracks upstream PrivateBin and re-applies a small set of
customizations on upgrade:

- **Branding** — name "PassVault", rebranded icons/favicons, `manifest.json`;
  footer version number, tagline and info text removed.
- **Custom theme** — `css/bootstrap5/passvault.css` (smaller 14px base, monospace
  editor surface, tighter toolbar, soft theme-aware borders), linked from
  `tpl/bootstrap5.php` after `privatebin.css`.
- **Custom 3-day expiry** — a rewritten `Helper.durationToSeconds` in
  `js/privatebin.js` that parses plural units (so the `3days` expiry key works).
- **defaultformatter fix** — `Controller.newPaste()` in `js/privatebin.js` reads
  `Model.getFormatDefault()` instead of hardcoding `'plaintext'`, so
  `defaultformatter` (set to **`markdown`**) is honored on load and on "New".
  Upstream bug — worth removing this patch once fixed upstream.
- **openDiscussionOption null-guard** (`js/privatebin.js`) — PrivateBin 2.1.0's
  jQuery→vanilla rewrite left `openDiscussionOption.classList` unguarded in
  `TopNav.showCreateButtons`/`hideCreateButtons`/`resetInput`; with
  `discussion = false` that element isn't rendered, so `getElementById` returns
  `null` and **init crashes (app stuck on "Loading…")**. We guard the three
  sites (matching upstream's own `if (openDiscussionOption)` pattern elsewhere).
- **Markdown `class`/`style` hardening** — `FORBID_ATTR: ['class','style']` added
  to `purifyHtmlConfig` in `js/privatebin.js` (the real fix for
  GHSA‑w873‑3ghv‑hmh6; see Security above). `id` is intentionally left allowed
  so showdown's heading/table-header anchors keep working.
- **Asset cache-busting** — `lib/View.php` appends the file mtime to
  non-versioned assets so edits reload reliably.
- **Security hardening** — `/Caddyfile` sets security headers on all responses
  (HSTS, nosniff, `X-Frame-Options`, `Referrer-Policy`), strips `X-Powered-By`,
  blocks source/metadata paths, and applies a locked-down CSP as a *default*
  (Caddy `?Content-Security-Policy`) to every response that lacks one — static
  assets and 404s — without overriding the app's HTML CSP; `conf.php` `cspheader`
  tightens `connect-src` to `'self'`. (DOMPurify 3.4.17 now ships from upstream,
  so it is no longer a fork override.)
- **Deployment glue** — `bin/update-sri.py`, PHP version pin, `robots.txt`
  opt-out; `conf.php` `basepath` and `[traffic] header = CF_CONNECTING_IP`.
- **Trimmed** — English-only i18n; `symfony/polyfill-php80` dropped (inert on
  PHP 8+).

To upgrade the upstream base, re-base on a clean PrivateBin release and re-apply
the items above, then regenerate SRI hashes and redeploy.

## Credits & license

PassVault is built on [PrivateBin](https://github.com/PrivateBin/PrivateBin).
All credit for the underlying zero-knowledge pastebin design and implementation
goes to the PrivateBin authors and contributors. Distributed under the
[zlib/libpng license](LICENSE.md), the same license as PrivateBin.
