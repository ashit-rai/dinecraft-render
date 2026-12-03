# DineCraft on Render

Public deployment configuration only. Application source remains in separate private repositories. GitHub Actions builds three independent images and publishes them to GHCR; Render pulls the pinned image digests.

All three web services use Render's free plan in Singapore and reference the existing `dinecraft-postgres` database. Registry authentication uses the existing Render credential named `github`; no registry tokens or database passwords are committed here. Blueprint automatic syncing is disabled; changes require planning and approval.

The initial frontend image must be rebuilt with the backend's actual public URL before deployment. The frontend listens on port 80. AI starts with local fallback behavior and no OpenAI API key.

Free web services share Render's workspace instance-hour allowance and can sleep while idle. The free database expires on January 2, 2027. Demo data is seeded manually; this configuration does not create demo accounts.
