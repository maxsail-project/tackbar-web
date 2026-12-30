# TackBar Web — Caddy public routes

Quick reference for a 404 on a newly published **tackbar.eu** page. This concerns the public website, not the separate `app.tackbar.eu` application.

## Observed deployment setup

- A push to `main` triggers the **Deploy TackBar Web** GitHub Actions workflow.
- That workflow connects to the server and invokes `/home/ubuntu/bin/deploy-tackbar-web`.
- Caddy serves the website from `/var/www/tackbar-web`.
- The `tackbar.eu` site uses an explicit `@public path` allowlist; requests outside that list fall through to `respond 404`.
- A green deployment can therefore mean the repository updated successfully while a newly added top-level route is still rejected by Caddy.

Server configuration can change; inspect the current deployment script and Caddyfile rather than assuming this snapshot remains current.

## Diagnose a new 404

1. Confirm the exact commit and its successful **Deploy TackBar Web** run in GitHub Actions.
2. Confirm that the requested file exists beneath the website root and that the link targets the correct path.
3. Inspect the active `tackbar.eu` site block:

   ```bash
   sudo cat /etc/caddy/Caddyfile
   ```

4. Check whether `@public path` includes the new route and the files below it. A route under an already permitted prefix can already be covered; check rather than assuming. Do not edit the unrelated `app.tackbar.eu` block.

## If a new public route needs to be allowed

Only modify the narrowly needed paths in the `tackbar.eu` allowlist after checking the live configuration and obtaining the appropriate operational authorization. Keep the existing security headers and the fallback 404; do not broaden access to the whole repository. After editing:

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
```

Only if validation succeeds:

```bash
sudo systemctl reload caddy
```

Check the public page and relevant language variants in production. If validation fails, do not reload; investigate the error.

## Example: Issue #13

The owner reported that `/pilot-conditions/index.html` returned 404 even though [deployment of commit `0c77d6a`](https://github.com/maxsail-project/tackbar-web/actions/runs/52807418597) succeeded and the files were present. The inspected Caddy allowlist covered `/es/*` and `/share-vakaros/*` but not `/pilot-conditions`. The owner added `/pilot-conditions` and `/pilot-conditions/*`, validated and reloaded Caddy, and confirmed both English and Spanish conditions pages were visible. See [Issue #13](https://github.com/maxsail-project/tackbar-web/issues/13).

Never include SSH private keys, passwords, tokens or personal data in this document or public Issues.
