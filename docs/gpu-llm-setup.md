# GPUs on OpenShift → Self-Hosted LLM for the Teams Bot

## Updated architecture (the LLM box moves inside your cluster)

```
Teams ──> Azure Bot Service ──> Route ──> bot pod (teams-bot ns)
                                             │  OpenAI-compatible API call
                                             ▼
                                  vLLM pod (llm-inference ns, 1x GPU)
                                  http://vllm.llm-inference.svc:8000/v1
                                             │  generated SELECT (validated)
                                             ▼
                                  PostgreSQL (bot_reader, read-only)
```

No infrastructure data ever leaves the cluster. No per-token API costs.

## Step 1 — Make OpenShift GPU-aware (one time, two operators)

Both from OperatorHub, in this order:

1. **Node Feature Discovery (NFD) Operator** — labels nodes with hardware
   info (detects the NVIDIA PCI devices).
2. **NVIDIA GPU Operator** — installs drivers, container toolkit, and the
   device plugin that exposes `nvidia.com/gpu` as a schedulable resource.

Verify:
```bash
oc get nodes -o json | jq '.items[].status.allocatable["nvidia.com/gpu"]'
# and run the classic smoke test:
oc run gpu-test --rm -it --restart=Never \
  --image=nvcr.io/nvidia/cuda:12.4.1-base-ubi9 \
  --overrides='{"spec":{"containers":[{"name":"gpu-test","image":"nvcr.io/nvidia/cuda:12.4.1-base-ubi9","command":["nvidia-smi"],"resources":{"limits":{"nvidia.com/gpu":"1"}}}]}}'
```
If `nvidia-smi` prints your GPU, scheduling works.

> If your GPUs are in standalone servers (not OpenShift workers), the cleanest
> move is to join those servers to the cluster as GPU worker nodes. The
> fallback — running vLLM on them bare-metal with Docker and pointing the bot
> at that endpoint — works but lives outside ArgoCD, so treat it as temporary.

## Step 2 — Pick a model for your VRAM

The task (NL→SQL over one small schema + phrasing answers) is easy for modern
7-8B models. Sizing guide:

| GPU VRAM | Model to run | Notes |
|---|---|---|
| 8–12 GB | Qwen2.5-7B-Instruct **AWQ/GPTQ quantized**, or Llama-3.1-8B quantized | Add `--quantization awq`; plenty for NL→SQL |
| 16 GB | Qwen2.5-7B-Instruct (full FP16) | The default in deployment-vllm.yaml |
| 24 GB (e.g. RTX 3090/4090, A10, L4-ish class) | Qwen2.5-14B-Instruct | Noticeably better SQL + phrasing |
| 40 GB+ (A100/H100) | Qwen2.5-32B / Llama-3.1-70B-AWQ | Overkill for this; room for future use cases |
| Multiple GPUs | Add `--tensor-parallel-size N` | Or better: keep 1 GPU for the bot, use others for separate workloads |

Qwen2.5 is suggested because it's strong at SQL for its size and ungated on
Hugging Face (no token needed). Llama models need an HF token (see the
commented secret in the deployment).

## Step 3 — Deploy via GitOps

Already wired: `argocd/app-llm-inference.yaml` + `apps/llm-inference/base/`.
Commit, push, ArgoCD syncs. First start pulls the model into the PVC cache
(one-time, a few GB), so give the readiness probe time.

Test from inside the cluster:
```bash
oc run curl-test --rm -it --restart=Never --image=curlimages/curl -- \
  curl -s http://vllm.llm-inference.svc.cluster.local:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen2.5-7B-Instruct","messages":[{"role":"user","content":"Write a SELECT for hosts patched in the last 7 days from patch_data(hostname,patch_date,patch)"}]}'
```

## Step 4 — Point the bot at it

vLLM speaks the **OpenAI-compatible API**, so the bot code just needs:
```
LLM_BASE_URL=http://vllm.llm-inference.svc.cluster.local:8000/v1
LLM_MODEL=Qwen/Qwen2.5-7B-Instruct
LLM_API_KEY=not-needed        # or set --api-key on vLLM for defense in depth
```
Any OpenAI SDK works unchanged. If you ever want to swap to a hosted model,
it's a two-env-var change — the guardrail layer (SELECT-only validation,
read-only user, timeouts) stays identical either way.

## Security notes

- The vLLM Service has **no Route** — it is unreachable from outside the
  cluster by design. Add a NetworkPolicy allowing ingress only from the
  teams-bot namespace for tighter scoping.
- Guardrails from teams-bot-options.md still fully apply: self-hosting the
  model does NOT reduce the need for SQL validation. A local model can be
  prompt-injected just like a hosted one.

## Later, if you want more from the GPUs

- **Embeddings + RAG**: serve an embedding model (e.g. bge-m3) alongside for
  "search our runbooks" style questions.
- **Time-sliced or MIG-partitioned GPUs** (GPU Operator supports both) to run
  several small models on one card.
- These are phase-2; get the NL→SQL loop working first.
