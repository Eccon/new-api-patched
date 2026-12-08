# Custom new-api Builder

Builds official `QuantumNous/new-api` source with local patches and publishes
static binary releases. This repository is not a fork of the upstream source
tree.

## Build Modes

- Patch Mode
  - `patched` builds upstream source with all files under `patches/*.patch`
    applied. This is the default and keeps the existing release tags.
  - `upstream` builds the same upstream source without applying any local patch.
    It publishes to separate `upstream-*` releases so comparison builds never
    overwrite patched releases.

- Stable
  - Manual runs can specify an upstream tag or leave it empty to use the latest
    stable upstream tag.
  - Scheduled runs check the latest stable upstream tag, excluding `alpha` and
    `nightly`.
  - Release tag, release name, and runtime version all use the upstream tag.
  - The build is skipped when the matching Release already exists.
  - Manual runs can enable force rebuild to update an existing Release.

- Alpha
  - Manual runs can enter `alpha`.
  - Scheduled runs also check `alpha` daily.
  - Builds the latest upstream default-branch commit.
  - Release tag is fixed to `alpha`.
  - Release name and runtime version use `alpha-<upstream commit short hash>`.
  - The build is skipped when the existing `alpha` Release already has the same
    release name.
  - Before updating `alpha`, all uploaded assets in that Release are deleted.
    The Release and tag are kept.
  - Manual runs can enable force rebuild to rebuild the current alpha source.

## Workflow

1. Resolve the upstream source.
2. Check out upstream source.
3. Apply `patches/*.patch` when patch mode is `patched`; skip this step when
   patch mode is `upstream`.
4. Print the patched source diff summary.
5. Build the frontend assets.
6. Build pure-Go binaries with `CGO_ENABLED=0`:
   - `linux/amd64`
   - `linux/arm64`
   - `darwin/arm64`
7. Publish binaries and `checksums.txt` to a GitHub Release with a short build
   summary in the Release body.

No Docker image is built.

## Patches

- `0001-custom-upstream-user-agent-env-fallback.patch`
  - Adds upstream User-Agent env support:
    - `UPSTREAM_USER_AGENT_OPENAI`
    - `UPSTREAM_USER_AGENT_CLAUDE`
    - `UPSTREAM_USER_AGENT_GEMINI`
  - Keeps channel/header override User-Agent higher priority.
  - Falls back to the incoming request User-Agent when no env User-Agent is configured.
  - Includes OpenAI Alpha Search in the OpenAI User-Agent family.
  - Clears the response-derived final request format at the start of each channel attempt so normal cross-protocol retries use the current conversion.

- `0002-custom-request-user-agent-log-display.patch`
  - Stores the incoming request User-Agent once in `logs.other.request_user_agent`.
  - Shows it in the default web usage-log detail dialog for all users.
  - Does not add or migrate any database columns.

- `0003-show-cache-read-rate-in-usage-logs.patch`
  - Shows cache read token rate beside the usage-log list cache read value in the web frontend.
  - Uses `cache_tokens / prompt_tokens` for OpenAI-style usage.
  - Uses `cache_tokens / (prompt_tokens + cache_tokens)` for Claude/Anthropic usage.
  - Does not add or migrate any database columns.

- `0004-show-running-request-count-in-usage-logs.patch`
  - Adds the current running relay request count to the administrator-only `/api/log/stat` response.
  - Shows the value as `RUN` only in the administrator usage-log view.
  - Refreshes usage-log statistics every 5 seconds only in the administrator view.
  - Changes the default usage-log end time to the end of the current day.
  - Does not add or migrate any database columns.

- `0005-configure-default-relay-network-family.patch`
  - Adds `RELAY_DIRECT_NETWORK_FAMILY=auto|ipv4_only|ipv6_only` for relay clients without an explicit channel proxy.
  - Leaves `auto` untouched; the `only` modes wrap the inherited `DialContext` on every direct HTTP/2 shard without replacing its timeout, keepalive, or context handling.
  - Keeps explicit HTTP/HTTPS and SOCKS channel proxies, plus the SSRF-protected fetch client, on their existing dialing behavior.
  - Treats an environment proxy as the dial target and requires a restart after changing the setting.

