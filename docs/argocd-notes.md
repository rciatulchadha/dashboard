# ArgoCD / OpenShift GitOps — Operational Notes

## Install (one time)
1. OperatorHub -> "Red Hat OpenShift GitOps" -> install (creates the
   `openshift-gitops` namespace with a ready ArgoCD instance).
2. Connect the repo. For a private GitHub repo, create a fine-grained PAT or
   deploy key and register it:
   `argocd repo add https://github.com/<your-org>/infra-gitops.git --username <u> --password <PAT>`
   (or via the ArgoCD UI: Settings -> Repositories).
3. Bootstrap: `oc apply -f argocd/root-app.yaml -n openshift-gitops`
   From here on, all changes flow through Git PRs. No more ad-hoc `oc apply`.

## ArgoCD vs Control-M boundary
- ArgoCD owns *desired state*: Deployments, Services, Routes, ConfigMaps, PVCs.
- Control-M owns *runtime events*: the per-run patch-loader Jobs.
- `app-patch-pipeline.yaml` has `ignoreDifferences` for batch/Job so ArgoCD
  neither reports drift nor prunes Jobs that Control-M creates.
- The Control-M ServiceAccount only needs permission to create/get Jobs and
  read pod logs in the patch-pipeline namespace - keep it scoped there.

## Secrets strategy (do NOT commit credentials)
Phase 1 (start here): create secrets out-of-band, once per cluster:
  oc create secret generic patch-db-credentials -n patch-pipeline \
    --from-literal=PGHOST=... --from-literal=PGPASSWORD=...
  oc create secret generic teams-bot-secrets -n teams-bot \
    --from-literal=BOT_APP_ID=... --from-literal=LLM_API_KEY=... \
    --from-literal=PG_URI=postgresql://bot_reader:...@.../infra_dashboard
Phase 2 (production-grade, pick one):
  - Sealed Secrets: encrypt secrets so the *encrypted* form lives safely in Git.
  - External Secrets Operator: sync from Vault/Azure Key Vault at runtime.

## Day-2 tips
- `selfHeal: true` means manual `oc edit` changes get reverted - that is the
  point. All changes go through Git.
- Rollback = `git revert` + ArgoCD sync (or the UI's History & Rollback).
- Add the dev overlay as a second Application pointing at overlays/dev to get
  a proper dev -> prod promotion flow (promote by PR).
