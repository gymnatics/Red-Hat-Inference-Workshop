# RHOAI Model Deployment and Models-as-a-Service workshop: Showroom plan

Working document. Not rendered by Antora.

## Intake

- **Audience and the customer question:** platform engineers, data scientists and architects new to Red Hat OpenShift AI. "How do I serve a validated LLM on OpenShift AI, try it safely, and then hand it to applications as a governed, rate-limited service with API keys?"
- **Products and pinned versions:** OpenShift 4.21, Red Hat OpenShift AI 3.5 (verified on 3.5.4), Red Hat Connectivity Link 1.4 (MaaS dependency), NVIDIA GPU Operator, Web Terminal operator. Model: `oci://registry.redhat.io/rhai/modelcar-redhatai-gemma-4-e4b-it:3.0`. Open WebUI v0.9.0 (participant-deployed from `manifests/open-webui.yaml`).
- **Tracks and time budget:** one track, about 100 minutes hands-on, plus an optional 10-minute observability demo.
- **Where / who builds:** pre-existing cluster (RHDP order or any OpenShift 4.21 cluster). The facilitator prepares the platform with `manifests/instructor/setup-workshop.sh` (or the RHOAI Toolkit). Participants build their own stack: project, model deployment, Playground, MaaS subscription, API key, Open WebUI.
- **Tenancy:** shared cluster, one project per user (`userN`), one GPU per user.
- **Participant identity:** each attendee's own OpenShift user (`userN`); Showroom terminal **off**. Commands run in the OpenShift Web Terminal.
  - **Deliberate deviation from the skill's shared-cluster rule:** participants are **cluster-admin** and in `rhods-admins`, by facilitator decision (convenience: Web Terminal in `openshift-terminal`, `oc get gateway` works, attendees create their own MaaS subscriptions). Recorded under "What this lab does not prove". The facilitator guide documents the tested stricter alternative (no cluster-admin, instructor-created subscriptions).
- **Test cluster and repo:** RHDP sandbox, RHOAI 3.5.4, 20× g6.2xlarge (1× L4). Repo: https://github.com/gymnatics/Red-Hat-Inference-Workshop (site via GitHub Pages).
- **Translations:** none (English only).
- **Depth:** guide site only. No `automation/argocd` chart, no `catalog-stub.yaml`. The lab's copy of `scripts/check-lab.sh` skips only the GitOps section when `automation/` is absent; every other check stays.

## Verification status

Live passes, as a participant with the attendees' exact rights:

- **2026-12-02:** full Parts 1-7 as `workshop-test` (cluster-admin + `rhods-admins`, same as attendees). All 38 screenshots were captured in this pass.
- **2026-12-03:** full Parts 2-7 as `user20` (`rhods-admins`, no cluster-admin), plus visibility checks as a non-admin user.

Steps observed in those passes are written without `// UNVERIFIED`. Steps not observed (rate-limit 429, the Part 8 observability demo, "Network Problem" troubleshooting) stay `// UNVERIFIED` until the next pass. Strict `check-lab.sh` therefore stays red until a re-verification pass on a cluster with GPUs.

## Lab map

| Module | Outcome | Time |
|---|---|---|
| 1. Access OpenShift AI and create your project | Logged in; project `userN` exists | 10 min |
| 2. Deploy gemma-4-E4B-it | LLM inference service Ready on one GPU | 20 min |
| 3. Try the model in the AI Playground | Chat, MCP tool calls and RAG answers | 20 min |
| 4. Publish as Models-as-a-Service | MaaS endpoint plus your subscription (Ready, 10k tokens/min) | 15 min |
| 5. API keys and the MaaS endpoint | Key created; Playground and CLI call MaaS; 401 without a key | 10 min |
| 6. Connect Open WebUI to MaaS | Open WebUI chat and RAG through MaaS | 25 min |
| 7. Observability (optional, instructor demo) | Dashboard metrics for the deployment | 10 min |

## Pages

