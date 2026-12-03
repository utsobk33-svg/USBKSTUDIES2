# Utsab AI deployment gate

Verified status: 2026-12-03

## Source archive
- The user supplied `UtsabAI_36.7.91V_PATCH43.1_CLOUDFLARE_LIVE_DEPLOYED.zip` in this conversation.
- ZIP integrity passed; fresh extraction contains 653 files and 40,006,815 uncompressed bytes.
- SHA-256: `184ecdb76244a165a449a25bd7132e4d1964de4c564bda1d4f31caa15082c3ed`.
- Fresh `npm test`: exit 0, 664 PASS lines, 0 FAIL lines.
- This proves automated source/contract tests only, not production E2E or all 2,781 features.

## GitHub
- Connector installation exists for `utsobk33-svg` with repository selection `all`.
- Documentation commits have been written and fetched back from `utsobk33-svg/USBKSTUDIES2`.
- The full 653-file application source tree has NOT yet been pushed. The repository must not be treated as deployable source yet.

## Render
- Existing Node and Go services still point to the older `utsobk33-svg/USBKSTUDIES` repository.
- Latest observed deploys for both services are `build_failed`.
- Do not deploy the documentation-only repository state or trigger either old service.

## Neon
- Project: `utsab-ai-student-app`; database: `utsab_student`; default branch `main` is ready.
- Read-only SQL verification: 24 public base tables; 1 migration record (`20261202_patch42_student_network_bootstrap`); 0 `feature_catalog` rows; 0 `feature_flags` rows; 0 registered users.
- App runtime bootstrap and registry seed remain pending.

## Cloudflare
- Worker `utsab-ai-student-edge` deployment metadata reports version `36.7.91V` at 100% traffic.
- KV binding exists; maintenance mode is off.
- `BACKEND_ORIGIN` remains unset until the verified Student API is deployed.
- R2 is not enabled; public media remains unavailable until account enablement and bucket binding.
- Public HTTP E2E has not been verified from this execution environment.

## Next required step
Transfer the complete source archive contents (not merely the ZIP as a blob or documentation) into the Git repository using a supported binary/file transfer or authenticated Git CLI. Then review `render.yaml`, create/plan the new Singapore Student API service and Controller/Knowledge Hub services, set secrets only in Render, verify `/api/health`, and only then configure Cloudflare `BACKEND_ORIGIN`.

**Current launch state: PARTIALLY DEPLOYED — NOT PRODUCTION COMPLETE.**
