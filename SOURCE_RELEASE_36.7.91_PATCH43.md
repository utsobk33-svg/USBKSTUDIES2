# Utsab AI 36.7.91V — PATCH43 source verification

Verification date: 2026-12-03

## Exact source archive inspected

- Archive: `UtsabAI_36.7.91V_PATCH43.1_CLOUDFLARE_LIVE_DEPLOYED.zip`
- SHA-256: `184ecdb76244a165a449a25bd7132e4d1964de4c564bda1d4f31caa15082c3ed`
- ZIP integrity: passed; no CRC errors.
- Files: 653
- Expanded source size: 40,006,815 bytes
- Package version: 36.7.91
- Node engine: >=20

## Fresh test run on the attached archive

The archive was freshly extracted and `npm test` was run with Node 22.16.0 / npm 10.9.2.

- Exit code: 0
- PASS output lines: 664
- FAIL output lines: 0
- The test suite explicitly keeps full launch blocked until external service, live browser, provider and per-feature verification is performed.
- The readiness scripts report a 2,781-entry catalogue, while every feature implementation record remains unverified. Catalogue entries are not proof of implementation.

## Live service checks observed

### GitHub
- Target repository: `utsobk33-svg/USBKSTUDIES2`
- The Codex Connector installation is present for `utsobk33-svg`, repository selection `all`.
- A documentation commit has been verified in this repository. The application source tree has NOT yet been pushed.

### Neon
- Project: `utsab-ai-student-app`
- Database: `utsab_student`
- Default branch: `main`, state `ready`
- Read-only SQL check: 24 public base tables; 1 schema migration record; 0 feature_catalog rows; 0 feature_flags rows; 0 registered users.
- The app runtime has not been deployed to seed the registry or perform live HTTP acceptance tests.

### Render
- Existing Node and Go services still point to the older `utsobk33-svg/USBKSTUDIES` repository.
- The latest observed deploy for each service is `build_failed`.
- Do not trigger either service against the old source.
- No new application service has been deployed from this repository.

### Cloudflare
- Worker `utsab-ai-student-edge` has deployment metadata showing version `36.7.91V` at 100% traffic.
- KV config binding is connected and maintenance mode is off.
- `BACKEND_ORIGIN` remains intentionally unset until a verified Student API exists.
- R2 is not enabled; public media remains unavailable until account-level enablement and binding setup.
- Deployment metadata is not the same as a successful public HTTP end-to-end test.

## Current release gate

**PARTIALLY DEPLOYED — NOT PRODUCTION COMPLETE.**

The archive itself is valid and its automated source/contract suite passes. However, this repository still does not contain the complete 653-file application source tree. The attached ZIP must be transferred to GitHub through a binary/file upload path or the repository-connected Git CLI before Render can build it. Do not point Render at this documentation-only repository state.

No application secrets are included in this report. Do not commit real database URLs, JWT/encryption secrets, API keys, SMTP credentials or payment secrets.
