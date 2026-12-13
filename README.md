# IDONT Docs — Single-file Edition

Bilingual Persian/English documentation portal for **IDONT PANEL 0.6.1** and **IDONT NODE 0.2.1**.

## Files

- `index.html` — the complete website. Both languages, all page content, CSS, JavaScript, and the logo are embedded in this single file.
- `README.md` — project and GitHub Pages instructions.

No build step, Node.js, PHP, database, external asset folder, or backend is required. The site is static and can be hosted on GitHub Pages.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `IDONT-DOCS`.
2. Upload `index.html` and `README.md` to the repository root (not inside another folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment. The site URL will be `https://YOUR-USERNAME.github.io/IDONT-DOCS/`.

For a custom domain, add it under **Settings → Pages → Custom domain**, then configure the DNS records required by GitHub Pages at your domain registrar. Enable **Enforce HTTPS** after the certificate is ready.

## Local preview

Open `index.html` in a modern browser, or serve this directory with any static HTTP server. No compilation is needed.

## Documentation scope

- Panel and Node installation and operations
- Users, admins, groups, hosts, cores, and inbounds
- MTProto, Cloudflare WARP, and WireGuard
- Security, troubleshooting, and official repository references

## Compatibility note

The documentation intentionally distinguishes Panel-side models from Node runtime support. In particular, the Panel source says per-Inbound usage-coefficient overrides require Node 0.5.8 or newer; the reviewed IDONT-NODE source is 0.2.1 and does not contain the corresponding Inbound-policy runtime implementation. Do not rely on Inbound quotas/coefficient enforcement on Node 0.2.1 until a compatible Node release is installed and verified.

The secondary Panel Subscription listener is a second socket in the same Panel process, uses the same TLS certificate, and is restricted to Subscription routes and `/health`; it is not a second Panel instance.

PasarGuard is acknowledged as the upstream project where relevant. Check the repository LICENSE files for source-code reuse and attribution requirements.

## Validation

The original Persian and English page content, styles, scripts, and logo have been consolidated into one HTML file. The website's language switch now swaps the embedded page without navigating to a separate HTML file. A browser-based live deployment test has not been performed here.
