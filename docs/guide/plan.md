# Praxis Guide Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a 48-page, source-verified Antora guide from a first proxied request to an operating Praxis AI gateway with policy and optional AGN multi-region routing.

**Architecture:** Three persona tracks (application developer, gateway configurer, platform administrator) around a shared architecture track, a cross-track first run, and a curated reference. Every page is verified against the released artifact it describes.

**Tech Stack:** Antora 3.2 with AsciiDoc, cc-guide toolkit, podman, Node and npm, Playwright.

**Spec:** `docs/guide/spec.md`

## Global Constraints

- Guide: "Praxis Guide", format `antora`, rigor `standard`, cc-prose present (run the prose check; the section voices are the built-in styles named below, not cc-prose profiles).
- Baseline (captured 2026-12-01); every statement is verified at these refs, never at a branch head:

| Source | Ref | Commit |
|---|---|---|
| praxis | v0.8.0 | c3d2ae3628cf3167780e58c5e8b38580d0241399 |
| ai | v0.13.0 | 4581abd027f36e9223792f75ea4ec0e5fc1e14ad |
| praxis-ai-core | f6659c8a74d818a3644f511ddab204fa1eea7e72 | f6659c8a74d818a3644f511ddab204fa1eea7e72 |
| policy | v0.7.0 | 156d253ef7d93a163c92493b40ff38aa743ffd96 |
| grid | v0.3.2 | fce66e6e083dbf8aed0142fb629c51aeb57f0565 |