`index`, `01-overview` (stack: dashboard, KServe LLMInferenceService and vLLM, Playground on Llama Stack, OpenShift MCP Server, MaaS with maas-api, Connectivity Link (Authorino, Limitador) and Gateway API, Open WebUI), `02-details` (access table, Web Terminal, pre-flight `oc whoami` and `oc auth can-i`), modules 1-7, `90-cleanup`, `91-reference`, `92-facilitator-guide` (the guide's Appendix A plus ENVIRONMENT-SETUP.md, capacity, the RHOAI 3.5.4 notes and the stricter non-admin alternative).

## Exercises (key steps; negative control per module)

### Module 1
- **Ex 1:** Log in (provider `workshop-htpasswd` or `rhbk`). Expected: dashboard with Projects, AI hub, Gen AI studio (verified).
- **Ex 2:** Create project `userN`. Expected: "The resource name will be userN"; project tabs shown (verified). Read-back: `oc get project $(oc whoami)`.
- **Negative control:** creating the project a second time fails with "already exists" (UNVERIFIED wording).

### Module 2
- **Ex 1:** Hardware profile tour (instructor demo): `gpu-profile` with the `nvidia.com/gpu` resource, node selector and toleration (verified screenshot).
- **Ex 2:** Deploy wizard: URI, LLM inference service, `gpu-profile`, accelerator configuration. **RHOAI 3.5.4 caveat (verified):** clusters upgraded across 3.5.x list several "…Single Node" entries; pick the last entry, which shows the **Latest** badge after deploy. Advanced settings: AI asset endpoint (use case `chat`), gateway `openshift-ai-inference`, token authentication off, three runtime arguments.
- **Ex 3:** Wait for Ready. Read-back: `oc get llminferenceservice -n $(oc whoami)`, READY True (verified; about 6 min with a cached image).
- **Negative control / caveat:** choosing "Single Node P/D" creates a crashing `-prefill` pod (troubleshooting box; from the original guide, UNVERIFIED in our pass).

### Module 3
- **Ex 1:** AI asset endpoint shows `gemma-4-e4b-it`, use case `chat`, Ready (verified).
- **Ex 2:** Create the Playground (about 70 s) and chat (verified).
- **Ex 3:** MCP: connect OpenShift-MCP-Server ("Connection successful", 11 tools); pods and events questions answered through `pods_list_in_namespace` (verified).
- **Ex 4:** RAG with `samples/acme-handbook.txt`: "7 days ... 150 USD per week", 1 cited (verified).
- **Negative control:** a question the handbook cannot answer (parental leave) gets no invented policy (UNVERIFIED).

### Module 4
- **Ex 1:** Edit the deployment, Publish as MaaS. Expected: gateway switches to `maas-default-gateway`, token authentication greyed out; the pod is **not** restarted (verified; read-back: pod name and restart count unchanged).
- **Ex 2:** Create `basic subscription userN` (priority 10, group `rhods-admins`, own model, 10000 tokens / 1 minute). Expected: status Ready; premium shows Failed (verified).
- **Ex 3:** AI asset endpoints shows a second row, use case LLM, `publishers/userN/models/gemma-4-e4b-it` (verified).
- **Negative control:** calling the MaaS URL without a key returns 401 (verified).

### Module 5
- **Ex 1:** MaaS endpoint dialog and temporary key (verified).
- **Ex 2:** Create the API key; copy it with the **copy button** (the field shows a masked value) (verified).
- **Ex 3:** Re-create the Playground through MaaS; Model `maas-vllm-inference-1/publishers/userN/...`, Subscription `basic subscription userN` (verified).
- **Ex 4 (CLI):** `/v1/models` 200 with only the user's model; chat 200 (verified). The host is `maas-gateway.apps.<domain>` on this cluster; the guide derives it from the Gateway, so no hostname is hard-coded.
- **Break and restore:** set the limit to 100 tokens/min, get 429, set it back to 10000 (UNVERIFIED).

### Module 6
- **Ex 1:** Web Terminal. Cluster-admin attendees: the terminal starts in `openshift-terminal` (verified, about 35 s; 11 s with a pre-created terminal).
- **Ex 2:** Clone this repo, `export NAMESPACE=$(oc whoami)`, apply `manifests/open-webui.yaml`, rollout (verified: five resources created, successfully rolled out).
- **Ex 3:** Open WebUI tile or route; add the MaaS connection (`/v1` URL plus key); Verify gives "Server connection verified" (verified); disable the api.openai.com connection (verified).
- **Ex 4:** Rename to `redhataigemma4` (verified); chat (verified); RAG upload, "Retrieved 1 source" (verified).
- **Negative control:** a wrong or empty key gives "OpenAI: Network Problem" (observed when a masked value was pasted; keep as a NOTE).

### Module 7 (optional)
- Instructor demo of dashboard metrics; GPU and vLLM dashboards are not installed by setup (UNVERIFIED).

## Guide corrections carried over from the live pass

- Several "Single Node" accelerator entries on clusters upgraded across 3.5.x; pick the last one (Latest badge).
- The OpenShift MCP Server shows 11 tools (the original guide said 12).
- The API key row action is **Revoke**, not Delete.
- In Configure playground (Module 5), the chat row is already unchecked.
- The MaaS host can be `maas-gateway.apps...`; never hard-code `maas.apps...`.
- The Endpoints dialog shows only the internal URL when the inference gateway has no hostname (RHOAI-managed gateway).

## Open questions for the owner

1. After the Showroom site is live, should `RHOAI-MODEL-DEPLOYMENT-WORKSHOP.md` be removed (README links to the site), or kept as a plain Markdown copy? Proposed: move the images under `content/modules/ROOT/assets/images/` (single copy), and keep the Markdown for one release with a pointer, then remove it.
2. GitHub Pages: enable Pages (source: GitHub Actions) on the repo after merge.
