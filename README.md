# DineCraft on Render

Public deployment configuration only. Application source remains in separate private repositories. GitHub Actions builds three independent images and publishes them to GHCR; Render pulls the pinned image digests.

All three web services use Render's free plan in Singapore and reference the existing `dinecraft-postgres` database. Registry authentication uses the existing Render credential named `github`; no registry tokens or database passwords are committed here. Blueprint automatic syncing is disabled; changes require planning and approval.

| Service | URL |
| --- | --- |
| Frontend | https://dinecraft-frontend.onrender.com |
| Backend | https://dinecraft-backend-3b2n.onrender.com |
| AI | https://dinecraft-ai.onrender.com |

The frontend image is built from rms-frontend commit `be613976c953a7f378a81f45451dcb33a795e7d2`, with `https://dinecraft-backend-3b2n.onrender.com/api/v1` baked into its assets. The frontend listens on port 80. AI starts with local fallback behavior and no OpenAI API key.

Use the manual **Check deployed DineCraft** workflow to verify public service health, database health, browser CORS, SPA routing, and the frontend's baked API URL.

Free web services share Render's workspace instance-hour allowance and can sleep while idle. The free database expires on January 2, 2027. Demo data is seeded manually; this configuration does not create demo accounts.
