---
name: azure-easy-auth-google
description: Restrict a web app on Azure Container Apps (static frontend + nginx, FastAPI backend) to a small allowlist of Google accounts, using four layers - Easy Auth, an nginx email allowlist, GSI silent sign-in, and Google JWT verification in the backend. Use when the user wants only specific Google accounts to access an app, wants to add auth to Container Apps, or wants to protect a backend API with Google accounts (e.g. 「Google ログインで自分だけ使えるようにしたい」「Container Apps に認証を付けたい」「バックエンド API を Google アカウントで保護したい」).
---

# Azure Easy Auth + Google JWT (4-layer auth)

The reference implementation is at `${CLAUDE_PLUGIN_ROOT}`. Do not write the code from scratch; copy these files into the new project and adapt them.

- Last verified: 2026-11-26 (`backend/tests` 8 passed. Real Azure deployment was verified at the initial version, 2026-06-02)
- Main dependencies: fastapi>=0.115, python-jose[cryptography]>=3.3, pydantic-settings>=2.0, Python>=3.11

## When to use

Use it when:
- The app runs on Azure Container Apps.
- Users are a small, fixed set of Google accounts (you, or a few people).
- Frontend (nginx) and backend (FastAPI) are separate containers.

Do not use it (consider something else) when:
- You need open sign-up or role management → a full IdP (Entra External ID, Auth0, …).
- Users should sign in with Microsoft accounts → set the Easy Auth provider to `aad`. The nginx and backend layering still applies, but the JWT verification (built around Google JWKS) must be rewritten.
- The backend is not exposed publicly (only the frontend calls it internally) → Easy Auth + nginx alone may be enough; layers 3 and 4 can be dropped.

## Structure and why

```
[Browser]
  ↓
[1] Azure Easy Auth   redirects unauthenticated users to Google login
  ↓ X-MS-CLIENT-PRINCIPAL-NAME
[2] nginx             emails not on the allowlist get 403
  ↓ serves static files
[3] Frontend (GSI)    obtains a Google ID token silently
  ↓ Authorization: Bearer <id_token>
[4] Backend (FastAPI) verifies the JWT directly against Google JWKS
```

- Layers 1–2 protect the frontend; layers 3–4 protect the backend API.
- **The backend does not trust Azure.** If the backend URL is called directly, `X-MS-*` headers can be forged. It checks signature, aud, iss, `email_verified` and the allowlist itself using Google's public keys (JWKS).
- The token is taken from `Authorization: Bearer` first, falling back to `X-MS-TOKEN-GOOGLE-ID-TOKEN` set by Easy Auth.

## Steps

Reference files (relative to `${CLAUDE_PLUGIN_ROOT}`):

| File | How to use |
|---|---|
| `backend/app/core/auth.py` | Copy as-is. The `require_authorized_user` dependency |
| `backend/app/core/config.py` | If the project already has Settings, merge just the three fields |
| `backend/app/main.py` | Usage example (no need to copy) |
| `backend/tests/conftest.py`, `test_auth.py` | Copy the tests too and make them pass in the new project |
| `frontend/gsi-auth.js` | Copy and set `GOOGLE_CLIENT_ID` |
| `frontend/nginx.conf.template` | Copy; add allowed emails and API proxy locations |
| `deploy/enable-auth.sh` | Copy (all parameters are arguments) |

1. Inspect the target project first (whether `app/core/` exists, existing Settings, where the nginx config lives, API paths). Where it differs from the reference, adjust copy destinations and import paths.
2. Backend: add `auth.py` and the settings; put `Depends(require_authorized_user)` on endpoints to protect. Add dependencies (`httpx`, `python-jose[cryptography]`, `pydantic-settings`).
3. Copy the tests and make them pass.
4. Frontend: add `<script src="https://accounts.google.com/gsi/client" async defer></script>` and `gsi-auth.js` to the HTML; before each API call, `await getIdToken()` and send it as `Authorization: Bearer`. On 401, clear the cache with `_idToken = null; _tokenExpiry = 0;` and retry once.
5. nginx: list allowed emails in the `map` block and enable a proxy `location` per API path.
6. Ask the user to do this in Google Cloud Console: create an OAuth 2.0 Client ID (Web application) and add `https://<FRONTEND_FQDN>/.auth/login/google/callback` as an authorized redirect URI. Get the Client ID and Secret (never commit the secret).
7. After deploying, run `deploy/enable-auth.sh <SUBSCRIPTION_ID> <RESOURCE_GROUP> <APP_NAME> <CLIENT_ID> <CLIENT_SECRET>`. **This changes Azure resources — confirm with the user before running it.**
8. Set the backend's production env vars: `AUTH_ENABLED=true`, `GOOGLE_CLIENT_ID`, `ALLOWED_EMAILS`.

## Pitfalls

- **`ALLOWED_EMAILS` must be a JSON array.** `ALLOWED_EMAILS='["a@example.com","b@example.com"]'`. A comma-separated string (`a@x.com,b@x.com`) makes pydantic-settings fail at startup with `SettingsError` (confirmed 2026-11-26).
- **`GOOGLE_CLIENT_ID` must be identical in three places**: `gsi-auth.js`, the backend env var, and the `enable-auth.sh` argument. A mismatch fails aud verification with 401.
- **The allowlist lives in two places**: the nginx `map` and the backend `ALLOWED_EMAILS`. Updating only one gives "page loads but API returns 403" or the reverse.
- **Locally, nginx returns 403 for everything**, because without Easy Auth there is no `X-MS-CLIENT-PRINCIPAL-NAME`. Call the backend directly at `http://localhost:8000`. `AUTH_ENABLED` defaults to `false`, which disables backend auth.
- **The header comment of `nginx.conf.template` mentions an `ALLOWED_EMAIL` env var, but the `map` actually hard-codes emails.** The only substituted env var is `${BACKEND_UPSTREAM}`.
- **After adding a custom domain, also add its `/.auth/login/google/callback` to the Google redirect URIs.** Otherwise login ends in `redirect_uri_mismatch`.
- **When checking Easy Auth (`RedirectToLoginPage`) with curl, send browser-like headers.** Plain curl gets 401; only requests with `Accept: text/html` and a User-Agent get a 302 to the login page. Also confirm that a forged `X-MS-CLIENT-PRINCIPAL-NAME` does not get through.
- **The README's `pip install -e ".[dev]"` failed until 2026-11-26**: hatchling could not determine the package. Fixed by adding `[tool.hatch.build.targets.wheel] packages = ["app"]` to `pyproject.toml`; a new project with the same layout needs the same setting.

## Verify

- Backend tests pass.
- After deploying, the browser is redirected to Google login; an allowed account sees the page and can call the API.
- A non-allowed account gets 403 (check with a different account).

## After applying

If anything did not work as the reference or these steps describe, tell the user and propose adding it to the Pitfalls section of this SKILL.md or to the code in this template's repository (https://github.com/SzTk/azure-easy-auth-google-template). When it is applied, bump `version` in `.claude-plugin/plugin.json`.
