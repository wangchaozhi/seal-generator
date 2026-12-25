<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="seal-generator Logo" />

# Seal Generator V2

<p align="center">
  <img src="docs/cover.png" alt="seal-generator cover" width="800" />
</p>

**A full-stack digital seal design & commercial export platform with React, TypeScript, and Go.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/seal-generator?color=007aff&label=Release)](https://github.com/wangchaozhi/seal-generator/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/seal-generator?style=flat&color=f59e0b)](https://github.com/wangchaozhi/seal-generator/stargazers)

[简体中文](README.md) | **English** | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/seal-generator/releases/latest)

</div>

A production-ready React + TypeScript + Go digital seal editing and commercial export platform covering product milestones M1–M4.

## Features

- **Full SealConfig v2 Editor**: Circular, elliptical, and square seals; 6 text/center-image layer types; advanced border parameters; 5 deterministic distress textures; templates; local drafts; and 40-step undo/redo.
- **Preview & Authoritative Rendering**: Local SVG/PNG preview export; strict Go server-side validation and authoritative SVG rendering; Node Worker powered by `resvg` + `sharp` for PNG rendering, image upload re-encoding, and metadata stripping.
- **Authentication & Security**: Email registration/login, QQ/WeChat/GitHub/Google OAuth sign-in, PBKDF2 password hashing, persistent HttpOnly sessions, active device inspection/revocation, and Admin TOTP MFA.
- **Cloud Storage & Async Jobs**: Cloud-saved configurations, asynchronous generation history, idempotent tasks, private object storage, and 120-second single-use download tokens.
- **Payments & Billing**: Server-fixed pricing, HMAC signature verification / amount check / idempotency on payment callbacks, single-item unlock, VIP subscriptions, refunds, and invoicing workflows.
- **Admin Console**: Management panels for users, orders, jobs, refunds, invoices, templates, fonts, textures, and audit logs; VIP resource catalogs filtered by server-side entitlements.
- **Flexible Persistence**: PostgreSQL for business state and Redis for distributed queues & route rate limiting; automatically falls back to atomic JSON files and an in-process queue when external dependencies are omitted.
- **Hardened Defenses**: Origin/CSRF protection, CORS allowlist, CSP reporting, strict upload MIME/size/pixel/re-encoding validation, object-level authorization, `no-store` API headers, and Prometheus metrics.

## Local Development

```bash
cp .env.example .env
make test
make dev            # Starts API, Worker, and Web together; Ctrl+C stops all
```

You can also run `./scripts/start-dev.sh` directly. Logs and PIDs are written to the ignored `tmp/dev` directory; set `OPEN_BROWSER=true` to automatically open the browser once ready. To debug an individual service, use `make dev-api`, `make dev-worker`, or `make dev-web`.

When `APP_DATABASE_URL` / `APP_REDIS_URL` are unset, the API stores data locally under `apps/api/tmp/data` for zero-dependency development.

## Full Container Stack

```bash
docker compose up -d --build
BASE_URL=http://localhost:8080 ./scripts/smoke-test.sh
```

The Web entry point is `http://localhost:8088`. Compose launches PostgreSQL, migrations, Redis, API, PNG Worker, and Nginx Web.

In production, you must configure a strong random `APP_PAYMENT_CALLBACK_SECRET` and a Base32 `APP_ADMIN_MFA_SECRET`, disable payment simulation, and serve behind a TLS-terminating proxy. See [deployment.md](docs/operations/deployment.md) for deployment and recovery steps, [acceptance.md](docs/operations/acceptance.md) for launch gates, and [openapi.yaml](docs/contracts/openapi.yaml) for the API contract.

## Releases

Pushing a semantic version tag on `main` (e.g., `v2.1.0`) triggers the Release CI to run the full test suite, build cross-platform API binaries, package Web and deployment archives with SHA-256 checksums and build provenance attestations, publish three multi-architecture GHCR container images, and create a GitHub Release. Pre-release tags such as `v2.1.0-rc.1` are also supported.

## Security Boundary

Client-side deterrents in the browser are not a security boundary. Watermark-free entitlements, pricing, font/asset licensing, upload processing, authoritative rendering, private file access, and download consumption are all recomputed and enforced on the backend. Full commercial fonts must never be placed in `apps/web/public` or any publicly served static directory.