- Baseline values available to pages (never type versions or commits): `praxis-repo`, `praxis-commit`, `praxis-commit-short`, `praxis-blob`, `praxis-tree`, `praxis-version`, `praxis-ppe-version`, `ai-repo`, `ai-commit`, `ai-commit-short`, `ai-blob`, `ai-tree`, `ai-version`, `ai-ppe-version`, `ai-experimental-image`, `policy-repo`, `policy-commit`, `policy-commit-short`, `policy-blob`, `policy-tree`, `policy-version`, `grid-repo`, `grid-commit`, `grid-commit-short`, `grid-blob`, `grid-tree`, `grid-version`, `praxis-ai-core-repo`, `praxis-ai-core-commit`, `praxis-ai-core-commit-short`, `praxis-ai-core-blob`, `praxis-ai-core-tree`, `praxis-ai-core-version`, `baseline-date`, `baseline-sources`.
- Name the experimental image as `{ai-experimental-image}` and the embedded policy engines as `{praxis-ppe-version}` and `{ai-ppe-version}`. Never type these versions.
- Never use the phrases `production-ready` or `generally available`, including in negations. Say `lab-only` or `technical preview` instead.
- Change requests documented as experimental: none.
- Personas and their entry pages: developer (`developer/index`), configurer (`configurer/index`), admin (`admin/index`).
- Sections and voices: overview `concepts`, architecture `concepts`, developer `technical`, configurer `technical`, admin `technical`, reference `reference`.
- Every page starts with a source block after the title; entries are `<source-id>:<path>[:<lines>]`, `url:<url>`, or (internal pages only) `input:<input-id>`. Facts without a pinned source stay out of the page.
- Inputs are hints, never proof. Registered inputs: `existing-site` (link, https://github.com/praxis-proxy/praxis-proxy.github.io). There are no confidential inputs.
- Shareable pages never contain confidential terms, confidential patterns, or links into an internal part. The guide has no internal part.
- No em dash or en dash characters in any file.
- Format rules, antora: AsciiDoc, one sentence per line; source block as `// Sources:` lines; expectations as `// expect:`; baseline values as `{<name>}` (listings that use them need `[source,bash,subs="attributes+"]` and no `${VAR}`); experimental labels are not used in this guide; images `image::<name>.svg["<alt>",role=expand]` with quoted alt text; pages under `content/modules/ROOT/pages/`.
- Admonitions: only NOTE, TIP, IMPORTANT, WARNING, CAUTION, with their fixed meanings (see `page-procedure.md`).
- Task pages: a why-paragraph, numbered steps with copy-paste commands, `Check:` lines with expectations.
- The start page and the section overview pages follow `overview-contract.md`: why before how, the spec's `## Why` card as their content, every product defined from its own pinned source, and the cold-reader test as their review gate.
- Read every pinned source in the directory printed by `uv run tools/guide/fetch.py where <source-id>`, never in the working tree of a repository.
- Diagrams follow the diagrams skill. Every label, arrow, and frame is a claim with a source in the diagram's claims file (`diagrams/<name>.claims.yaml`); where a product runs its parts comes from its own architecture documentation at the pinned version. Palette: platform gray (`#e9ecef`/`#495057`), governance orange (`#ffe8cc`/`#e8590c`), admin red (`#ffe3e3`/`#c92a2a`), user blue (`#d0ebff`/`#1971c2`); text and legends `#495057`.
- Run every command from the guide project root with path arguments; never `cd` into `.guide/cache/`.
- Containers: `podman`, never `docker`. Python packages: `uv`, never pip.
- Commit messages end with the trailer `Assisted-By: 🤖 Claude Code`. Only the controller pushes, and only when the author opted in (no).
- Release skew: the standalone Praxis 0.8.0 image and the Praxis AI 0.13.0 image run different Praxis snapshots. Gateway runtime pages cite `praxis-ai-core`; standalone proxy pages cite `praxis`. Never imply both images run the same Praxis code.
- Build profile: the first AI request and basic routing use the standard AI 0.13.0 image. Pages that need managed Responses, stores, Conversations, the agentic loop, MCP tools, or token limits name the `0.13.0-experimental` image or the source-build feature set in their prerequisites.
- Policy pages target the AI gateway's Policy Engine 0.7.0. The standalone Praxis 0.8.0 image embeds 0.6.0; do not teach one policy document as applying to both.
- Managed state pages carry the upstream lab-only warning and make no production-readiness claim.
- Deployment model: the admin track is container-first with `podman`. Kubernetes appears only where AGN is described (`overview/deployment-shapes`, `architecture/deployment-topologies`, `admin/multi-region`). Do not present the container instructions as a Kubernetes deployment, and do not invent Kubernetes manifests for the gateway.
- AGN compatibility: the multi-region page documents the flow and preview limits and claims no qualified chart or image combination. Upstream says matching version numbers do not establish compatibility.
- Translation commands to `podman`: the product sources use `docker`. Every command block shows `podman` and keeps the same flags and mounts. Where a flag differs, state the difference.

## Review Focus

1. A reader follows a page that needs the experimental image while running the standard AI image, and the page's feature does not exist. Every such page names the profile in its prerequisites.
2. A reader applies gateway runtime or policy guidance to the standalone Praxis 0.8.0 proxy, which runs a different Praxis snapshot and Policy Engine 0.6.0. Pages state which artifact they describe.
3. A reader exposes the admin API or gateway-managed state beyond loopback. Pages show the loopback binding, the lab-only warning, and the unsafe option.
4. A reader trusts a translated API path beyond its documented compatibility boundaries. The API-path pages and the reference matrix state the limits.
5. A reader treats AGN technical preview features as production multi-region routing, or expects a qualified version combination. The multi-region page repeats the preview status, states that matching versions do not establish compatibility, and claims no tested set.

---

### Task 1: Diagram "The Praxis stack"

**Kind:** diagram
**Shows:** Application clients and agents on the left; the Praxis runtime with listeners and filter chains in the middle, split into AI classification, the policy filter, and routing; model providers, tools, and storage on the right; the AGN control plane above the gateways as a dashed optional component.
**Page:** `content/modules/ROOT/pages/index.adoc`
**Entities and colors:** clients and agents (user blue), Praxis runtime and filters (platform gray), policy filter (governance orange), AGN control plane (admin red, dashed), providers, tools, and storage (platform gray).
**Sources:** `praxis:README.md`; `ai:README.md`; `policy:README.md`; `grid:README.md`; `ai:docs/architecture/ai-inference.md`; `praxis-ai-core:docs/architecture/overview.md`; `grid:docs/architecture/overview.md`.
**Claims:** each product's role comes from its own README; the policy filter position comes from `praxis-ai-core:docs/filters/http/security/policy.md`; AGN is optional and does not proxy requests (`grid:docs/technical-preview-scope.md`).
**Steps:** follow the `guide:diagrams` skill. Claims file `diagrams/praxis-stack.claims.yaml`. The controller runs `uv run tools/guide/diagram_check.py check praxis-stack` and `claims`, reads the crops, and writes the review verdict before the task counts as complete.

### Task 2: Diagram "Life of a request"

**Kind:** diagram
**Shows:** A numbered path from listener to filter chain, through AI classification and the policy filter, to the selected backend and back, marking where request and response processing split and where state is written.
**Page:** `content/modules/ROOT/pages/architecture/life-of-a-request.adoc`
**Entities and colors:** client (user blue), listener and filter chain (platform gray), AI filters and policy (governance orange), backend and store (platform gray).
**Sources:** `praxis-ai-core:docs/architecture/life-of-a-request.md`; `praxis-ai-core:docs/architecture/pipeline-concepts.md`; `praxis-ai-core:docs/architecture/body-buffering.md`; `ai:docs/architecture/ai-inference.md`; `praxis-ai-core:docs/filters/http/security/policy.md`.
**Claims:** stage order and request/response split from the lifecycle doc; where the policy filter runs from the policy filter doc; where AI classification sits from the AI inference doc.
**Steps:** follow the `guide:diagrams` skill. Claims file `diagrams/life-of-a-request.claims.yaml`. Controller checks as in Task 1.

### Task 3: Diagram "Deployment topologies"

**Kind:** diagram
**Shows:** Three panels with the same client and provider shapes: standalone Praxis proxy, single Praxis AI gateway, and multi-region gateways with the AGN control plane.
**Page:** `content/modules/ROOT/pages/architecture/deployment-topologies.adoc`
**Entities and colors:** clients (user blue), proxies and gateways (platform gray), policy filter (governance orange), AGN control plane (admin red), providers (platform gray).
**Sources:** `praxis:README.md`; `ai:README.md`; `grid:docs/architecture/overview.md`; `grid:docs/technical-preview-scope.md`; `ai:docs/filters/routing/intelligent_route.md`.
**Claims:** what each topology contains; AGN observes and publishes but does not proxy; the gateway routes locally from the overlay.
**Steps:** follow the `guide:diagrams` skill. Claims file `diagrams/deployment-topologies.claims.yaml`. Controller checks as in Task 1.

### Task 4: Diagram "AGN control plane and data plane"

**Kind:** diagram
**Shows:** The AGN control plane observing cluster resources, local health, and peer signals, publishing a versioned routing overlay; each gateway validating the overlay and routing locally without calling Kubernetes or a peer cluster per request.
**Page:** `content/modules/ROOT/pages/admin/multi-region.adoc`
**Entities and colors:** Kubernetes clusters and providers (platform gray), AGN operator and control plane (admin red), gateways (governance orange), clients (user blue).
**Sources:** `grid:docs/architecture/overview.md`; `grid:docs/architecture/routing.md`; `grid:docs/architecture/signals.md`; `grid:docs/technical-preview-scope.md`; `ai:docs/filters/routing/intelligent_route.md`.
**Claims:** control-plane responsibilities and the overlay path from the Grid architecture docs; the local routing decision from intelligent routing; what AGN does not do from the preview scope.
**Steps:** follow the `guide:diagrams` skill. Claims file `diagrams/agn-control-plane.claims.yaml`. Controller checks as in Task 1.

### Task 5: Overview start page (`index`)

**Kind:** page
**Section:** overview, voice `concepts`
**Persona:** shared (all three), internal: no
**Path:** `content/modules/ROOT/pages/index.adoc`
**Outline:** Follows `overview-contract.md`. Outcome first, one definition per component (Praxis, Praxis AI, the Policy Engine, AGN), how they fit and why run them together, the stack diagram, the ways to run the guide (First run, AI gateway, multi-region), status and limits (pre-v1, alpha, technical preview, independent releases, release skew), and one entry per persona. Ends with the baseline note.
**Facts to verify:** Praxis definition `praxis:README.md`; AI definition `ai:README.md`; policy definition `policy:README.md`; AGN definition `grid:README.md`; AI built on Praxis `ai:README.md` section "Praxis AI and Praxis"; AI image embeds Praxis `f6659c8a` and Policy Engine 0.7.0 `ai:Cargo.lock:4035-4037` and `ai:Cargo.toml:132`; standalone Praxis 0.8.0 embeds Policy Engine 0.6.0 `praxis:Cargo.toml:77`; policy runs in process `praxis-ai-core:docs/filters/http/security/policy.md`; statuses `praxis:SECURITY.md`, `ai:README.md`, `grid:docs/technical-preview-scope.md`.
**Content rules:** require `include::(ROOT:)?partial\$baseline-note\.adoc\[\]`; require `image::praxis-stack.svg`; require `xref:overview/first-run.adoc`; require `xref:developer/index.adoc`, `xref:configurer/index.adoc`, `xref:admin/index.adoc`; forbid `\bdocker\b`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`. Add the global rules too: for glob `content/modules/ROOT/pages/**/*.adoc`, forbid `\bdocker\s+(run|pull|network|rm|exec)\b` and forbid `[—–]`.

### Task 6: First run (`overview/first-run`)

**Kind:** page
**Section:** overview, voice `concepts`
**Persona:** shared (all three), internal: no
**Path:** `content/modules/ROOT/pages/overview/first-run.adoc`
**Outline:** The cross-track tutorial and default first step: pull the released Praxis 0.8.0 image, mount a `router` plus `load_balancer` configuration, validate it, start the proxy, send a `curl` request to a local backend, read the proxy log line for that request, and name the tracks that go deeper.
**Facts to verify:** image and mount `/etc/praxis/config.yaml` `praxis:docs/quickstart.md`; validate flag `praxis:docs/quickstart.md`, `praxis:docs/operating/configuration.md`; router and load balancer configuration `praxis:docs/filters/http/traffic_management/router.md`, `praxis:docs/filters/http/traffic_management/load_balancer.md`; private upstream opt-in `praxis:docs/operating/security-hardening.md`; expected startup and log behavior `praxis:docs/operating/diagnostics.md`; image tags and platform `praxis:docs/release.md`.
**Content rules:** require `podman`; require `^Check:`; require `xref:developer/index.adoc`; forbid `\bdocker\b`; forbid `production-ready`.
**Prerequisites:** none; the page is a tutorial whose commands the reader runs.
**Steps:** follow `page-procedure.md`. Translate every source command to podman and keep the flags identical.

### Task 7: Deployment shapes (`overview/deployment-shapes`)

**Kind:** page
**Section:** overview, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/overview/deployment-shapes.adoc`
**Outline:** Compare a standalone Praxis proxy, a single AI gateway, and a multi-region gateway with AGN. For each, state what the reader runs, what it adds, what the reader supplies, which artifact and build profile it uses, and which tracks to read. Explain the proxy-first order and the AI image's newer Praxis snapshot.
**Facts to verify:** Praxis proxy scope `praxis:README.md`; AI gateway scope `ai:README.md`; build profiles `ai:docs/features.md`, `ai:docs/developing/release.md`; AGN preview `grid:docs/technical-preview-scope.md`; release skew `ai:Cargo.lock:4035-4037`, `praxis:Cargo.toml:77`.
**Content rules:** require `experimental`; require `technical preview`; forbid `production-ready`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 8: Versions and support (`overview/versions-and-support`)

**Kind:** page
**Section:** overview, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/overview/versions-and-support.adoc`
**Outline:** Explain the independent release lines, the pinned baseline, the release skew between the standalone proxy and the AI image, how versions appear, each product's support status, and what the guide does not cover. Tell the reader how to check a page against its pinned tag.
**Facts to verify:** versions `praxis:Cargo.toml:29`, `ai:Cargo.toml:21`, `policy:Cargo.toml`, `grid:Cargo.toml`; dependency skew `praxis:Cargo.toml:77`, `ai:Cargo.toml:132`, `ai:Cargo.lock:4035-4037`; statuses `praxis:SECURITY.md`, `ai:README.md`, `grid:docs/technical-preview-scope.md`; independent releases `existing-site:content/ai/_index.md`.
**Content rules:** require `{baseline-date}`; require `praxis-ai-core-commit-short`; forbid `production-ready`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 9: Life of a request (`architecture/life-of-a-request`)

**Kind:** page
**Section:** architecture, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/architecture/life-of-a-request.adoc`
**Outline:** Trace one request from listener to upstream and back, naming each stage, where AI filters and the policy filter sit, and how buffering and streaming behave. Uses the life-of-a-request diagram.
**Facts to verify:** lifecycle and phases `praxis-ai-core:docs/architecture/life-of-a-request.md`; pipeline concepts `praxis-ai-core:docs/architecture/pipeline-concepts.md`; buffering `praxis-ai-core:docs/architecture/body-buffering.md`; AI classification stage `ai:docs/architecture/ai-inference.md`; policy filter position `praxis-ai-core:docs/filters/http/security/policy.md`.
**Content rules:** require `image::life-of-a-request.svg`; require `xref:../architecture/policy-evaluation.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 10: Listeners, filter chains, and filters (`architecture/listeners-chains-filters`)

**Kind:** page
**Section:** architecture, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/architecture/listeners-chains-filters.adoc`
**Outline:** Explain listeners, filter chains, ordered filters, filter roles, ordering effects, conditions and branch chains, and the state filters keep.
**Facts to verify:** configuration model `praxis:docs/operating/configuration.md`; pipeline concepts `praxis:docs/architecture/pipeline-concepts.md`; branch chains `praxis:docs/filters/branch-chains.md`; filter catalog `praxis:docs/filters/README.md`.
**Content rules:** none beyond global.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 11: Routing and backend selection (`architecture/routing-and-backends`)

**Kind:** page
**Section:** architecture, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/architecture/routing-and-backends.adoc`
**Outline:** Explain how a request reaches a backend: router, load balancer, endpoint selection and health, then AI provider routing by API format, model, or MCP tool name, and model rewriting. State that naming several providers does not guarantee fallback.
**Facts to verify:** routing and balancing `praxis:docs/operating/load-balancing.md`; router `praxis:docs/filters/http/traffic_management/router.md`; load balancer `praxis:docs/filters/http/traffic_management/load_balancer.md`; endpoint selector `praxis:docs/filters/http/traffic_management/endpoint_selector.md`; AI routing `ai:docs/filters/routing/provider_route.md`, `ai:docs/filters/routing/model_to_provider.md`; model rewrite `ai:docs/filters/apis/openai_responses_model_rewrite.md`; routing facts `ai:docs/architecture/routing-facts.md`.
**Content rules:** require `fallback`; require `xref:../configurer/route-ai.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 12: Policy evaluation (`architecture/policy-evaluation`)

**Kind:** page
**Section:** architecture, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/architecture/policy-evaluation.adoc`
**Outline:** Explain the policy filter's order of work: identity, authorization, delegation, data controls, audit; fail-closed defaults; compiled-in versus configured. State the version split: AI image 0.7.0, standalone proxy 0.6.0.
**Facts to verify:** policy filter `praxis-ai-core:docs/filters/http/security/policy.md`; engine overview and pipeline `policy:docs/content/overview.md`, `policy:docs/content/pipeline.md`; APL overview `policy:docs/content/apl/index.md`; delegation `policy:docs/content/identity-delegation.md`; auditing `policy:docs/content/auditing.md`; taint `policy:docs/content/apl/tainting.md`; versions `ai:Cargo.toml:132`, `praxis:Cargo.toml:77`.
**Content rules:** require `{policy-version}`; require `{praxis-ppe-version}`; require `{ai-ppe-version}`; require `xref:../configurer/policy-model.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 13: State and agents (`architecture/state-and-agents`)

**Kind:** page
**Section:** architecture, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/architecture/state-and-agents.adoc`
**Outline:** Explain gateway-managed response state, Conversations, storage backends, and agent traffic (tool loops, MCP, A2A), distinguishing provider-owned from gateway-owned state. Repeat the upstream lab-only limit.
**Facts to verify:** response store `ai:docs/architecture/response-store.md`; Conversations `ai:docs/filters/agents/openai_conversations.md`; agent protocols `ai:docs/architecture/agentic-protocols.md`; agentic loop `ai:docs/filters/agents/openai_agentic_loop.md`; MCP `ai:docs/filters/agents/mcp.md`; A2A `ai:docs/filters/agents/a2a.md`; lab limit `ai:docs/guides/managed-responses.md:39`; feature gates `ai:docs/features.md`.
**Content rules:** require `[WARNING]`; require `lab`; forbid `production-ready`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 14: Deployment topologies (`architecture/deployment-topologies`)

**Kind:** page
**Section:** architecture, voice `concepts`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/architecture/deployment-topologies.adoc`
**Outline:** Compare a single process, a single gateway, and AGN multi-region. Explain the control-plane and data-plane split, local routing, and what AGN does not do. Uses the deployment-topologies diagram.
**Facts to verify:** AGN architecture `grid:docs/architecture/overview.md`; routing `grid:docs/architecture/routing.md`; preview scope `grid:docs/technical-preview-scope.md`; intelligent routing `ai:docs/filters/routing/intelligent_route.md`.
**Content rules:** require `image::deployment-topologies.svg`; require `technical preview`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 15: Developer track overview (`developer/index`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/index.adoc`
**Outline:** What the developer achieves, the API shapes, the assumption of a running deployment, the link to the admin track, the page journey, and the standard versus experimental image split.
**Facts to verify:** API shapes `ai:docs/getting-started/choose-client-and-provider.md`; feature profiles `ai:docs/features.md`; image tags `ai:docs/developing/release.md`.
**Content rules:** require `experimental`; require `xref:../admin/index.adoc`; require `xref:first-request.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 16: Choose your API path (`developer/choose-api-path`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/choose-api-path.adoc`
**Outline:** Choose among OpenAI Responses, Chat Completions, Anthropic Messages, MCP, and A2A. Explain native versus translated, contractual differences, standard-image support, and how to read conformance material.
**Facts to verify:** client and provider choice `ai:docs/getting-started/choose-client-and-provider.md`; conformance `ai:docs/conformance/README.md`, `ai:docs/conformance/openresponses-translation.md`; matrix `ai:docs/conformance/translation-matrix.md`; Anthropic `ai:docs/anthropic-messages.md`; features `ai:docs/features.md`.
**Content rules:** require `translation`; require `xref:../reference/api-paths.adoc`; require `experimental`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 17: First AI request (`developer/first-request`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/first-request.adoc`
**Outline:** Tutorial: send a first OpenAI Responses request through the deployed gateway, read the status and body, and check the gateway log. State the standard image's scope and the prerequisites.
**Facts to verify:** quickstart config and request `ai:docs/getting-started/quickstart.md`; standard image scope `ai:docs/features.md`, `ai:docs/developing/release.md`; classification `ai:docs/architecture/ai-inference.md`; image tags `ai:docs/developing/release.md`.
**Content rules:** require `^Check:`; require `0.13.0`? Use `{ai-version}`; require `xref:../admin/deploy-gateway.adoc`; forbid `gpt-4`? No, the source uses gpt-4o; keep.
**Prerequisites:** running standard AI 0.13.0 gateway and an OpenAI key.
**Steps:** follow `page-procedure.md`. Translate `docker` commands to `podman`.

### Task 18: Authenticate clients and callers (`developer/authenticate`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/authenticate.adoc`
**Outline:** Client authentication versus provider credentials, identity headers and their trust boundary, gateway policy denial versus upstream rejection, and a minimal header set.
**Facts to verify:** credential injection `ai:docs/filters/providers/credential_inject.md`; callouts `ai:docs/filters/providers/callout_credentials.md`; identity header guard `ai:docs/filters/control/identity_header_guard.md`; policy filter `praxis-ai-core:docs/filters/http/security/policy.md`; request fields `ai:docs/filters/apis/openai_responses_request.md`.
**Content rules:** require `Authorization: Bearer`; require `xref:../configurer/policy-identity.adoc`.
**Prerequisites:** running gateway.
**Steps:** follow `page-procedure.md`.

### Task 19: Streaming, errors, and cancellation (`developer/streaming-errors`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/streaming-errors.adoc`
**Outline:** Streaming event shapes, stream termination, errors in streaming and non-streaming modes, translation differences, and safe retries.
**Facts to verify:** stream events `ai:docs/filters/apis/openai_stream_events.md`; streaming selector `ai:docs/filters/apis/openai_chat_completions_streaming_selector.md`; translation `ai:docs/conformance/openresponses-translation.md`; Anthropic streaming `ai:docs/anthropic-messages.md`.
**Content rules:** require `stream`; require `xref:choose-api-path.adoc`.
**Prerequisites:** running gateway.
**Steps:** follow `page-procedure.md`.

### Task 20: Tools and agent traffic (`developer/tools-and-agents`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/tools-and-agents.adoc`
**Outline:** Tool calls, MCP, the agentic loop, and A2A from the client's side: what the client sends, what the gateway executes or forwards, and what the client tracks.
**Facts to verify:** agentic loop `ai:docs/filters/agents/openai_agentic_loop.md`; MCP `ai:docs/filters/agents/mcp.md`; MCP connector `ai:docs/filters/agents/openai_mcp_connector.md`; A2A `ai:docs/filters/agents/a2a.md`; agent protocols `ai:docs/architecture/agentic-protocols.md`; feature gates `ai:docs/features.md`.
**Content rules:** require `\{ai-experimental-image\}`; require `[WARNING]`; require `xref:../configurer/state-tools.adoc`.
**Prerequisites:** experimental AI image or source build with the agentic and MCP groups.
**Steps:** follow `page-procedure.md`.

### Task 21: Conversation state from a client (`developer/conversation-state`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/conversation-state.adoc`
**Outline:** Continue a conversation with gateway-managed state, what the storage mode changes, what happens on retention limits or a backend switch. Lab-only warning.
**Facts to verify:** Conversations `ai:docs/filters/agents/openai_conversations.md`; store `ai:docs/filters/agents/openai_responses_store.md`; rehydrate `ai:docs/filters/agents/openai_responses_rehydrate.md`; store architecture `ai:docs/architecture/response-store.md`; lab limit `ai:docs/guides/managed-responses.md:39`; feature gates `ai:docs/features.md`.
**Content rules:** require `\{ai-experimental-image\}`; require `[WARNING]`; require `lab`; forbid `production-ready`.
**Prerequisites:** experimental AI image with a store backend.
**Steps:** follow `page-procedure.md`.

### Task 22: Coding harnesses (`developer/coding-harnesses`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/coding-harnesses.adoc`
**Outline:** Run Codex, Claude Code, OpenCode, and pi through the gateway: each API shape, the vLLM setup upstream verified, the GPU prerequisite, OpenAI-backed differences, and a check with the reader's harness.
**Facts to verify:** CLI through Praxis `ai:docs/developing/cli-vllm-through-praxis.md`; conformance `ai:docs/conformance/coding-harness-compatibility.md`; vLLM qualification `ai:docs/developing/vllm-qualification.md`; OpenShell variant `ai:docs/developing/openshell-cli-vllm-through-praxis.md`.
**Content rules:** require `vLLM`; require `GPU`; require `xref:choose-api-path.adoc`; require `experimental`.
**Prerequisites:** experimental AI image or source build; a vLLM server on a GPU for the verified path; OpenAI as the alternative.
**Steps:** follow `page-procedure.md`.

### Task 23: Troubleshoot your request path (`developer/troubleshoot`)

**Kind:** page
**Section:** developer, voice `technical`
**Persona:** developer, internal: no
**Path:** `content/modules/ROOT/pages/developer/troubleshoot.adoc`
**Outline:** Diagnose a failing request from status code to path, model name, policy denial versus upstream error, streaming and tool failures, and the matching log or metric.
**Facts to verify:** compatibility `ai:docs/developing/openai-anthropic-compatibility.md`; translation `ai:docs/conformance/openresponses-translation.md`; diagnostics `praxis-ai-core:docs/operating/diagnostics.md`; observability `praxis-ai-core:docs/operating/observability.md`; policy filter `praxis-ai-core:docs/filters/http/security/policy.md`.
**Content rules:** require `xref:../admin/diagnose.adoc`; require `xref:../architecture/policy-evaluation.adoc`.
**Prerequisites:** running gateway.
**Steps:** follow `page-procedure.md`.

### Task 24: Configurer track overview (`configurer/index`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/index.adoc`
**Outline:** What the configurer achieves, the running-instance assumption, the boundary with the admin track, the page order, and which pages need the experimental image.
**Facts to verify:** feature profiles `ai:docs/features.md`; image tags `ai:docs/developing/release.md`; configuration model `praxis-ai-core:docs/operating/configuration.md`.
**Content rules:** require `experimental`; require `xref:../admin/index.adoc`; require `xref:configuration-model.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 25: The configuration model (`configurer/configuration-model`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/configuration-model.adoc`
**Outline:** The YAML model in practice, validation before applying, what reloads and what needs a restart, and build features versus runtime configuration.
**Facts to verify:** configuration and reload `praxis-ai-core:docs/operating/configuration.md`; build features `praxis-ai-core:docs/operating/build-features.md`; AI feature gates `ai:docs/features.md`; validate command `praxis:docs/quickstart.md`.
**Content rules:** require `--validate`; require `xref:../admin/config-lifecycle.adoc`; require `reload`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 26: Route HTTP traffic with the proxy (`configurer/route-http`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/route-http.adoc`
**Outline:** Configure a standalone proxy for real traffic with router, load balancer, static response, and headers, including several backends and the private-upstream opt-in.
**Facts to verify:** router `praxis:docs/filters/http/traffic_management/router.md`; load balancer `praxis:docs/filters/http/traffic_management/load_balancer.md`; static response `praxis:docs/filters/http/traffic_management/static_response.md`; headers `praxis:docs/filters/http/transformation/headers.md`; private upstreams `praxis:docs/operating/security-hardening.md`; example `praxis:docs/quickstart.md`.
**Content rules:** require `podman`; require `xref:../overview/first-run.adoc`; require `^Check:`; forbid `\bdocker\b`.
**Prerequisites:** a standalone Praxis 0.8.0 proxy.
**Steps:** follow `page-procedure.md`. Translate commands to podman.

### Task 27: Route AI requests to providers and models (`configurer/route-ai`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/route-ai.adoc`
**Outline:** Select provider backends by API format, model, or MCP tool name; rewrite model names; check fallback and failure behavior. One provider route and one translated route, with the standard-image limits.
**Facts to verify:** provider route `ai:docs/filters/routing/provider_route.md`; model to provider `ai:docs/filters/routing/model_to_provider.md`; model rewrite `ai:docs/filters/apis/openai_responses_model_rewrite.md`; intelligent route `ai:docs/filters/routing/intelligent_route.md`; translation `ai:docs/filters/apis/openai_responses_to_chat_completions.md`; features `ai:docs/features.md`.
**Content rules:** require `experimental`; require `fallback`; require `xref:../reference/api-paths.adoc`.
**Prerequisites:** running AI gateway; the translated route needs the experimental image.
**Steps:** follow `page-procedure.md`.

### Task 28: Provider credentials and secrets (`configurer/credentials`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/credentials.adoc`
**Outline:** Configure provider credentials without publishing them: credential injection, callout credential handling, identity header trust, and which parts of the path see a secret.
**Facts to verify:** credential injection `ai:docs/filters/providers/credential_inject.md`; callouts `ai:docs/filters/providers/callout_credentials.md`; outbound boundaries `ai:docs/architecture/outbound-callouts.md`; identity header guard `ai:docs/filters/control/identity_header_guard.md`; core credential injection `praxis-ai-core:docs/filters/http/security/credential_injection.md`.
**Content rules:** require `[WARNING]`; require `Secret`; require `xref:../admin/tls.adoc`.
**Prerequisites:** running gateway.
**Steps:** follow `page-procedure.md`.

### Task 29: State, tools, and conversations (`configurer/state-tools`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/state-tools.adoc`
**Outline:** Enable response store, Conversations, the agentic loop, MCP, and A2A, with storage, execution, and resource boundaries. Lab-only warning and cost of each switch.
**Facts to verify:** store architecture `ai:docs/architecture/response-store.md`; Conversations `ai:docs/filters/agents/openai_conversations.md`; agentic loop `ai:docs/filters/agents/openai_agentic_loop.md`; MCP `ai:docs/filters/agents/mcp.md`; A2A `ai:docs/filters/agents/a2a.md`; lab limit `ai:docs/guides/managed-responses.md:39`; feature gates `ai:docs/features.md`.
**Content rules:** require `\{ai-experimental-image\}`; require `[WARNING]`; require `lab`; forbid `production-ready`.
**Prerequisites:** experimental AI image with a store backend.
**Steps:** follow `page-procedure.md`.

### Task 30: Controls: guardrails, limits, metering (`configurer/controls`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/controls.adoc`
**Outline:** Apply guardrails, token ceilings, token rate limits, identity header protection, and external metering. State which controls are in the standard image, which need the experimental image or a source build, and that a filter is not proof of coverage.
**Facts to verify:** guardrails `ai:docs/filters/control/ai_guardrails.md`, `ai:docs/guides/guardrails.md`; token ceiling `ai:docs/filters/control/token_ceiling.md`; token rate limit `ai:docs/filters/control/token_rate_limit.md`; identity header `ai:docs/filters/control/identity_header_guard.md`; metering `ai:docs/filters/control/external_metering.md`; token quota `ai:docs/filters/control/token_quota.md`; feature gates `ai:docs/features.md`; token limits guide `ai:docs/guides/token-limits.md`.
**Content rules:** require `experimental`; require `[IMPORTANT]`; require `xref:../architecture/policy-evaluation.adoc`.
**Prerequisites:** standard image for guardrails and metering; experimental image or source build for token ceilings and rate limits.
**Steps:** follow `page-procedure.md`.

### Task 31: The policy model and a first policy (`configurer/policy-model`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/policy-model.adoc`
**Outline:** Where the policy filter runs, the APL document shape, how the engine decides, and a first rule that authorizes one model route. Fail-closed defaults and how to tell a loaded policy from an active one.
**Facts to verify:** policy filter `praxis-ai-core:docs/filters/http/security/policy.md`; policy quickstart `policy:docs/content/quickstart.md`; APL overview `policy:docs/content/apl/index.md`; grammar `policy:docs/content/apl/apl-grammar.md`; LLM routes `policy:docs/content/llm-routes.md`; concepts `policy:docs/content/overview.md`.
**Content rules:** require `{policy-version}`; require `xref:../architecture/policy-evaluation.adoc`; require `fail`; require `[NOTE]`.
**Prerequisites:** running AI gateway (Policy Engine 0.7.0); the standalone proxy's engine is 0.6.0 and is not covered.
**Steps:** follow `page-procedure.md`.

### Task 32: Authorize models, tools, and resources (`configurer/policy-authorization`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/policy-authorization.adoc`
**Outline:** Rule structure, attributes, Cedar, CEL, or OPA decision points, relationship checks, and unknown or ambiguous models. Keep rules testable.
**Facts to verify:** LLM routes `policy:docs/content/llm-routes.md`; HTTP routing `policy:docs/content/http-routing.md`; APL overview `policy:docs/content/apl/index.md`; effects `policy:docs/content/apl/effects.md`; PDP `policy:docs/content/apl/pdp.md`; patterns `policy:docs/content/patterns.md`.
**Content rules:** require `Cedar`; require `CEL`; require `OPA`; require `xref:policy-model.adoc`.
**Prerequisites:** running AI gateway with a policy document.
**Steps:** follow `page-procedure.md`.

### Task 33: Identity, trust boundaries, and delegation (`configurer/policy-identity`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/policy-identity.adoc`
**Outline:** Resolve user, agent, and workload tokens from separate headers, map claims, and exchange credentials with RFC 8693. Delegation versus impersonation in practice.
**Facts to verify:** identity and delegation `policy:docs/content/identity-delegation.md`; claim mapping `policy:docs/content/identity-claim-mapping.md`; APL identity `policy:docs/content/apl/identity.md`; delegation `policy:docs/content/apl/delegation.md`; threat model `policy:docs/content/threat-model.md`.
**Content rules:** require `RFC 8693`; require `delegation`; require `xref:../developer/authenticate.adoc`.
**Prerequisites:** running AI gateway with identity headers configured.
**Steps:** follow `page-procedure.md`.

### Task 34: Data controls, audit, and testing (`configurer/policy-data-audit`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/policy-data-audit.adoc`
**Outline:** Session taint, redaction and `body_access`, out-of-band approval, audit events per decision, and the policy test harness, ending with a pre-rollout test plan.
**Facts to verify:** tainting `policy:docs/content/apl/tainting.md`; elicitation `policy:docs/content/apl/elicitation.md`; restrict `policy:docs/content/apl/restrict.md`; auditing `policy:docs/content/auditing.md`; testing `policy:docs/content/testing.md`; `body_access` `praxis-ai-core:docs/filters/http/security/policy.md`.
**Content rules:** require `body_access`; require `audit`; require `xref:../admin/diagnose.adoc`.
**Prerequisites:** running AI gateway.
**Steps:** follow `page-procedure.md`.

### Task 35: Tune traffic behavior (`configurer/tune-traffic`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/tune-traffic.adoc`
**Outline:** Timeouts, circuit breaking, rate limits, endpoint health, and load-balancing choices. What a reload resets, what needs a restart, and how to watch the effect.
**Facts to verify:** timeout `praxis-ai-core:docs/filters/http/traffic_management/timeout.md`; circuit breaker `praxis-ai-core:docs/filters/http/traffic_management/circuit_breaker.md`; rate limit `praxis-ai-core:docs/filters/http/traffic_management/rate_limit.md`; endpoint selector `praxis-ai-core:docs/filters/http/traffic_management/endpoint_selector.md`; load balancing `praxis-ai-core:docs/operating/load-balancing.md`; reload behavior `praxis-ai-core:docs/operating/configuration.md`; token rate limit `ai:docs/filters/control/token_rate_limit.md`.
**Content rules:** require `reload`; require `xref:../admin/config-lifecycle.adoc`.
**Prerequisites:** running proxy or gateway.
**Steps:** follow `page-procedure.md`.

### Task 36: Filter selection catalog (`configurer/filter-catalog`)

**Kind:** page
**Section:** configurer, voice `technical`
**Persona:** configurer, internal: no
**Path:** `content/modules/ROOT/pages/configurer/filter-catalog.adoc`
**Outline:** A task-oriented catalog of proxy routing, transformation, security, observability, AI routing, AI control, and agent filters, each with its purpose, whether the standard image includes it, and a link to its page.
**Facts to verify:** core filters `praxis:docs/filters/README.md`, `praxis:docs/filters/reference.md`; AI filters `ai:docs/filters/README.md`, `ai:docs/filters/reference.md`; feature gates `ai:docs/features.md`.
**Content rules:** require `xref:route-http.adoc`; require `xref:route-ai.adoc`; require `experimental`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 37: Administrator track overview (`admin/index`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/index.adoc`
**Outline:** The administrator's outcome, the instance lifecycle, the boundary with the configurer, the order of the track, and the artifact and build-profile choices.
**Facts to verify:** image tags and profiles `ai:docs/developing/release.md`; Praxis release artifacts `praxis:docs/release.md`; feature gates `ai:docs/features.md`.
**Content rules:** require `experimental`; require `xref:deploy-proxy.adoc`; require `xref:deploy-gateway.adoc`; require `podman`; require `Kubernetes`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 38: Deploy the standalone proxy (`admin/deploy-proxy`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/deploy-proxy.adoc`
**Outline:** Choose and pin the Praxis 0.8.0 artifact, mount and validate a configuration, start the proxy, expose it without the admin surface, and separate config from network failures.
**Facts to verify:** image and flags `praxis:docs/quickstart.md`; release artifacts and FIPS `praxis:docs/release.md`, `praxis:docs/operating/fips.md`; configuration `praxis:docs/operating/configuration.md`; health `praxis:docs/operating/health-checking.md`; security hardening and admin binding `praxis:docs/operating/security-hardening.md`; TLS `praxis:docs/operating/tls.md`.
**Content rules:** require `podman`; require `{praxis-version}`; require `[WARNING]`; forbid `\bdocker\b`; require `^Check:`.
**Prerequisites:** none; the page deploys the proxy.
**Steps:** follow `page-procedure.md`. Translate commands to podman.

### Task 39: Deploy the AI gateway (`admin/deploy-gateway`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/deploy-gateway.adoc`
**Outline:** Choose the standard or experimental artifact and tag, mount the gateway configuration, start it, check health, and send a first request. State the embedded Praxis snapshot and Policy Engine version, the alpha status, and what health checks verify.
**Facts to verify:** quickstart `ai:docs/getting-started/quickstart.md`; image tags and profiles `ai:docs/developing/release.md`; feature gates `ai:docs/features.md`; embedded versions `ai:Cargo.lock:4035-4037`, `ai:Cargo.toml:132`; classification `ai:docs/architecture/ai-inference.md`.
**Content rules:** require `{ai-version}`; require `{praxis-ai-core-commit-short}`; require `\{ai-experimental-image\}`; require `[WARNING]`; require `podman`; forbid `\bdocker\b`.
**Prerequisites:** none; the page deploys the gateway.
**Steps:** follow `page-procedure.md`. Translate commands to podman.

### Task 40: TLS, mTLS, and certificates (`admin/tls`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/tls.adoc`
**Outline:** TLS and mTLS per listener and cluster: downstream termination, upstream re-encryption, client certificates, verification defaults, and how to test a chain.
**Facts to verify:** TLS `praxis-ai-core:docs/operating/tls.md`; standalone TLS `praxis:docs/operating/tls.md`; outbound callouts `ai:docs/architecture/outbound-callouts.md`; credential callouts `ai:docs/filters/providers/callout_credentials.md`.
**Content rules:** require `mTLS`; require `[WARNING]`; require `xref:credentials.adoc`? Path is `../configurer/credentials.adoc`.
**Prerequisites:** running proxy or gateway.
**Steps:** follow `page-procedure.md`.

### Task 41: Health, admin endpoints, and observability (`admin/health-observability`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/health-observability.adoc`
**Outline:** `/healthy`, `/ready`, `/metrics`, the management API and loopback rule, access logs, OpenTelemetry with its feature gate, and time-to-first-token. What each signal can and cannot tell.
**Facts to verify:** observability `praxis-ai-core:docs/operating/observability.md`; health `praxis-ai-core:docs/operating/health-checking.md`; tracing `praxis-ai-core:docs/operating/tracing.md`; AI OTel `ai:docs/architecture/opentelemetry.md`; time to first token `ai:docs/filters/observability/time_to_first_token.md`; token metrics `ai:docs/filters/observability/token_usage_metrics.md`; feature gates `ai:docs/features.md`.
**Content rules:** require `/metrics`; require `loopback`; require `opentelemetry`; require `[WARNING]`.
**Prerequisites:** running proxy or gateway; tracing needs a source build with OpenTelemetry.
**Steps:** follow `page-procedure.md`.

### Task 42: Capacity planning and scaling (`admin/capacity`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/capacity.adoc`
**Outline:** Concurrent requests, buffered versus streamed responses, long-lived streaming connections, tool execution, resource limits, and measuring before scaling.
**Facts to verify:** AI capacity `ai:docs/operations/capacity-planning.md`; core capacity `praxis:docs/operating/capacity-planning.md`; store `ai:docs/architecture/response-store.md`; feature gates `ai:docs/features.md`.
**Content rules:** require `stream`; require `xref:health-observability.adoc`.
**Prerequisites:** running gateway.
**Steps:** follow `page-procedure.md`.

### Task 43: Persistence, retention, and recovery (`admin/persistence`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/persistence.adoc`
**Outline:** PostgreSQL or SQLite for gateway-managed state, ownership, retention, backup, and restore. Which failures lose state and which only lose availability. Lab-only warning.
**Facts to verify:** store architecture `ai:docs/architecture/response-store.md`; retained payload `ai:docs/architecture/responses-retained-payload.md`; schema migration `ai:docs/operations/store/schema-migration.md`; lab limit `ai:docs/guides/managed-responses.md:39`; feature gates `ai:docs/features.md`; store filter `ai:docs/filters/agents/openai_responses_store.md`.
**Content rules:** require `\{ai-experimental-image\}`; require `[WARNING]`; require `lab`; forbid `production-ready`.
**Prerequisites:** experimental AI image with a store backend.
**Steps:** follow `page-procedure.md`.

### Task 44: Configuration lifecycle (`admin/config-lifecycle`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/config-lifecycle.adoc`
**Outline:** Validate a file, apply supported changes by reload, know which changes need a restart, roll out safely, and understand failed-reload behavior and state resets.
**Facts to verify:** configuration and reload `praxis-ai-core:docs/operating/configuration.md`; standalone configuration `praxis:docs/operating/configuration.md`; feature gates `ai:docs/features.md`; release notes `ai:docs/developing/release.md`.
**Content rules:** require `--validate`; require `restart`; require `xref:../configurer/configuration-model.adoc`.
**Prerequisites:** running proxy or gateway.
**Steps:** follow `page-procedure.md`.

### Task 45: Upgrades and version compatibility (`admin/upgrades`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/upgrades.adoc`
**Outline:** Independent release lines, pinned versions and the AI image's Praxis snapshot, why the combination is not a tested matrix, a repeatable upgrade sequence with validation and rollback, and FIPS notes.
**Facts to verify:** support status `praxis:SECURITY.md`; releases `praxis:docs/release.md`, `ai:docs/developing/release.md`; build features `praxis:docs/operating/build-features.md`, `ai:docs/features.md`; dependency versions `ai:Cargo.lock:4035-4037`, `ai:Cargo.toml:132`, `praxis:Cargo.toml:77`; policy upgrade `policy:docs/content/upgrade-apl.md`; AGN migration `grid:docs/installation/migration-0.3.x.md`; FIPS `praxis:docs/operating/fips.md`, `ai:docs/operations/fips.md`.
**Content rules:** require `{baseline-date}`; require `rollback`; require `[WARNING]`; require `xref:deploy-gateway.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 46: Multi-region with AGN (`admin/multi-region`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/multi-region.adoc`
**Outline:** The AGN technical preview: what the control plane decides, what the administrator supplies, install, enrollment, provider declarations, routing and site selection, and metrics. Preview limits, flow not executed walkthrough. Uses the AGN diagram.
**Facts to verify:** preview scope `grid:docs/technical-preview-scope.md`; architecture `grid:docs/architecture/overview.md`; install `grid:docs/installation/existing-clusters.md`, `grid:docs/installation/aws.md`; enrollment `grid:docs/installation/enrollment.md`; providers `grid:docs/adding-provider.md`; routing `grid:docs/routing.md`; site selection `grid:docs/site-selection.md`; metrics `grid:docs/metrics.md`; operations `grid:docs/architecture/operations.md`; intelligent routing `ai:docs/filters/routing/intelligent_route.md`.
**Content rules:** require `technical preview`; require `{grid-version}`; require `image::agn-control-plane.svg`; require `compatib`; forbid `production-ready`; forbid `generally available`.
**Prerequisites:** none; the page documents the flow and does not require clusters for the reader to follow.
**Steps:** follow `page-procedure.md`.

### Task 47: Diagnose a failing gateway (`admin/diagnose`)

**Kind:** page
**Section:** admin, voice `technical`
**Persona:** admin, internal: no
**Path:** `content/modules/ROOT/pages/admin/diagnose.adoc`
**Outline:** Work from symptom to layer: client, listener, filter, policy, backend, state, storage. Include policy denials that look like gateway errors and streaming failures that look like upstream timeouts.
**Facts to verify:** diagnostics `praxis-ai-core:docs/operating/diagnostics.md`; observability `praxis-ai-core:docs/operating/observability.md`; health `praxis-ai-core:docs/operating/health-checking.md`; OTel `ai:docs/architecture/opentelemetry.md`; policy filter `praxis-ai-core:docs/filters/http/security/policy.md`; translation `ai:docs/conformance/openresponses-translation.md`.
**Content rules:** require `xref:../developer/troubleshoot.adoc`; require `xref:health-observability.adoc`.
**Prerequisites:** running gateway.
**Steps:** follow `page-procedure.md`.

### Task 48: Configuration quick reference (`reference/configuration`)

**Kind:** page
**Section:** reference, voice `reference`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/reference/configuration.adoc`
**Outline:** A curated quick reference for listeners, filter chains, filters, clusters, admin, private-upstream options, and the validate and reload commands, linking the field reference.
**Facts to verify:** core configuration `praxis-ai-core:docs/operating/configuration.md`; standalone configuration `praxis:docs/operating/configuration.md`; AI filter fields `ai:docs/filters/reference.md`.
**Content rules:** require `xref:../overview/first-run.adoc`; require `--validate`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 49: Filter catalog (`reference/filters`)

**Kind:** page
**Section:** reference, voice `reference`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/reference/filters.adoc`
**Outline:** A table of the filters used in the guide, grouped by task, with purpose, standard-image availability, and the page that shows it in context.
**Facts to verify:** core filters `praxis:docs/filters/README.md`, `praxis:docs/filters/reference.md`; AI filters `ai:docs/filters/README.md`, `ai:docs/filters/reference.md`; feature gates `ai:docs/features.md`.
**Content rules:** require `xref:../configurer/filter-catalog.adoc`; require `experimental`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 50: API path compatibility matrix (`reference/api-paths`)

**Kind:** page
**Section:** reference, voice `reference`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/reference/api-paths.adoc`
**Outline:** A compatibility matrix for OpenAI Responses, Chat Completions, Anthropic Messages, MCP, and A2A by native forwarding or translation, with streaming, tools, and state support and the image profile that provides each.
**Facts to verify:** translation matrix `ai:docs/conformance/translation-matrix.md`; translation `ai:docs/conformance/openresponses-translation.md`; state conformance `ai:docs/conformance/openai-responses-state-conformance.md`; Anthropic `ai:docs/anthropic-messages.md`; feature gates `ai:docs/features.md`; image profiles `ai:docs/developing/release.md`.
**Content rules:** require `experimental`; require `translation`; require `xref:../developer/choose-api-path.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 51: Build features and defaults (`reference/build-features`)

**Kind:** page
**Section:** reference, voice `reference`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/reference/build-features.adoc`
**Outline:** Build features and defaults for the standard and experimental image profiles, the policy engine, OpenTelemetry, FIPS, and experimental features that change the guide's advice.
**Facts to verify:** AI features `ai:docs/features.md`; image profiles `ai:docs/developing/release.md`; core build features `praxis:docs/operating/build-features.md`; FIPS `praxis:docs/operating/fips.md`, `ai:docs/operations/fips.md`, `grid:docs/fips.md`.
**Content rules:** require `experimental`; require `FIPS`; forbid `production-ready`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

### Task 52: Glossary (`reference/glossary`)

**Kind:** page
**Section:** reference, voice `reference`
**Persona:** shared, internal: no
**Path:** `content/modules/ROOT/pages/reference/glossary.adoc`
**Outline:** Definitions for listener, filter chain, filter, cluster, route, upstream, provider route, policy decision, session taint, response store, overlay, control plane, and data plane, in words the audience already knows.
**Facts to verify:** definitions from `praxis:docs/architecture/pipeline-concepts.md`, `praxis:docs/operating/load-balancing.md`, `policy:docs/content/apl/tainting.md`, `ai:docs/architecture/response-store.md`, `grid:docs/architecture/overview.md`. Each term cites the page that owns its meaning.
**Content rules:** require `xref:../architecture/listeners-chains-filters.adoc`; require `xref:../architecture/routing-and-backends.adoc`; require `xref:../architecture/policy-evaluation.adoc`.
**Prerequisites:** none.
**Steps:** follow `page-procedure.md`.

---

## Self-Review

- Spec coverage: every page and diagram in the spec has a task. The 48 page tasks and 4 diagram tasks match the page list.
- Baseline: every task cites only the five pinned sources. Release-skew and build-profile constraints are global.
- Sources: each task names candidate hints; implementers verify exact paths and line ranges at the pinned refs.
- Content rules: high-risk pages carry rules for the experimental profile, the release skew, the lab-only limit, and the technical preview. The global podman and dash rules are added in Task 5.
- Proportion: tasks list facts and hints, not page prose. The page procedure and global constraints carry the writing rules.
