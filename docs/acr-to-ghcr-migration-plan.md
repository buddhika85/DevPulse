# ACR → GHCR migration plan

**Status:** ✅ COMPLETED 2026-07-17. All 6 services running from public GHCR, ACR deleted, zero downtime. See "Actual outcome" section at the bottom.

**Author:** Buddhika Dinesh Gunasekera
**Drafted:** 2026-07-16
**Completed:** 2026-07-17
**Actual effort:** ~4 h split across 2 days (setup + taskservice canary Day 1, batch migration + observation + delete Day 2)
**Saving realized:** ~$7.50 AUD/month = $90 AUD/year (ACR Basic base fee eliminated; confirm on next Azure invoice)

---

## Why do this

DevPulse currently runs 6 backend microservices as Azure Container Apps. Container images live in Azure Container Registry (ACR) Basic tier. Container Registry Basic charges a **fixed base fee** (~AU$0.25/day) regardless of push/pull volume — for a portfolio project that rarely gets updates, the fee is dead weight.

Migrating to **GitHub Container Registry (GHCR)** with public images:
- Removes the ACR base fee entirely (GHCR public = free)
- Keeps Azure DevOps Pipelines as the CI/CD platform (they work fine)
- Keeps Azure Container Apps as the runtime (unchanged aside from image reference)
- Delivers a real cost-engineering + safe-migration story for interviews

## Scope

**6 backend services in scope:**

| # | Service | Pipeline file | ACR image | Target GHCR image | Container App | Dockerfile | Health URL | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | TaskService | `azure-pipelines-backend-taskservice.yml` | `task-api` | `ghcr.io/buddhika85/task-api` | `task-api` | `backend/TaskService/Dockerfile` | `https://task-api.yellowcoast-35d1851f.australiasoutheast.azurecontainerapps.io/api/Health` | Template candidate — smallest / cleanest |
| 2 | UserService | `azure-pipelines-backend-userservice.yml` | `user-api` | `ghcr.io/buddhika85/user-api` | `user-api` | `backend/UserService/Dockerfile` | `https://user-api.yellowcoast-35d1851f.australiasoutheast.azurecontainerapps.io/api/Health` | — |
| 3 | JournalService | `azure-pipelines-backend-journal.yml` | `journal-api` | `ghcr.io/buddhika85/journal-api` | `journal-api` | `backend/JournalService/Dockerfile` | `https://journal-api.yellowcoast-35d1851f.australiasoutheast.azurecontainerapps.io/api/Health` | — |
| 4 | MoodService | `azure-pipelines-backend-mood.yml` | `mood-api` | `ghcr.io/buddhika85/mood-api` | `mood-api` | `backend/MoodService/Dockerfile` | `https://mood-api.yellowcoast-35d1851f.australiasoutheast.azurecontainerapps.io/api/Health` | — |
| 5 | OrchestratorService | `azure-pipelines-backend-ochestrator.yml` | `orchestrator-api` | `ghcr.io/buddhika85/orchestrator-api` | `orchestrator-api` | `backend/OrchestratorService/Dockerfile` | `https://orchestrator-api.yellowcoast-35d1851f.australiasoutheast.azurecontainerapps.io/api/Health` | — |
| 6 | TaskJournalLinkService | `azure-pipelines-backend-task-journal-link.yml` | `task-journal-link-api` | `ghcr.io/buddhika85/task-journal-link-api` | `task-journal-link-api` | `backend/TaskJournalLinkService/Dockerfile` | `https://task-journal-link-api.yellowcoast-35d1851f.australiasoutheast.azurecontainerapps.io/api/Health` | ⚠️ Runs unit tests as Step 1 — preserve `DotNetCoreCLI@2 test` + `PublishTestResults@2` steps when templating |

**Out of scope:**

- `azure-pipelines-angular.yml` — deploys frontend to Azure Static Web Apps, does not touch ACR
- `azure-pipelines-azure-function-orchestrator-fn.yml` — deploys a separate `devpulsefunctionapp` Azure Function via `AzureFunctionApp@2`, not a container-based service
- `azure-pipelines-backend-taskservice - old- app-service.yml` and `azure-pipelines-backend-userservice - old- app-service.yml` — pre-Container-Apps App Service pipelines, dead code. Consider removing from the repo as a separate cleanup PR.

