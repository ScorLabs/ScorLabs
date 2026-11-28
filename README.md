# ScorLabs official website

Static official site for `scorlabs-ai.com`. It uses the supplied ScorLabs mark and local system fonts, with no build step, external scripts, analytics, or CDN dependencies.

Serve this directory with any static HTTP server for preview. Production hosting must provide HTTPS. `_headers` is a deployment template for hosts that support that file format; other servers must configure equivalent response headers themselves.

Workspace calls to action open `https://platform.scorlabs-ai.com/`, the live ScorLabs Console web service. The homepage also retains an explicit local-workspace link to `http://127.0.0.1:8000` for visitors running the platform locally on their own device. Both modes work with the ScorResearch plugin. This public site does not publish private plugin source code or internal contracts, and does not host account credentials, API keys, or private plugin bundles. The capability notice reflects verified runtime status (`ScorResearch 1.0.6` default, opt-in `1.1.0-preview.28` preview candidate with cold rollback, closed-beta account/audit hardening) and must be updated only when verified deployments and evaluations support it.

## Static platform entry maintenance

`platform/` contains exactly `index.html` and `_headers` and is deployed as the standalone `scorlabs-platform-entry` assets-only Cloudflare Worker (`workers.dev` local-entry / fallback page), separate from the official site's GitHub Pages publication and the live `platform.scorlabs-ai.com` console service. To update the static entry with an authorized Cloudflare login, run `npm exec --yes --package=wrangler@4.163.0 -- wrangler deploy --config wrangler.platform.jsonc`. The config uploads only `platform/`, contains no account credential, and preserves the existing worker name. Do not upload private runtime files, backend code, data, secrets, or credential configuration.

The static entry contains no scripts, cookies, forms, third-party assets, or API proxy. `_headers` supplies CSP, no-sniff, referrer and no-store policies. Its `style-src` SHA-256 must match the exact inline `<style>` content in `platform/index.html`; update the hash whenever the CSS changes. After each upload, verify the worker URL's TLS, rendered content, and actual response headers. Updating this static worker does not upgrade or deploy the separate live console backend at `platform.scorlabs-ai.com`.

The supplied logo's image pixels are unchanged. The asset copy was checked for and stripped of PNG text/EXIF metadata chunks if present. No private project paths, release artifacts, or account data are included in the public site files.
