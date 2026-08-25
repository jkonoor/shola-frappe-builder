# shola-frappe-builder

Builds the custom **ERPNext v16** image for **https://erp.sholaharvest.com** and
deploys it to the Dokploy control plane at `dokploy.sholaharvest.com` (the
`jk_vps` server, `147.93.170.215`).

## Pipeline

```
jkonoor/ls_shop @ main
  └─push→ .github/workflows/trigger.yaml
       └─repository_dispatch {app-push}→ this repo's build.yaml
            build  → ghcr.io/jkonoor/shola-erp-16:latest  (+ :buildcache)
            deploy → POST secrets.DOKPLOY_WEBHOOK_MAIN
                       └→ Dokploy pulls the image, redeploys the compose,
                          runs `bench migrate`
```

A push to **this** repo (or *Run workflow*) rebuilds too — use that when you
change `apps.json` or a version in `ci/build.env`.

## What's baked in

| App | Source | Branch |
|---|---|---|
| frappe | `frappe/frappe` (build-arg, not `apps.json`) | `version-16` |
| erpnext | `frappe/erpnext` | `version-16` |
| payments | `frappe/payments` | `version-16` |
| bwh_payments | `bwhtech/bwh_payments` | `develop` |
| ls_shop | `jkonoor/ls_shop` | `main` |

`payments` and `bwh_payments` are not optional: `ls_shop/hooks.py` declares
`required_apps = ["frappe/erpnext", "frappe/payments", "Rl0007/bwh_payments"]`,
and Frappe's `install_app` recursively installs those. If they are not in the
image, `bench install-app ls_shop` fails with *App bwh_payments not in apps.txt*.
(`Rl0007/bwh_payments` now redirects to `bwhtech/bwh_payments`; it has no
`version-16` branch, so `develop` is the only choice — it declares
`requires-python >= 3.14`, i.e. it targets the v16 line.)

Python 3.14.2 / Node 24.13.0 match `frappe_docker` main's own v16 defaults.
Chromium is installed by default (`INSTALL_CHROMIUM=true`), which v16 needs for
PDF prints.

## Files

| File | Purpose |
|---|---|
| `ci/build.env` | registry, image name, frappe branch, python/node versions |
| `apps.json` | the app list baked into the image — all public, no tokens |
| `.github/workflows/build.yaml` | generic build → GHCR → Dokploy webhook |
| `compose/bench.yml` | the ERPNext bench compose, used unchanged in Dokploy |
| `compose/bench.env.example` | reference env; real values live in Dokploy only |

## Adding an app

1. Append it to `apps.json`.
2. Add `--install-app <app>` to `INSTALL_APP_ARGS` in the Dokploy env (this only
   affects *future* fresh sites).
3. Push — the build's `CACHE_BUST` folds in `apps.json`'s hash, so the
   apps-install layer rebuilds.
4. The running site needs the app installed by hand — `MIGRATE=1` does **not**
   install new apps:
   ```bash
   docker exec <backend-container> bench --site erp.sholaharvest.com install-app <app>
   ```
   Set `REGENERATE_APPS_TXT=1` for one deploy first, or `install-app` fails with
   *App \<x\> not in apps.txt*.

## Secrets

| Secret | Where | What |
|---|---|---|
| `DOKPLOY_WEBHOOK_MAIN` | this repo | `https://dokploy.sholaharvest.com/api/deploy/compose/<refreshToken>` |
| `BUILDER_DISPATCH_TOKEN` | `jkonoor/ls_shop` | GitHub token with `repo` scope, used to `repository_dispatch` this repo |

`GITHUB_TOKEN` handles the GHCR push — no registry credential is configured in
Dokploy, because the package inherits this repo's **public** visibility and is
pulled anonymously.

## Gotchas

- **Keep `CONFIGURE=1`** on every deploy — see `compose/bench.env.example`.
- **Keep `MIGRATE=1`** in steady state. Besides DB migrations it clears the
  redis `assets_json` cache; with `MIGRATE=0` the desk renders unstyled (CSS
  404s) after a rebuild.
- **`sourceType: raw`** on the Dokploy compose, or the deploy fails with
  *Github Provider not found*.
- **DNS must resolve before the domain is created**, or Traefik's ACME goes into
  back-off and leaves a self-signed cert. The fix is to delete and recreate the
  Dokploy *domain* — never restart the shared `dokploy-traefik`.
- The `backend` container reports **unhealthy**. Cosmetic: its healthcheck curls
  `localhost:8000` with no `Host` header and gets a 404. Real traffic goes
  Traefik → `frontend:8080` and returns 200.

Derived from the Innogenio `frappe-erpnext-builder-template` pattern, retargeted
from Gitea to GitHub/GHCR.