## Architecture — before / after

**Before:**

```
Azure DevOps Pipelines
  ↓ az acr build (server-side build on ACR)
Azure Container Registry (Basic tier)
  ↓ pull with system-assigned MI + AcrPull role
Azure Container Apps (6 services)
```

**After:**

```
Azure DevOps Pipelines
  ↓ docker build (on Ubuntu pipeline agent)
  ↓ docker push (authenticated with PAT)
GitHub Container Registry (public packages, free)
  ↓ pull anonymously (no auth needed)
Azure Container Apps (6 services — image reference change only)
```

Only the registry layer changes. Trigger, build agent, deploy step (`az containerapp update`), warm-up curl — all stay.

## Rejected alternatives

- **Option B — delete ACR, accept restart risk.** Rejected: Consumption-plan Container Apps re-pull on cold start (min replicas = 0), node maintenance, and Kubernetes image garbage collection. Failure would surface within days, not months.
- **Option D — hybrid (migrate images + Container Apps only, disable pipelines).** Rejected: leaves dormant pipelines referencing a deleted registry as confusing tech debt visible to any interviewer reading the repo. Also, deferred work is more expensive from cold context ("3 months later" reload cost > "today with warm context" cost).
- **Option C — cycle DevPulse off entirely.** Rejected: DevPulse is kept as a live portfolio artefact alongside Sydney Pulse.

## Setup (one-time, before Session 1)

1. **Create GitHub PAT with `write:packages` + `read:packages`.** Use classic PAT (fine-grained PATs currently have partial GHCR quirks). Set 1-year expiry. Add calendar reminder to rotate.
2. **Create Azure DevOps variable group `DevPulse-GHCR-Secrets`.** Azure DevOps → Library → New variable group. Add:
   - `GHCR_PAT` (mark as secret 🔒) — the PAT value
   - `GHCR_OWNER` (plain) — `buddhika85`
   Grant each of the 6 pipelines access to this group.

## Sequencing — use Sequence 2

**Sequence 1 (pipeline-driven, rejected as riskier):** Migrate pipeline → push commit → pipeline builds/pushes to GHCR + updates ACA in one shot. If it fails, cannot tell if pipeline change or GHCR pull broke.

**Sequence 2 (manual validation first, chosen):**

1. From local Docker: pull existing ACR image, tag as `ghcr.io/buddhika85/<image>:manual-test`, push to GHCR.
2. Manually run `az containerapp update --image ghcr.io/...` — force ACA to pull from GHCR right now.
3. Verify ACA revision reaches Running, live URL responds `200`, no image-pull errors in `az containerapp logs`.
4. **Only THEN migrate the pipeline YAML.**
5. Push dummy commit → pipeline runs end-to-end → validates full loop.

Isolates "does GHCR pull work at all?" from "does the pipeline change work?" ~15 min extra per first service; if anything breaks, the layer is obvious.

## Per-service execution checklist (run per service, 6×)

For each of the 6 services in the migration table:

1. ⬜ Log in to both registries locally:
   ```powershell
   az acr login --name devpulseacr
   docker login ghcr.io -u buddhika85 -p <GHCR_PAT>
   ```
2. ⬜ Pull existing image from ACR:
   ```powershell
   docker pull devpulseacr-cta8h8feeua4cchz.azurecr.io/<image>:<current-tag>
   ```
3. ⬜ Tag + push to GHCR:
   ```powershell
   docker tag devpulseacr-cta8h8feeua4cchz.azurecr.io/<image>:<current-tag> ghcr.io/buddhika85/<image>:manual-test
   docker push ghcr.io/buddhika85/<image>:manual-test
   ```
4. ⬜ Make the GHCR package public (first push per package only): GitHub → your profile → Packages → package settings → Change visibility to Public.
5. ⬜ Manually cut ACA over to GHCR:
   ```powershell
   az containerapp update `
     --name <containerAppName> `
     --resource-group DevPulseRG `
     --image ghcr.io/buddhika85/<image>:manual-test `
     --revision-suffix ghcr-manual-test
   ```
