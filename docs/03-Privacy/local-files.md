# Local files and privacy

Git ignores the following local files. Review `git status --short` before committing.

| Path | Purpose |
| --- | --- |
| `.env`, `frontend/.env.local` | Provider credentials, OAuth settings, and signing secrets |
| `backend/static/uploads/` | Room photos saved by the upload endpoint |
| `backend/static/masks/` | Selection and inpainting masks |
| `backend/data/app.db` and its sidecar files | Local SQLite records |
| `frontend/public/payment/` | Checkout QR images supplied by the operator |

The two original root-level JPGs and a duplicate upload in the test directory are excluded by name in [.gitignore](../../.gitignore). Keep copies outside the repository when sharing the project.

## Before sharing or deploying

- Use sample images with permission. Check for addresses, faces, and reflections.
- FastAPI serves uploads and masks under `/static`. Restrict access and set a retention policy before exposing the service.
- Checkout reads `/payment/wechat.jpg` and `/payment/alipay.jpg`. Anyone who can reach the site can request these files.
- Keep credentials in local environment files. Replace any credentials previously exposed in a public commit.

See the [setup guide](../01-Setup/local-development.md) for configuration details.
