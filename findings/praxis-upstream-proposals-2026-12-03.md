# Praxis upstream documentation proposals

Date: 2026-12-03

These proposals come from a source-verified review of the Praxis Guide. Each finding was checked against the pinned release and re-verified against the current default branch of the cited repository. Nothing has been filed. Each section is written to be usable as a GitHub issue body after the maintainer picks the ones worth pursuing.

The guide itself is at https://ro14nd.de/praxis-guide-A/.

## praxis-proxy/ai

### Response store docs contradict the example on provisioning

#### Summary

The response-store example says the store is lazily initialized and a provisioning failure makes the filter a no-op, while the architecture page says the provisioner creates pools eagerly and a terminal failure stops startup.

#### Where

- [`examples/configs/openai/responses/response-store.yaml:48-50`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/examples/configs/openai/responses/response-store.yaml#L48-L50)
- [`docs/architecture/response-store.md:95-111`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/architecture/response-store.md#L95-L111)

#### Evidence

The example says: "The store is lazily initialized on the first qualifying request. If initialization fails (bad URL, permissions), the failure is permanent and the filter becomes a no-op."
The architecture page says: "The server-owned provisioner creates pools eagerly; a request filter never does." and "A terminal failure in the initial generation stops process startup with the backend diagnostic, so listeners are not left serving persistent 503 responses."

#### Proposal

Align the example with the architecture page: the server-owned provisioner creates pools eagerly, a terminal failure in the initial generation stops startup, and a failure during a later reload rejects only the candidate generation. Remove the lazy-init/no-op comment. If lazy initialization is actually intended, change the architecture page and the readiness guarantee instead.

### Feature tables and filter reference disagree

#### Summary

Three separate rows describe build membership or filters differently from the manifests and the generated reference.

#### Items

- [ ] The experimental opt-in list omits anthropic-mcp-connector-filter, while the server manifest gates that filter with the experimental marker. <!-- UF-6 -->

  - [`docs/features.md:118-122`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/features.md#L118-L122)
  - [`server/Cargo.toml:70`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/server/Cargo.toml#L70)

  Evidence: The opt-in list at docs/features.md:120-125 omits the filter, while server/Cargo.toml:70 defines it with the experimental marker.

- [ ] The feature table names openai_mcp_streaming_selector, which the generated filter reference omits, while register.rs registers openai_chat_completions_to_bedrock_converse without a matching reference row. <!-- UF-7 -->

  - [`docs/features.md:111`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/features.md#L111)
  - [`docs/filters/reference.md:73-94`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/filters/reference.md#L73-L94)
  - [`filters/src/register.rs:157`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/filters/src/register.rs#L157)

  Evidence: docs/features.md:111 names openai_mcp_streaming_selector; docs/filters/reference.md has no row for it; register.rs:157 registers openai_chat_completions_to_bedrock_converse with no reference row.

- [ ] The features page calls basic-auth-filter an experimental opt-in, while the workspace dependency enables it on every AI build. <!-- UF-8 -->

  - [`docs/features.md:123`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/features.md#L123)
  - [`Cargo.toml:128`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/Cargo.toml#L128)

  Evidence: docs/features.md:120-124 calls basic-auth-filter an opt-in; Cargo.toml:128 enables it on the workspace praxis-filter dependency for every build.

#### Proposal

1. Add anthropic-mcp-connector-filter to the experimental opt-in list in docs/features.md.
2. Add reference rows for openai_mcp_streaming_selector and openai_chat_completions_to_bedrock_converse, or remove them from the feature table and the registration list.
3. Reword basic-auth-filter: it is not an opt-in for the AI workspace. Either remove it from the list or stop enabling it unconditionally.

### Quickstart container fails its own health check

#### Summary

The quickstart configuration has no admin block, while the image health check probes 127.0.0.1:9901 and the built-in default binds that listener, so the container reports unhealthy with the quickstart file.

#### Where

- [`docs/getting-started/quickstart.md:24-57`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/getting-started/quickstart.md#L24-L57)
- [`Containerfile:154-157`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/Containerfile#L154-L157)
- [`server/src/default.yaml:11-14`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/server/src/default.yaml#L11-L14)

#### Evidence

The quickstart configuration has no admin block. The Containerfile health check probes http://127.0.0.1:9901/healthy, and server/src/default.yaml binds metrics_address 127.0.0.1:9901 when no configuration file is passed. With the quickstart file, nothing binds 9901 and the container is unhealthy.

#### Proposal

Add an admin block to the quickstart configuration with metrics_address 127.0.0.1:9901, or change the image health check to probe the address the quickstart binds. Adding the block is the smaller change and keeps the image contract.

### The documented OpenTelemetry build enables no exporter

#### Summary

The OpenTelemetry page prescribes --features opentelemetry, but the AI feature forwards only an empty marker and no core exporter feature, so the documented command enables AI spans without a core OTLP exporter.

#### Where

- [`docs/architecture/opentelemetry.md:5-12`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/architecture/opentelemetry.md#L5-L12)
- [`server/Cargo.toml:82`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/server/Cargo.toml#L82)
- [`filters/Cargo.toml:102`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/filters/Cargo.toml#L102)

#### Evidence

The page says "Build the proxy with: cargo build --release -p praxis-ai-proxy --features opentelemetry" and "It installs no exporter". The AI feature is defined as opentelemetry = ["praxis-ai-filters/opentelemetry"], and the filters feature is empty. No feature forwards praxis-protocol/otel or praxis-filter/otel, so the command enables AI spans but no core OTLP exporter.

#### Proposal

Add the core features to the documented command, for example --features opentelemetry,praxis-protocol/otel,praxis-filter/otel, or forward those features from the AI opentelemetry feature so the single documented flag installs the exporter.

### Smaller documentation and reference fixes

#### Summary

A missing PostgreSQL backup procedure and a stale FIPS example tag are independent small gaps.

#### Items

- [ ] The store documentation gives SQLite backup guidance but no PostgreSQL backup or restore command and no schedule for either backend. <!-- UF-12 -->

  - [`docs/architecture/response-store.md:224-228`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/architecture/response-store.md#L224-L228)

  Evidence: The store page gives SQLite backup advice at docs/architecture/response-store.md:224-228 but no PostgreSQL backup command and no schedule for either backend.

- [ ] The FIPS page uses 0.3.0-fips in its example tag and podman command, against the pinned 0.13.0 release line. <!-- UF-13 -->

  - [`docs/operations/fips.md:36`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/operations/fips.md#L36)
  - [`docs/operations/fips.md:121`](https://github.com/praxis-proxy/ai/blob/dde6219568f55d95d47a5d6be3c679ca7bee04d9/docs/operations/fips.md#L121)

  Evidence: docs/operations/fips.md:36 and docs/operations/fips.md:121 use 0.3.0-fips against the current release line.

#### Proposal

1. Add PostgreSQL backup and restore guidance, for example a pg_dump/pg_restore example or a pointer to the operator's backup runbook, and state who owns the schedule.
2. Replace 0.3.0-fips with a <version>-fips placeholder in both places.

## praxis-proxy/praxis (snapshot embedded by Praxis AI)

### Top-level cluster scope differs between two pages

#### Summary

The load-balancing page says top-level clusters feed health checks only, while the configuration page says they also feed /api/stats and startup key-permission checks.

#### Where

- [`docs/operating/load-balancing.md:5`](https://github.com/praxis-proxy/praxis/blob/7904923cf4ee79aa729a5e831e428e4fc28f9396/docs/operating/load-balancing.md#L5)
- [`docs/operating/configuration.md:817-820`](https://github.com/praxis-proxy/praxis/blob/7904923cf4ee79aa729a5e831e428e4fc28f9396/docs/operating/configuration.md#L817-L820)

#### Evidence

The load-balancing page says "top-level clusters feed health checks only". The configuration page says "The top-level clusters: section feeds health checks (and the /api/stats admin view and startup key-permission checks), never proxied traffic".

#### Proposal

Change the load-balancing sentence to match the configuration page: top-level clusters feed health checks, the /api/stats admin view, and startup key-permission checks, and never proxied traffic.

### Endpoint selector disagrees on the strip_header default

#### Summary

The endpoint selector example shows strip_header true with a comment that it is the default, while the field table states no default.

#### Where

- [`docs/filters/http/traffic_management/endpoint_selector.md:48`](https://github.com/praxis-proxy/praxis/blob/7904923cf4ee79aa729a5e831e428e4fc28f9396/docs/filters/http/traffic_management/endpoint_selector.md#L48)
- [`docs/filters/http/traffic_management/endpoint_selector.md:30`](https://github.com/praxis-proxy/praxis/blob/7904923cf4ee79aa729a5e831e428e4fc28f9396/docs/filters/http/traffic_management/endpoint_selector.md#L30)

#### Evidence

The field table says only "Whether to remove the source header after reading it", with no default. The example says "strip_header: true  # default true".

#### Proposal

Decide the intended default. If true is correct, add "Defaults to true" to the field table. If there is no default, remove the comment from the example and show an explicit value.

## praxis-proxy/praxis (standalone proxy)

### Container example does not show a configuration mount

#### Summary

The container example does not show how to mount a configuration into the published image, although the entrypoint reads /etc/praxis/config.yaml.

#### Where

- [`examples/configs/operations/container-default.yaml:10`](https://github.com/praxis-proxy/praxis/blob/7904923cf4ee79aa729a5e831e428e4fc28f9396/examples/configs/operations/container-default.yaml#L10)

#### Evidence

The only standard-image usage line is "docker run -p 8080:8080 praxis:0.8.0". The image entrypoint reads /etc/praxis/config.yaml, and the quickstart documents only a source build.

#### Proposal

Add a container example that mounts a configuration, for example: podman run -p 8080:8080 -v "$PWD/config.yaml:/etc/praxis/config.yaml:ro" ghcr.io/praxis-proxy/praxis:<version>. Mention the read-only mount and the container configuration path.

### Experimental defaults contradict the policy-builtins bundle

#### Summary

The build-features page says every experimental feature is off by default, while the default policy-builtins bundle enables the experimental rate limiter and a default build logs the warning.

#### Where

- [`docs/operating/build-features.md:179-181`](https://github.com/praxis-proxy/praxis/blob/7904923cf4ee79aa729a5e831e428e4fc28f9396/docs/operating/build-features.md#L179-L181)
- [`docs/operating/build-features.md:46-54`](https://github.com/praxis-proxy/praxis/blob/7904923cf4ee79aa729a5e831e428e4fc28f9396/docs/operating/build-features.md#L46-L54)

#### Evidence

The experimental section says "Several features are experimental: each is off by default". The policy section says the standard build uses policy-builtins, which includes "the experimental rate limiter (ratelimit/limitador)", and a default build logs the experimental warning.

#### Proposal

Change the experimental section to: all are off by default except policy-experimental-ratelimit, which the default policy-builtins bundle enables. Keep the warning text.

## praxis-proxy/grid

### FIPS overlay-sync image name is inconsistent

#### Summary

The FIPS page gives grid-overlay-sync:<version>-fips as an image name, while the following text says the overlay-sync image uses the same tag as grid-operator:<version>-fips.

#### Where

- [`docs/fips.md:24`](https://github.com/praxis-proxy/grid/blob/2e91c876ab917641facf9459fdddbb43c2631004/docs/fips.md#L24)
- [`docs/fips.md:33-34`](https://github.com/praxis-proxy/grid/blob/2e91c876ab917641facf9459fdddbb43c2631004/docs/fips.md#L33-L34)

#### Evidence

The tag table lists "grid-overlay-sync:<version>-fips". The text below says a release image is "ghcr.io/praxis-proxy/grid-operator:<version>-fips, and the matching overlay-sync image uses the same tag".

#### Proposal

Pick one naming. If both images are published under the operator tag, change the table row to the operator tag and describe the overlay-sync image as sharing it. If overlay-sync has its own tag, change the text to name that tag.

## praxis-proxy/policy

### Auditing page contradicts its troubleshooting section

#### Summary

The auditing page says a reached verdict is emitted and a request denied before the pipeline still produces a record, while the troubleshooting heading says a denied request produces no record.

#### Where

- [`docs/content/guides/auditing.md:29-40`](https://github.com/praxis-proxy/policy/blob/e104c35fc053554d5d3095898dd7e360c6990933/docs/content/guides/auditing.md#L29-L40)
- [`docs/content/guides/auditing.md:612`](https://github.com/praxis-proxy/policy/blob/e104c35fc053554d5d3095898dd7e360c6990933/docs/content/guides/auditing.md#L612)

#### Evidence

The main text says "a request denied before the pipeline starts, because no route resolved for it, still produces a record". The troubleshooting section says "A denied request produces no record. Check the logger is in sink mode with no ...".

#### Proposal

Make the troubleshooting sentence conditional: a denied request produces no record when the logger is not in sink mode. Keep the main promise that a reached verdict and a pre-pipeline denial both produce a record.