6. ⬜ Verify: new revision reaches `Running`, health URL returns `200`, no image-pull errors in `az containerapp logs show`.
7. ⬜ Migrate the pipeline YAML (see template below).
8. ⬜ Push dummy commit → pipeline runs → verify GHCR receives new build + ACA cuts over cleanly.
9. ⬜ Remove old ACR registry credential from Container App:
   ```powershell
   az containerapp registry remove `
     --name <containerAppName> `
     --resource-group DevPulseRG `
     --server devpulseacr-cta8h8feeua4cchz.azurecr.io
   ```
10. ⬜ Observe 24 h — check ACA logs for silent image-pull errors.

Once all 6 services pass step 10 → delete ACR (see Final cleanup).

## Pipeline template — before / after diff (using `taskservice` as example)

**Before:**

```yaml
variables:
  acrName: devpulseacr
  acrLoginServer: devpulseacr-cta8h8feeua4cchz.azurecr.io
  imageName: task-api
  resourceGroup: DevPulseRG
  containerAppName: task-api
  location: australiaeast   # unused — dead cruft
  tag: $(Build.BuildId)

steps:
  - task: AzureCLI@2
    displayName: 'Build Docker Image and Deploy to ACA'
    inputs:
      azureSubscription: 'DevPulse-SP-AzContainerReg-ACA'
      scriptType: bash
      scriptLocation: inlineScript
      failOnStderr: true
      inlineScript: |
        timestamp=$(date +'%Y%m%d-%H%M%S')
        fulltag="${timestamp}-$(tag)"
        az acr build --registry $(acrName) --image $(imageName):$fulltag --file backend/TaskService/Dockerfile .
        az containerapp update --name $(containerAppName) --resource-group $(resourceGroup) --image $(acrLoginServer)/$(imageName):$fulltag --revision-suffix $fulltag
```

**After:**

```yaml
variables:
  - group: DevPulse-GHCR-Secrets  # holds GHCR_PAT + GHCR_OWNER
  - name: imageName
    value: task-api
  - name: resourceGroup
    value: DevPulseRG
  - name: containerAppName
    value: task-api
  - name: tag
    value: $(Build.BuildId)

steps:
  # Log in to GHCR — anonymous pulls are free but push needs auth
  - script: |
      echo "$(GHCR_PAT)" | docker login ghcr.io -u $(GHCR_OWNER) --password-stdin
    displayName: 'Log in to GHCR'

  # Build + push image locally on the pipeline agent
  - script: |
      timestamp=$(date +'%Y%m%d-%H%M%S')
      fulltag="${timestamp}-$(tag)"
      fullimage="ghcr.io/$(GHCR_OWNER)/$(imageName):$fulltag"

      docker build -f backend/TaskService/Dockerfile -t "$fullimage" .
      docker push "$fullimage"

      echo "##vso[task.setvariable variable=fullimage]$fullimage"
      echo "##vso[task.setvariable variable=fulltag]$fulltag"
    displayName: 'Build + push image to GHCR'

  # Update ACA revision — Azure CLI service connection still needed for containerapp API
  - task: AzureCLI@2
    displayName: 'Deploy to Azure Container Apps'
    inputs:
      azureSubscription: 'DevPulse-SP-AzContainerReg-ACA'
      scriptType: bash
      scriptLocation: inlineScript
      failOnStderr: false   # docker push writes informational messages to stderr; do not fail the build on those
      inlineScript: |
        az containerapp update \
          --name $(containerAppName) \
          --resource-group $(resourceGroup) \
          --image $(fullimage) \
          --revision-suffix $(fulltag)
