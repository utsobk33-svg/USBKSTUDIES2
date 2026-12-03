# Utsab AI deployment gate

This repository is the intended target for the Utsab AI application source.

## Verified status (2026-12-03)

- GitHub App installation is present for `utsobk33-svg` with repository selection `all`.
- The full PATCH43.1 application source archive is not currently available in the active Library/runtime for upload. Do not treat this repository as containing the application until the full source tree is committed.
- Do not connect or deploy this documentation-only commit to Render.
- Existing Render services still point to the older `utsobk33-svg/USBKSTUDIES` repository.
- Cloudflare Worker `utsab-ai-student-edge` is deployed, but `BACKEND_ORIGIN` remains unset until a verified Student API is deployed.
- Neon project `utsab-ai-student-app` exists; application runtime initialization and full HTTP end-to-end checks remain pending.

## Required next gate

Upload the complete, current Utsab AI source tree (not just this status file), run the project test suite from a clean extraction, then deploy the Student API to a correctly configured Render service and verify `/api/health` before configuring the Cloudflare Worker backend origin.