- `0006-native-stream-response-header-timeout.patch`
  - Reuses upstream's native `RELAY_RESPONSE_HEADER_TIMEOUT` transport protection, including its 1800-second default and application to relay transports and HTTP/2 shards.
  - Classifies native HTTP/1 and HTTP/2 response-header timeout errors as `upstream error: response header timeout` while preserving the existing relay error code.
  - Adds `RELAY_NON_STREAM_TIMEOUT` as the total `http.Client.Timeout` for non-stream relay attempts; `RELAY_TIMEOUT` remains the fallback and, when set, the upper bound.
  - Keeps stream requests outside `RELAY_NON_STREAM_TIMEOUT`; their total client timeout continues to use `RELAY_TIMEOUT`.
  - Reuses the normalized transport and connection pools when only the client-level total timeout differs.
  - Applies the same client selection to AWS Bedrock and prevents the AWS SDK from internally retrying upstream response-header timeout errors for both stream and non-stream requests.
  - Leaves the known AWS non-stream limitation documented in code: `RELAY_NON_STREAM_TIMEOUT` is per HTTP attempt and does not yet bound the SDK's complete retry cycle.

- `0007-skip-retry-after-client-disconnect.patch`
  - Skips relay retry when the downstream request context is already done.
  - Prevents extra channel switches after the client has already disconnected.
  - Keeps the current upstream request construction unchanged.

- `0008-responses-terminal-error-event.patch`
  - Emits a Responses-style synthetic `event: error` SSE event only when a stream ends without any terminal event.
  - Records stream inactivity timeout as `stream_inactivity_timeout` instead of the generic `timeout`.
  - Leaves `response.completed` streams without `[DONE]` unchanged.

- `0009-close-relay-error-response-body-on-read-failure.patch`
  - Closes upstream error-response bodies even when reading the body fails.
  - Keeps successful error-body parsing and error classification unchanged.
  - Adds a regression test that verifies the body is closed exactly once on read failure.

- `0010-release-memory-body-storage-buffers.patch`
  - Clears in-memory request-body buffer references when `memoryStorage.Close()` runs.
  - Helps large request bodies become garbage-collectable after request cleanup.
  - Does not change disk-backed body storage behavior or request replay semantics before close.

- `0011-relay-timing-diagnostics.patch`
  - Logs `relay request received` for text, Responses, and Gemini generate relay paths as soon as the route tag middleware runs.
  - Adds millisecond precision to normal application, system, and fatal log timestamps.
  - Adds optional relay preflight and upstream timing logs controlled by `RELAY_TIMING_LOG_ENABLED`.
  - Uses Go HTTP trace hooks on the shared relay request path to capture DNS, connect, TLS, connection reuse, request-write, first-byte, and response-header timing.
  - Logs successful local request-write completion and complete response-header receipt with channel, model, stream mode, retry index, write sequence, status, protocol, and elapsed durations.
  - Treats request-write completion as a local transport event rather than an upstream acknowledgement; an upstream early response may be logged before request writing finishes.
  - Reads late HTTP trace callbacks through a synchronized snapshot so stream probes and the final timing summary can use the newest available attempt data.
  - Splits preflight `model_request` timing into request body storage, body bytes access, body decode, and body reset phases.
  - Logs request body size and whether body storage is memory-backed or disk-backed when timing diagnostics are enabled.
  - Reports timing stages that a request does not execute as `-`, including `sensitive_check` when no separate check runs and `body_bytes` when a disk body is decoded through a reader.
  - Adds optional early SSE line probes controlled by `RELAY_TIMING_LOG_STREAM_PROBE_COUNT`.
  - Keeps `relay request received` always on for the narrowed relay paths so request arrival can be correlated even when timing diagnostics are disabled.
  - Logs failed upstream attempt timing before relay retry overwrites the final attempt timing.
  - Logs timing fields, event kind, line length, path, client IP, model/channel/status, connection reuse data, and upstream write error text when present.
  - Covers requests sent through the shared relay `doRequest` path; SDK-managed and channel-specific auxiliary HTTP clients are outside these two transport event logs.
  - Does not log request bodies, response bodies, Authorization values, API keys, headers, or raw query strings.
  - Passes the request's upstream addresses to the upstream masking helper before logging error text. Custom upstream and proxy addresses are masked; preset official endpoints and unrelated URLs remain readable. IP addresses, URL query values, URL userinfo, and `api_key` values remain masked.
  - Adapts the three error-text masking calls to upstream commit `19d435e7fdfdaa2b9a734a76393f112cf980b815`; this refresh includes masking behavior changes as well as context updates.