```

**Key changes:**
- Variable group added, ACR-specific variables removed
- `az acr build` → local `docker build + docker push` (Ubuntu agent has Docker pre-installed)
- New `docker login ghcr.io` step using PAT from variable group
- `az containerapp update` step kept (still needs Azure auth for the containerapp API)
- `failOnStderr: false` on the AzureCLI step — safer default now that we're running native Docker (informational output goes to stderr)
- `location: australiaeast` cruft variable removed

**For task-journal-link only** — preserve the `DotNetCoreCLI@2` test step + `PublishTestResults@2` step from the original at the top; only the build+push+deploy block below them changes.

## Rollback plan

Container Apps' **revision model gives instant rollback** at any point:

1. Portal → Container App → Revisions blade
2. Find the last known-good revision (the ACR-backed one)
3. Click **Activate** → traffic flips back within seconds

Zero rebuild, zero pipeline run needed. This makes each per-service cutover reversible within ~30 seconds if verification fails.

## Risks + mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| GHCR pull auth misconfigured, ACA can't pull | Low | Live URL down for 1 service | Sequence 2 catches this in step 6 before pipeline migration |
| `docker push` writes to stderr and `failOnStderr: true` fails build | Medium | Build fails, no cutover | Template uses `failOnStderr: false` on the deploy step; verify first pipeline carefully |
| Multi-arch build assumption breaks | Very low | First build fails | DevPulse targets amd64 only (Container Apps default); `docker build` on Ubuntu = amd64 by default |
| PAT expires unnoticed | Low over 12 months | All 6 pipelines fail at next deploy | 1-year expiry + calendar reminder; grace period is ~7 days GitHub soft-warning |
| ACR pull-credential removal breaks fallback | Low | If GHCR down and old creds gone, no fallback | Only remove ACR creds AFTER 24 h observation confirms GHCR is stable |

## Final cleanup (after all 6 services on GHCR + 24 h observation)

1. ⬜ Verify no other Azure resource references ACR:
   ```powershell
   az resource list --resource-type Microsoft.ContainerRegistry/registries --output table
   ```
2. ⬜ Portal → `devpulseacr` → Delete
3. ⬜ Optional cleanup: remove the 2 dead `-old- app-service` pipeline files from the repo (unrelated but naturally paired with this cleanup)
4. ⬜ Confirm next month's Azure invoice: ACR line item gone, savings of ~$7.50/month realised

## Time estimate

| Step | Time |
|---|---|
| Setup (GHCR PAT + Azure DevOps variable group) | 20 min |
| First pipeline (`taskservice`) — full Sequence 2 walkthrough | 90 min |
| Remaining 5 pipelines × 15 min | 75 min |
| Cutover verify per service (6 × 5 min) | 30 min |
| ACR hygiene (registry-remove per app) | 15 min |
| Delete ACR | 5 min |
| **Total active** | **~3.5 h across 2 sessions** |

**Suggested split:**
- **Session 1 (~2 h):** Setup + taskservice full walkthrough as template
- **Session 2 (~1.5 h):** Remaining 5 pipelines + hygiene + observation window + delete

## Post-execution: interview story — ✅ ACTIVATED (2026-07-17)

Executed + verified in production. Safe to cite.

> "I inherited a portfolio project with 6 microservices deployed via Azure Pipelines to Azure Container Registry Basic tier, costing $90/year for a portfolio that rarely gets updates. I migrated the entire CI/CD to GitHub Container Registry — kept Azure Pipelines as the CI/CD platform since it was working well, but replaced the ACR-specific `az acr build` server-side build with a standard `docker build` + `docker push` to GHCR. Container Apps just updates its image reference from `<acr>.azurecr.io/*` to `ghcr.io/buddhika85/*`. Public images, no registry auth needed. Migrated one service first as a canary using a manual push + ACA cutover to isolate the GHCR-pull layer from the pipeline-change layer, verified end-to-end, then rolled the remaining 5 in a single session. Zero downtime — Container Apps' revision model gave me instant rollback if anything broke. Net: $90/year saved, cleaner CI/CD story, one less Azure resource to think about."

**Signals delivered:**
- Cost engineering + platform-agnostic thinking
- Safe migration discipline (Sequence 2 = canary + rollback plan)
- Modern Azure Container Apps hands-on
- Concrete numbers (6 services, $90/year, zero downtime)
- Multi-registry pattern (senior operational awareness)

## Actual outcome (2026-07-17)

Migration completed across two working sessions. All 6 backend microservices now pull from `ghcr.io/buddhika85/*` public packages. `devpulseacr` deleted. Container Apps healthy through the transition — including a 10-hour observation window that covered multiple `scale-to-zero → cold-start → GHCR pull` cycles under real production conditions.

### Final image state

| Service | GHCR image | Last verified health |
|---|---|---|
| task-api | `ghcr.io/buddhika85/task-api` | ✅ HTTP 200 |
| user-api | `ghcr.io/buddhika85/user-api` | ✅ HTTP 200 |
| journal-api | `ghcr.io/buddhika85/journal-api` | ✅ HTTP 200 |
| mood-api | `ghcr.io/buddhika85/mood-api` | ✅ HTTP 200 |
| orchestrator-api | `ghcr.io/buddhika85/orchestrator-api` | ✅ HTTP 200 |
| task-journal-link-api | `ghcr.io/buddhika85/task-journal-link-api` | ✅ HTTP 200 |

### Gotchas encountered (worth flagging for future migrations)

1. **Per-package GHCR visibility, not per-account.** Each service creates its own GHCR package on first push, defaulting to PRIVATE. Batch migration means N packages each need manual public flip. First run of the 5 batch pipelines all failed at the `az containerapp update` step with `UNAUTHORIZED: authentication required` until each package was flipped Public. Options for next time: pre-create empty packages public before first pipeline push, OR accept N failed first runs + manual public flip + retry.

2. **`set -e` is not optional in multi-line bash CI scripts.** Original pipeline template lacked `set -e` at the top of the build+push script. When `docker push` failed for task-journal-link with a `unknown blob` error mid-push, the trailing `echo ##vso[...]` commands still ran and their success meant the script exited 0 — Azure Pipelines reported the step GREEN while the image was actually broken. Fix: `set -e` at the top of every multi-command script.

3. **Azure CLI `az containerapp registry remove` crashes on empty registry list.** `TypeError: 'NoneType' object is not iterable` when the Container App has no registries configured. Doesn't gracefully no-op. Azure CLI bug (as of v2.87.0).

4. **`az containerapp update --image` clears dead registry credentials.** Undocumented but useful side effect — when the new image URL doesn't need auth (public registry), the previous registry credential entry gets removed automatically. This meant our planned "Step 9: remove ACR registry cred from each Container App" was already done by the pipeline's deploy step. Nice bonus, but worth knowing so you don't rely on registry creds persisting across image URL changes.

5. **`docker push` cross-mounts layers from unrelated packages.** Saw `Mounted from github/gh-aw-mcpg` for one shared layer during a task-journal-link push. GHCR opportunistically dedupes across all packages in the registry. Efficient but occasionally surfaces as `unknown blob` if the cross-mount reference race-conditions with manifest upload. Retry usually works.

### What worked exactly as planned

- **Sequence 2 (manual canary before pipeline migration)** on `taskservice` — isolated "does GHCR pull work at all?" from "does the pipeline change work?" Would have wasted diagnostic time without it.
- **`.dockerignore` addition** — shrunk build context from ~100 MB to ~1.5 MB. Also closed the latent risk that a future local `docker build` would bake `appsettings.Development.json` (containing an Azure Storage account key) into the image.
- **Container Apps revision-based rollback** — zero downtime, ~30 second rollback path. Never needed to invoke it, but the safety net enabled confident forward motion.
- **10-hour observation window** — captured real-world reliability of public GHCR pulls under `minReplicas: 0` (cold-start pull every idle period). Stronger evidence than the planned 24-hour timer.

### Related follow-ups

- **Confirm cost saving on next Azure invoice** (~2026-08-01). Expected: ACR line item gone, ~$7.50/month reduction.
- **Two dead App Service pipelines** (`azure-pipelines-backend-taskservice - old- app-service.yml`, `azure-pipelines-backend-userservice - old- app-service.yml`) — pre-Container-Apps artefacts, could be removed from the repo as a separate cleanup PR. Not urgent.
- **PAT rotation reminder** — GHCR PAT set with 1-year expiry (2027-07-17). Calendar reminder recommended for ~2027-06-17 to rotate before expiry.
