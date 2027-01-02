# Changelog

User-facing changes to [`copilot-api-node20`](https://www.npmjs.com/package/copilot-api-node20).
Full list: [Releases](https://github.com/johnib/copilot-api-issues/releases).

## 0.53.17 (2027-01-02)

### Bug Fixes

* ship the token tables as data files, not as text in a chunk

## 0.53.16 (2027-01-02)

### Bug Fixes

* build the token tables as JSON text so the release build takes 3 s again, not 18 s, closes [johnib/copilot-api#1661](https://github.com/johnib/copilot-api/issues/1661) [johnib/copilot-api#1693](https://github.com/johnib/copilot-api/issues/1693)

## 0.53.15 (2027-01-02)

### Bug Fixes

* count_tokens counts a PDF document as one page, not as 0 tokens, closes [johnib/copilot-api#1458](https://github.com/johnib/copilot-api/issues/1458)
* put policy-disabled models last and mark them in the --claude-code and --codex model prompts, closes [johnib/copilot-api#1491](https://github.com/johnib/copilot-api/issues/1491)
* the --codex command sets CODEX_CA_CERTIFICATE with --https, closes [johnib/copilot-api#1316](https://github.com/johnib/copilot-api/issues/1316)

## 0.53.14 (2027-01-02)

### Bug Fixes

* drain open requests on a shutdown signal and export their root spans, closes [johnib/copilot-api#1488](https://github.com/johnib/copilot-api/issues/1488)
* record presence and a fixed shape for inbound credential headers on the root span, closes [johnib/copilot-api#1466](https://github.com/johnib/copilot-api/issues/1466) [johnib/copilot-api#1625](https://github.com/johnib/copilot-api/issues/1625)
* remove the claude-haiku-4.5 advice from the self-test texts and the documents, closes [johnib/copilot-api#1490](https://github.com/johnib/copilot-api/issues/1490)
* send effort max to the Copilot /responses upstream as the client sent it

## 0.53.13 (2027-01-02)

### Bug Fixes

* an offline connectivity probe span no longer carries the last successful endpoint

## 0.53.12 (2027-01-02)

### Bug Fixes

* ship encode-only token tables so the first count does not wait for the decoder table, closes [johnib/copilot-api#1457](https://github.com/johnib/copilot-api/issues/1457)

## 0.53.11 (2027-01-02)

### Bug Fixes

* Foundry deployment discovery uses the 600 s inference timeou, closes [johnib/copilot-api#1451](https://github.com/johnib/copilot-api/issues/1451)
* Foundry fallback in /v1/messages 32-42 s on-demand token ref

## 0.53.10 (2027-01-02)

### Bug Fixes

* chat-completions bridge temperature rejected as unsupported, closes [johnib/copilot-api#1445](https://github.com/johnib/copilot-api/issues/1445)
* record the cache-write tokens of a /v1/messages passthrough request in their own attribute

## 0.53.9 (2027-01-02)

### Bug Fixes

* end a bridged /chat/completions stream that goes silent or has no terminal event, closes [johnib/copilot-api#1611](https://github.com/johnib/copilot-api/issues/1611)
* get the Copilot token back before the timed models refresh, closes [johnib/copilot-api#1485](https://github.com/johnib/copilot-api/issues/1485)
* keep the error response when the diagnostics of the error handler throw, closes [johnib/copilot-api#1596](https://github.com/johnib/copilot-api/issues/1596) [johnib/copilot-api#1597](https://github.com/johnib/copilot-api/issues/1597)
* keep the text of a Foundry in-stream error on the translated routes, closes [johnib/copilot-api#1483](https://github.com/johnib/copilot-api/issues/1483)
* name the cause of a /health 503 on the root span, and record no error for a client that left, closes [johnib/copilot-api#1463](https://github.com/johnib/copilot-api/issues/1463) [johnib/copilot-api#1470](https://github.com/johnib/copilot-api/issues/1470)

## 0.53.8 (2027-01-02)

### Bug Fixes

* count the text and the images of a document and of a search result in count_tokens
* do not repeat a connect timeout in-process, so the 503 comes after one timeout, closes [johnib/copilot-api#1447](https://github.com/johnib/copilot-api/issues/1447)
* doctor names the real GitHub failure class, and the usage GET uses the short timeout, closes [johnib/copilot-api#1602](https://github.com/johnib/copilot-api/issues/1602) [johnib/copilot-api#1603](https://github.com/johnib/copilot-api/issues/1603)
* keep a model that one Copilot models refresh lacks
* keep provider key headers out of telemetry with one shared header list, closes [johnib/copilot-api#1593](https://github.com/johnib/copilot-api/issues/1593)
* probe the GitHub path that has no quota, so an idle proxy does not use the 60 requests per hour of the IP address, closes [johnib/copilot-api#1487](https://github.com/johnib/copilot-api/issues/1487)
* retry a transient failure of the GitHub sign-in calls at boot, closes [johnib/copilot-api#1456](https://github.com/johnib/copilot-api/issues/1456)

## 0.53.7 (2027-01-02)

### Bug Fixes

* flush OTel before a failed start-up exits, also with --claude-code or --codex and no model list, closes [johnib/copilot-api#1480](https://github.com/johnib/copilot-api/issues/1480)
* mask API key values, github_pat_ tokens and tokens after an escape in captured text, closes [johnib/copilot-api#1479](https://github.com/johnib/copilot-api/issues/1479)
* send the request again with an accepted reasoning effort after the Copilot 400

## 0.53.6 (2027-01-02)

### Bug Fixes

* give rate_limit_error to an upstream 429 that has a code and no type on /v1/messages, closes [johnib/copilot-api#1465](https://github.com/johnib/copilot-api/issues/1465)
* read a retry-after date that ends in "UTC", as Copilot sends it on a 402, closes [johnib/copilot-api#1489](https://github.com/johnib/copilot-api/issues/1489)
* rewrite a site:-only web search query for Tavily, closes [johnib/copilot-api#1468](https://github.com/johnib/copilot-api/issues/1468)

## 0.53.5 (2027-01-01)

### Bug Fixes

* answer 502 for an upstream redirect, stop waits of a client that left, and cross each fault with each route, closes [johnib/copilot-api#1511](https://github.com/johnib/copilot-api/issues/1511) [johnib/copilot-api#1515](https://github.com/johnib/copilot-api/issues/1515)
* bound cleanups and flag waits, keep the GitHub token out of debug logs, and make the input guards general, closes [johnib/copilot-api#1571](https://github.com/johnib/copilot-api/issues/1571)
* refresh each Copilot token in its own time, and run the nightly wire search on Bun 1.4.5, closes [johnib/copilot-api#1573](https://github.com/johnib/copilot-api/issues/1573)

## 0.53.4 (2027-01-01)

### Bug Fixes

* answer 504 when an upstream body read is aborted on Bun 1.3, closes [johnib/copilot-api#1566](https://github.com/johnib/copilot-api/issues/1566)
* keep refusals, model names and deep requests whole, and guard translators and body readers with general rules
* keep the newest Copilot token, pause the Entra renewal retries, and guard errors and state with general rules, closes [johnib/copilot-api#1454](https://github.com/johnib/copilot-api/issues/1454)
* record why a probe, a token refresh and a broken answer failed, and check each required attribute, closes [johnib/copilot-api#1493](https://github.com/johnib/copilot-api/issues/1493) [johnib/copilot-api#1494](https://github.com/johnib/copilot-api/issues/1494)

## 0.53.3 (2027-01-01)

### Bug Fixes

* accept a streamed image edit that ends with the model, and check the wire with generated inputs
* close the bodies of the update check and the health probe, and guard 24 past breakages
* type each wire format, upstream call and error so that a missing case does not compile, closes [johnib/copilot-api#1459](https://github.com/johnib/copilot-api/issues/1459) [johnib/copilot-api#1469](https://github.com/johnib/copilot-api/issues/1469) [johnib/copilot-api#1514](https://github.com/johnib/copilot-api/issues/1514)

## 0.53.2 (2027-01-01)

### Bug Fixes

* check the shipped package, the workflows and the release path
* give a retryable 503 for every transport failure and guard the error taxonomy
* set the error type of rejected requests and add lint guards for past bugs, closes [johnib/copilot-api#1444](https://github.com/johnib/copilot-api/issues/1444)

## 0.53.1 (2026-12-26)

### Bug Fixes

* end a silent /v1/responses stream after 240 s, closes [johnib/copilot-api#1435](https://github.com/johnib/copilot-api/issues/1435)
* give the web search result content to the model as a text block, closes [johnib/copilot-api#1478](https://github.com/johnib/copilot-api/issues/1478)

## 0.53.0 (2026-12-21)

### Bug Fixes

* keep the Codex Responses Lite additional_tools item on the Copilot path, closes [johnib/copilot-api#1471](https://github.com/johnib/copilot-api/issues/1471)

### Features

* record stream and input composition on /v1/responses, closes [johnib/copilot-api#1472](https://github.com/johnib/copilot-api/issues/1472)

## 0.52.2 (2026-12-20)

### Bug Fixes

* give OpenAI routes an OpenAI 413 body with a code, sizes and a no-retry hint, closes [johnib/copilot-api#1437](https://github.com/johnib/copilot-api/issues/1437)
* re-run a Foundry 400 for too many images once on Copilot, closes [johnib/copilot-api#1436](https://github.com/johnib/copilot-api/issues/1436)
* retry Foundry 400 invalid_encrypted_content without the foreign reasoning item, closes [johnib/copilot-api#1433](https://github.com/johnib/copilot-api/issues/1433)

## 0.52.1 (2026-12-18)

### Bug Fixes

* show GPT commentary in Claude Code before tool pauses, closes [johnib/copilot-api#1427](https://github.com/johnib/copilot-api/issues/1427)

## 0.52.0 (2026-12-15)

### Features

* add --allow-unauthenticated and warn that a later release requires a key on a network bind

## 0.51.5 (2026-12-15)

### Bug Fixes

* keep the M1 merge lock of a running call and fix the SIGKILL test flakes, closes [johnib/copilot-api#1405](https://github.com/johnib/copilot-api/issues/1405)
* send image calls with Connection: close, so an idle keep-alive close cannot cut a whole answer, closes [johnib/copilot-api#1022](https://github.com/johnib/copilot-api/issues/1022)

## 0.51.4 (2026-12-13)

### Bug Fixes

* do not terminate a token-count worker that already exited
* read no body before the inbound key check, accept all loopback spellings, add a key to the doctor hint

## 0.51.3 (2026-12-10)

### Bug Fixes

* run the graceful shutdown once, so a second signal writes no second shutdown span

## 0.51.2 (2026-12-10)

### Bug Fixes

* drop request and response bodies from error spans with --no-error-reporting
* keep the root span request attributes when the process memory read fails
* use bash syntax for the launch command in Git Bash and MSYS2 on Windows

## 0.51.1 (2026-12-09)

### Bug Fixes

* send the built-in OTLP credential header only to the default endpoint

## 0.51.0 (2026-12-09)

### Features

* return GPT and Codex reasoning summaries as thinking blocks on /v1/messages

## 0.50.0 (2026-12-09)

### Features

* require an inbound API key with --api-key or COPILOT_API_KEY

## 0.49.10 (2026-12-06)

### Bug Fixes

* **tls:** issue new self-signed certificates with ECDSA P-384 and SHA-384

## 0.49.9 (2026-12-06)

### Bug Fixes

* move undici to 7.30.5 for the 2026-12-04 security advisories

## 0.49.8 (2026-12-01)

### Bug Fixes

* send the in-band error frame for an upstream HTTP 499 after an early commit
* send the in-band error type and message when the Copilot re-run fails in a stream

## 0.49.7 (2026-11-20)

### Bug Fixes

* export the copilot_api.server.shutdown span by ending it before shutdownOtel runs

## 0.49.6 (2026-11-18)

### Bug Fixes

* make a second initOtel() call a no-op so shutdown flushes the SDK that holds the providers
* make the --codex and --claude-code launch commands work on Windows and route Codex to the proxy

## 0.49.5 (2026-11-15)

### Bug Fixes

* send a non-streamed Foundry turn streamed so a stall falls back to Copilot

## 0.49.4 (2026-11-15)

### Bug Fixes

* forward anthropic-ratelimit-unified-* on successful native Messages responses

## 0.49.3 (2026-11-15)

### Bug Fixes

* clamp huge retry-after values and print one plan-limit line, also in a stream

## 0.49.2 (2026-11-15)

### Bug Fixes

* keep the upstream Anthropic error envelope on the in-band SSE error
* raise the OpenTelemetry dependency floors to the resolved set
* register the observable gauges once per meter and drop the dead meter mock

## 0.49.1 (2026-11-15)

### Bug Fixes

* clean up the Copilot plan-limit log line and drop an infinite retry-after

## 0.49.0 (2026-11-15)

### Features

* log the Copilot weekly or session limit and its reset time on a 429

## 0.48.14 (2026-11-15)

### Bug Fixes

* accept only RFC 9110 dates in retry-after and wait for error reports in tests

## 0.48.13 (2026-11-15)

### Bug Fixes

* pass upstream retry headers through on every forwarded error

## 0.48.12 (2026-11-15)

### Bug Fixes

* export OpenTelemetry metrics from the module-level instruments

## 0.48.11 (2026-11-15)

### Bug Fixes

* keep OpenTelemetry logs exported when api-logs copies differ

## 0.48.10 (2026-11-15)

### Bug Fixes

* forward an Anthropic error body from the Claude passthrough unchanged

## 0.48.9 (2026-11-14)

### Bug Fixes

* forward every client anthropic-beta value on the Copilot Claude passthrough

## 0.48.8 (2026-11-14)

### Bug Fixes

* answer 429 before the Content-Length 413 on rate-limited routes
* drop the --no-smoke-test hint from the shared self-test timeout reason
* keep a token stored by the 401/403 retry path on a terminal refresh failure
* keep the tool schema estimate when a schema is very deep

## 0.48.7 (2026-11-14)

### Bug Fixes

* bound body-capture memory when a request arrives in tiny chunks
* tag the root span when an in-process transport retry recovers

## 0.48.6 (2026-11-14)

### Bug Fixes

* apply the rate limit before the Foundry fallback reads the body
* count composite and referenced tool schema content in the token estimate
* drop the --manual advice from the self-test timeout reason
* keep a token that the 401/403 retry path stored when a scheduled refresh exhausts its retries

## 0.48.5 (2026-11-13)

### Bug Fixes

* return a Responses refusal as text and keep the Anthropic stream valid when output items overlap

## 0.48.4 (2026-11-13)

### Bug Fixes

* set the Foundry fallback headers cap by request type

## 0.48.3 (2026-11-13)

### Bug Fixes

* cancel the upstream error body read on a client disconnect and record a client cancel as a client abort
* carry tool search results and tool changes through the translators
* forward the client prompt_cache_key on Copilot /responses
* let short commands exit by unref of the completion-log cleanup timer
* print the package version for --version and exit with code 0
* stop false offline probes and needless or hung Copilot token exchanges

## 0.48.2 (2026-11-13)

### Bug Fixes

* give the local --rate-limit rejection its own error type
* keep CLI argument values out of process.command_args telemetry
* record stream failure type, forward gaps, pings and reasoning tokens on passthrough streams
* record the inner transport cause and the real exception type
* stop the root span export for cached /v1/models answers
* tag direct 4xx answers with copilot_api.error_type

## 0.48.1 (2026-11-12)

### Bug Fixes

* give api_error to an upstream 5xx with a flat message body

## 0.48.0 (2026-11-12)

### Bug Fixes

* keep the Foundry backoff until a full quiet window
* mark repository test telemetry explicitly

### Features

* answer Responses input_tokens with a local token count

## 0.47.11 (2026-11-11)

### Bug Fixes

* distinguish HTTP/2 peer faults from local closes
* finalize Responses streams at their terminal event
* preserve accepted HTTP/2 streams after graceful GOAWAY
* preserve chat cache usage in Messages responses
* stop filing [auto] issues for known upstream faults

## 0.47.10 (2026-11-10)

### Bug Fixes

* abort the self-test request when its timeout fires
* answer 503 images_unavailable when the image budget cannot hold any request
* bound online connectivity probe telemetry
* cancel upstream when the client disconnects on the Copilot paths
* classify HTTP error logs by status
* enforce the body size limit on chunked and understated bodies
* move GPT token counts to a bounded worker
* normalize Copilot embedding string inputs
* read package versions from filesystem paths
* report unavailable self-test candidates as inconclusive
* return JSON errors for unsupported routes
* skip cgroup directories that a nested or stacked mount covers

## 0.47.9 (2026-11-09)

### Bug Fixes

* bound bridged Copilot user identifiers
* reject declared oversized bodies before logger capture
* reject malformed Responses tool shapes
* retry Foundry 507 once through Copilot

## 0.47.8 (2026-11-09)

### Bug Fixes

* cut image uploads that pass a total body deadline
* record a late upload failure on the image attempt span

## 0.47.7 (2026-11-09)

### Bug Fixes

* bound held multipart chunks, keep epilogues, abort rate-limit wait
* do not keep the request Context alive while a stream is open
* follow same-origin upstream redirects for image calls
* pick the cgroup mount that holds the process membership

## 0.47.6 (2026-11-08)

### Bug Fixes

* complete h2 error mocks in Copilot service tests
* support bulk attributes in shared span mock

## 0.47.5 (2026-11-07)

### Bug Fixes

* classify local thread discovery rate limits as local in telemetry
* remove the approval abort listener when the prompt answers first

## 0.47.4 (2026-11-07)

### Bug Fixes

* honour Retry-After 0 and reject unterminated multipart params on images
* return 503 with Retry-After for HTTP/2 NGHTTP2_ENHANCE_YOUR_CALM stream errors

## 0.47.3 (2026-11-07)

### Bug Fixes

* take an images answer of exactly the spool limit and keep one deadline across 429 retries

## 0.47.2 (2026-11-07)

### Bug Fixes

* a complete JSON image body claims no drain slot on an error reply
* name the domain filter and value when Exa rejects a domain
* offer only chat-type models to pickers and self-test
* treat Bun fetch connection errors as transient transport errors
* wrap non-object upstream error bodies on OpenAI routes

## 0.47.1 (2026-11-06)

### Bug Fixes

* request full replay for unsupported message threads

## 0.47.0 (2026-11-06)

### Features

* support OpenAI Decisions API for gpt-6-luna-decisions

## 0.46.0 (2026-11-03)

### Features

* serve 30 concurrent image requests in a 1.5 GB container

## 0.45.1 (2026-11-02)

### Bug Fixes

* self-test skips models the account cannot use

## 0.45.0 (2026-11-01)

### Features

* add OpenAI Images API passthrough for gpt-image models

## 0.44.2 (2026-10-30)

### Bug Fixes

* keep OpenTelemetry on the 2.x line (0.44.1 exported no spans)

## 0.44.1 (2026-10-27)

### Bug Fixes

* raise hono floor to 4.12.23 (runtime Context export), closes [copilot-api-issues#14](https://github.com/copilot-api-issues/issues/14)

## 0.44.0 (2026-10-23)

### Features

* Microsoft Foundry provider (API key or Entra ID) with GitHub Copilot fallback
* `--provider foundry`: use your own Microsoft Foundry / Azure OpenAI deployments, signing in with an API key or Entra ID (az login, managed identity, service principal)
* `--fallback copilot`: GitHub Copilot answers when Foundry rate-limits, fails or times out, then traffic moves back to Foundry

### Changes for everyone (Copilot mode too)

* Claude Code on GPT models: a ping every 15 s while the model thinks; an error Claude Code retries if no answer starts within 4 minutes; a stream that goes silent for 5 minutes is cut
* "Context too long" errors from GPT models now read "prompt is too long", so Claude Code compacts instead of failing
* 429s show in the terminal without `--verbose`, and `retry-after` is passed on to the client
* `count_tokens` uses GPT's own tokenizer for GPT models
* Images inside tool results now reach GPT models
* Memory-leak fixes for long-running proxies
