# IT Infrastructure Platform — End-to-End Architecture

## The big picture

```
┌─────────────────────────  CI/CD (GitOps)  ─────────────────────────┐
│                                                                     │
│  GitHub repo (this repo)                                            │
│    │  push / PR                                                     │
│    ▼                                                                │
│  GitHub Actions (CI)                                                │
│    - lint & validate YAML/Kustomize                                 │
│    - build & push container images (Teams bot)                     │
│    - update image tags in overlays (PR to main)                    │
│    │  merge to main                                                 │
│    ▼                                                                │
│  ArgoCD (on OpenShift, "OpenShift GitOps" operator)                 │
│    - watches this repo, syncs desired state to the cluster          │
│    - App-of-Apps: one root app manages all child apps               │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
                              │ deploys
                              ▼
┌─────────────────────────  OpenShift  ──────────────────────────────┐
│                                                                     │
│  patch-pipeline namespace          teams-bot namespace              │
│   - PostgreSQL (or external)        - Bot API (FastAPI/Node)        │
│   - PVC, ConfigMaps, Secrets        - read-only DB access           │
│   - Job template resources          - Route (HTTPS, for Teams)      │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
        ▲                    │                          ▲
        │ oc create job      │ SQL (read-only)          │ messages
┌───────┴────────┐           ▼                 ┌────────┴─────────┐
│   Control-M    │      PostgreSQL             │  Microsoft Teams │
│  (scheduling,  │      patch_data             │  (Copilot Studio │
│   file xfer,   │           │                 │   agent OR custom│
│   dependencies)│           ▼                 │   Bot Framework) │
└────────────────┘      Power BI                └──────────────────┘
                        (gateway + scheduled
                         refresh dashboards)
```

## Division of responsibility (important!)

| Layer | Tool | Owns |
|---|---|---|
| Source of truth | GitHub | All manifests, app code, pipeline definitions |
| CI | GitHub Actions | Validation, image builds, tag bumps |
| CD | ArgoCD | Cluster state == Git state, drift detection, rollback |
| Job orchestration | Control-M | *When* batch work runs, dependencies, reruns, alerting |
| Data | PostgreSQL on OpenShift | patch_data + future datasets |
| Analytics | Power BI | Dashboards, scheduled refresh |
| Conversational access | Teams bot | Natural-language queries against Postgres |

Key principle: **ArgoCD deploys things; Control-M runs things.** ArgoCD owns
the Secret/ConfigMap/PVC/Deployment resources. Control-M creates the per-run
Jobs (which are runtime events, not desired state — they don't belong in Git).
Label Control-M-created Jobs so ArgoCD ignores them (see docs/argocd-notes.md).

## Repository layout

```
infra-gitops/
├── .github/workflows/        # CI pipelines
│   ├── validate.yaml          # lint + kustomize build on every PR
│   └── build-teams-bot.yaml   # build/push bot image, bump tag
├── argocd/
│   ├── root-app.yaml          # App-of-Apps root
│   ├── app-patch-pipeline.yaml
│   └── app-teams-bot.yaml
├── apps/
│   ├── patch-pipeline/
│   │   ├── base/              # Secret refs, ConfigMap, PVC (from earlier work)
│   │   └── overlays/{dev,prod}
│   └── teams-bot/
│       └── base/              # Deployment, Service, Route
└── docs/
    ├── teams-bot-options.md   # Copilot Studio vs custom bot decision guide
    └── argocd-notes.md
```

## Rollout order

1. Install the **OpenShift GitOps operator** (ArgoCD) from OperatorHub.
2. Push this repo to GitHub; point `argocd/root-app.yaml` at it; `oc apply` the
   root app once. Everything else flows from Git after that.
3. Migrate the patch-pipeline resources (Secret/ConfigMap/PVC from the earlier
   work) into `apps/patch-pipeline/base` — done in this repo already.
   Control-M keeps running Jobs exactly as before; nothing changes there.
4. Decide the Teams bot approach (docs/teams-bot-options.md), then deploy.
5. Secrets: don't commit real credentials. Start with `oc create secret` out-of-
   band + ArgoCD ignore, then graduate to Sealed Secrets or External Secrets
   Operator (both noted in argocd-notes.md).