- `0012` (retired; no active patch file)
  - Retired because upstream commit `ed7c4e35d` added structured response-model observation, persistence, and display across the supported protocol paths.
  - The number is intentionally left unused and will not be reassigned; active patch ordering continues with `0013`.
  - Legacy `actual_model_name` display compatibility and the prior synthetic usage-frame model fallback are intentionally not retained.

- `0013-add-openai-alpha-search-relay.patch`
  - Extends the upstream `POST /v1/alpha/search` handler to allow ordinary OpenAI channels alongside Sub2API, Codex, and Advanced Custom channels.
  - Reuses the upstream Alpha Search request mapping, OpenAI adaptor, response passthrough, billing, logging, and retry behavior unchanged.
  - Lets an unsupported OpenAI-compatible provider return its upstream error and participate in the configured retry policy.
  - Does not add endpoint-specific channel filtering or Alpha Search test files.

- `0014-limit-log-cleanup-to-consumption-logs.patch`
  - Limits asynchronous history-log cleanup counting and deletion to consumption logs.
  - Preserves top-up, management, system, error, refund, login, and unknown log records regardless of their age.
  - Applies the same filter to regular databases and the ClickHouse manual cleanup mutation.
  - Leaves the cleanup API, task state, frontend, and separately configured ClickHouse automatic TTL unchanged.

- `0015-first-response-from-first-upstream-do.patch`
  - Measures usage-log FRT and performance-metric TTFT from the first shared relay HTTP `client.Do` instead of the post-selection request start time.
  - Records the start independently of timing diagnostics and only once, so a failed first attempt and subsequent retry delay remain included.
  - Keeps total request latency, usage duration, retry behavior, and first-response detection unchanged.
  - Retains the legacy request-start fallback for SDK-managed and WebSocket relay paths while preventing a later shared HTTP retry from replacing that fallback.

- `0016-drain-stream-after-downstream-disconnect.patch`
  - Stops downstream SSE writes after request cancellation or a confirmed Write/Flush failure while continuing to drain the current shared HTTP stream for final usage and billing data.
  - Preserves the actual upstream terminal reason, prevents futile relay retries and final error writes to the disconnected client, and clears the drain behavior before a permitted retry can switch to a manual scanner.
  - Applies only to the shared `StreamScannerHandler` paths; SDK-managed, WebSocket, and manual scanner implementations retain their existing lifecycle behavior.
  - Keeps connected-client SSE framing unchanged and retains conservative image-count billing when the upstream drain ends before `done` or EOF.
  - Does not bind the upstream request to the downstream context, persist a downstream-disconnect log field, add a database migration, or add a separate absolute drain deadline.

- `0017-typed-sse-ping-event.patch`
  - Keeps the legacy comment-only `: PING` heartbeat by default and adds a typed `event: ping` with `data: {"type":"ping"}` only for the exact `/v1/messages` and `/v1/responses` paths.
  - Uses the documented Claude Messages ping frame and gives Codex Responses streams a parseable no-op event without injecting JSON data into Chat Completions or Responses Compaction streams.
  - Falls back to the legacy heartbeat when the request, URL, or path is unavailable, while preserving the single-write framing, configured interval, flush behavior, and disconnect handling.

- `0018-rewrite-responses-overload-error.patch`
  - Rewrites `response.failed.response.error.code` from `server_is_overloaded` or `slow_down` to the retryable `server_error` code in Responses SSE streams.
  - Leaves the preceding top-level `error` event and all other `response.failed` error codes unchanged.
  - Records the matched upstream overload as a stream error so usage logs remain visibly failed even when the upstream then ends with EOF.
  - Applies uniformly to Responses clients without buffering earlier stream events or changing the remaining payload fields.

