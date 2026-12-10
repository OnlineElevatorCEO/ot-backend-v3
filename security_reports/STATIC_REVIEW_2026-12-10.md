# Static security review — ot-backend-v3

Date: 2026-12-10 (UTC+03:00 date context)  
Scope: `main` branch, **24 first-party text files** listed below. No source or dependencies executed.

## Confirmed high-risk finding

- File: `index.js`, line 3 in the original revision.
- Original commit: [f3382e9bc55c7c7b9346cc298578bf6661def649](https://github.com/OnlineElevatorCEO/ot-backend-v3/commit/f3382e9bc55c7c7b9346cc298578bf6661def649), visible author date 2025-12-14.
- A Base64-encoded expression was decoded and passed to `eval`. The decoded statement uses a timer and Node `child_process.exec` to attempt a reverse-shell connection to an external network endpoint. **Do not execute it.**
- Remediation: this branch removes that one statement from `index.js`. Removing it does not prove absence of a compromise in previously deployed systems.
- `package.json` specifies `server.js` as the default entry point; whether the suspicious `index.js` was ever executed remains unknown.

## File scan — read only

Checked the following 24 paths from the repository's default-branch tree, excluding tracked dependencies, `.env`, `.env.example`, and `package-lock.json`:

```
.gitignore
config/db.js
controllers/productController.js
data/products.json
db/create-tables.sql
db/db.js
db/init-db.js
db/products_table.sql
db/test-db.js
ecosystem.config.js
index.js
package.json
routes/appRoutes.js
routes/categories.routes.js
routes/checkoutRoutes.js
routes/index.js
routes/orderRoutes.js
routes/productRoutes.js
routes/products.routes.js
routes/webhookRoutes.js
server.js
services/orderService.js
services/productService.js
services/stripeService.js
```

Patterns checked (case-insensitive where appropriate):
- `eval(...)`
- `base64` / `atob(...)`
- `child_process`, `execSync(...)`, `spawn(...)`, `/dev/tcp`, `bash -c` / `bash -i`
- simple references containing `secret`, `password`, or `api_key` (indicator only, **not proof of exposed credentials**)

**Results:** the first three pattern groups matched **only `index.js`** (encoded evaluation). Credential-related text/reference patterns matched `config/db.js`, `db/db.js`, `db/init-db.js`, `routes/checkoutRoutes.js`, and `services/stripeService.js`. This report deliberately does **not** copy sensitive values.

## Important limitations

- This is a limited **text-pattern scan**, not a full AST, dependency, historical-commit, configuration, malware, or secret audit. Obfuscated variations may be missed.
- There are tracked `node_modules/` files and `.env` in the public repository tree; those contents were **not** read or scanned here.
- No running server, PM2/systemd logs, processes, network telemetry, deployment, or provider credentials were inspected.
- No credential rotation, Git history rewrite, live fix, test run, or deployment was performed.
- GitHub Actions workflow runs found via repository API: **0**, which does not prove `index.js` was never executed by another host.

## Required human-led operational follow-up

1. Inspect deployment records to identify whether `index.js` was ever launched.
2. Preserve and examine relevant host/process/network/PM2/systemd logs for the period of exposure.
3. Privately audit any tracked `.env` and credentials on the real host; rotate **actual exposed** secrets via provider consoles. Never post secrets to a PR.
4. Review dependency supply chain and earlier/unreachable history if applicable.
5. Review this draft PR before merge; do not assume the live environment is remediated.

No executable code, outbound network request, or access to secret contents was involved in this analysis.