- `0019-optimize-responses-request-body-planning.patch`
  - Replaces each Responses retry attempt's reflection-based deep copy with a typed top-level clone and an independently owned `reasoning` object.
  - For compatible request bodies of at least 4 KiB, derives narrow JSON patches from adaptor changes and reuses the canonical body storage when the outgoing bytes remain unchanged.
  - Falls back to the existing typed marshal behavior for small bodies, unsupported adaptors, incompatible JSON shapes, unknown top-level fields, or changes outside the audited patch set.
  - Preserves disabled-field removal and channel parameter-override ordering, while adding ownership, retry isolation, body-storage, semantic-equivalence, race, and optional captured-corpus coverage.

- `0020` (retired; no active patch file)
  - Retired because upstream commit `bb28f2ccad3f6286a9dc4a0ad9e20f571f57533b` absorbed all dependency changes: Go `1.26`, tokenizer `v0.8.1`, `regexp2/v2 v2.5.1`, and the matching `go.sum` entries.
  - The upstream commit also moved token counting into the independent `tokenkit` module. That broader implementation change is upstream code, not a remaining local patch.
  - The number is intentionally left unused. Active patch ordering continues with `0021`.

- `0021-show-reasoning-effort-in-usage-logs.patch`
  - Adds a `Reasoning Effort` column immediately to the right of the model column in common usage logs.
  - Reads the existing public `other.reasoning_effort` field, so no backend or database changes are required.
  - Reuses the detail view colors: orange for `max`/`xhigh`/`high`, yellow for `medium`, green for `low`/`minimal`, and grey for `none` or unknown values.
  - Shows the same badge beside the model in the mobile usage-log card and leaves rows without a reasoning effort blank.

- `0022-deepseek-standard-third-party-paths.patch`
  - Uses `/v1/messages` and `/v1/responses` for native DeepSeek channels whose Base URL hostname is not `api.deepseek.com`.
  - Preserves the official `/anthropic/v1/messages` and `/responses` paths for `api.deepseek.com`, matching the hostname case-insensitively even with an explicit port.
  - Selects paths automatically without a new setting; Chat Completions, FIM Completions, Search, Fetch, and request/response conversion keep their existing behavior.
  - Expects a Base URL without the endpoint's `/v1` suffix, such as `https://third.example` or `https://third.example/gateway`; the upstream must support the requested protocol.
  - Treats custom-domain proxies as third parties, including proxies that retain DeepSeek's official paths.

## Version Handling

The workflow sets `common.Version` through the full upstream module path:

```text
github.com/QuantumNous/new-api/common.Version
```

- Stable: upstream tag.
- Alpha: `alpha-<upstream commit short hash>`.

## Static Build Notes

Linux builds use:

```text
CGO_ENABLED=0
```

For this project that is the preferred static-compatible mode because the SQLite
driver is pure Go (`github.com/glebarez/sqlite` / `modernc.org/sqlite`). It avoids
linking to the host system glibc and improves compatibility with older Linux
servers.

## Triggers

- Manual: enter an upstream tag, enter `alpha`, or leave empty for the latest
  stable upstream tag. Choose `patched` or `upstream` patch mode. Enable force
  rebuild to update an existing Release.
- Scheduled: runs daily at `00:00 UTC+8` (`16:00 UTC`) for stable and alpha.

## How To Run Manually

1. Open the GitHub repository page.
2. Go to **Actions**.
3. Select **Build custom new-api**.
4. Click **Run workflow**.
5. Enter the official upstream tag, for example:

```text
v1.0.0
```

Leave the tag empty for the latest stable upstream tag, or enter `alpha` for the
latest upstream source commit.

6. Choose the patch mode:

```text
patched
```

for normal custom builds, or:

```text
upstream
```

for an upstream-only comparison build.

7. Download the generated files from the GitHub Release:

```text
alpha                      patched latest upstream source
upstream-alpha             upstream-only latest upstream source
vX.Y.Z                     patched stable/tag source
upstream-vX.Y.Z            upstream-only stable/tag source
```

If upstream code changes conflict with these patches, the action fails at
`git apply --check`. In that case, refresh the patches against the new upstream
tag.
