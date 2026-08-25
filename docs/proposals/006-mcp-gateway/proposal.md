# MCP (Model Context Protocol) Gateway Implementation

## Introduction

[Model Context Protocol] is an open-source standard for connecting AI applications to external systems.
Recently, it has gained significant traction, and implementations of MCP servers are now available across the industry.

Since Envoy AI Gateway aims to be a universal gateway for any AI use case, it is essential to support MCP as a first-class citizen.
This streamlines communication between MCP clients (agents) and MCP servers, which we refer to as the **MCP Gateway**.

This proposal outlines the implementation of the MCP Gateway, specifically how it can be integrated into the existing Envoy AI Gateway architecture.

## Goals

- Leverage the strength of Envoy Proxy / Envoy Gateway as the underlying proxy layer.
- Do not affect the existing functionality of Envoy AI Gateway, notably the `AIGatewayRoutes`.
- Do not add unnecessary complexity to the overall architecture of Envoy AI Gateway (e.g., avoid introducing another standalone component).
- Ensure `aigw run` standalone mode works out of the box as an MCP Gateway, just like the existing LLM Gateway.
- Enable faster iteration by avoiding re-inventing the wheel and decoupling from Envoy core internals as much as possible.
  - The MCP ecosystem evolves _extremely_ rapidly, so we need the ability to iterate quickly without being blocked by Envoy’s release cycle when changes are required.
- The MCP Gateway should provide the following:
  - Support for [Streamable HTTP Transport]. The deprecated SSE transport as well as stdio are out of scope.
  - From the client’s perspective, it should behave like a standard MCP server.
  - The ability to proxy multiple backend MCP servers as a single MCP server.
  - Authentication and Authorization primitives to protect the gateway and MCP method calls.
  - A flexible API that can be cleanly extended to support new use cases as adoption grows.
  - Basic load balancing and other rich Envoy features (e.g., Rate Limiting, Circuit Breaking).
  - Built-in observability (metrics and tracing).
  - Coverage for all JSON-RPC methods defined in the MCP spec, not limited to "Tool Call" but including "Notifications", etc.

From this point, we focus only on the Streamable HTTP transport.

## Quick Overview of MCP Protocol

- MCP is built on top of [JSON-RPC] 2.0 with streaming support via SSE (server-sent events), allowing multiple JSON-RPC messages in a single HTTP response.
- MCP is stateful: a "session" is created before making tool calls, and a `session-id` header is required in every subsequent request.
- From a network gateway/proxy perspective, JSON-RPC methods fall into two categories: "Tool Call" and "Notifications."
  Tool calls are the main way for AI agents to interact with the outside world.
- Multiple streams can be created within a single session. Typically, one (logical) thread polls notifications by making GET requests that receive a long-lived SSE response, while another thread makes POST requests to call tools.

## Challenges

- **Session Management**: We need to dynamically route tool calls to different backend MCP upstreams, so proper session state management is required.
  Since notifications exist, clients must be able to resume notification streams using the `Last-Event-ID` header.
- **Notification Handling**: The GET request for notifications creates a long-lived SSE stream (no content-length). To support "aggregation," the proxy must merge multiple SSE streams from different MCP servers into a single SSE stream for clients. This can be done by either:
  - Terminating the client SSE stream, opening multiple SSE streams to MCP servers, and merging the results into one stream for the client.
  - Ignoring upstream notifications and generating notifications directly by maintaining local state.

## Implementation

The diagram below shows the request flow, compared with usual AIGW LLM requests:

![MCP Gateway Architecture](arch.svg)

- The key component is the **MCP Proxy**. It runs inside the AIGW sidecar process, making its architecture identical to the normal AIGW model. This minimizes changes needed in the AIGW control plane as well as reduces the maintenance cost.
- The MCP Proxy is accessed via an Envoy cluster ("MCP cluster" in the diagram) that listens on a Unix Domain Socket (UDS), routing all MCP requests.
- The **MCP listener** listens on a local port, allowing the MCP Proxy to reach any MCP backend without needing detailed knowledge of it.
  - This is the routing component that sends actual requests to backends, fully leveraging Envoy’s load balancing, connection handling, fallback, rate limiting, etc.
  - This component is optional in theory. MCP Proxy could directly talk to MCP servers, but that would require re-implementing networking features in Go.
  - This design lets us fully leverage Envoy’s strength as a proxy and focus only on MCP-specific logic.

> [!Note]
> Although MCP Proxy is a Go HTTP server, requests are accepted from Envoy locally and sent to another local Envoy port. Both inbound and outbound traffic is proxied by Envoy, allowing us to leverage its battle-tested networking stack. The current implementation also uses Envoy Gateway’s TLS configuration, letting us focus solely on MCP Proxy logic.

See [Technical Gap between Envoy’s Extension vs the Protocol](#technical-gap-between-envoys-extension-vs-the-protocol) for why we chose MCP Proxy over Envoy’s native extension mechanism.

### Session Handling

Sessions are initialized by sending an "initialize" request to each **matching** upstream MCP server.
All session IDs are encoded into a single (ASCII) session ID, which is then encrypted to avoid leaking details.
This header-encoded representation is the default session mode. See [Optional External Session State](#optional-external-session-state) for the explicitly enabled alternative.

### Optional External Session State

Header-encoded session state keeps the current deployment model simple: any MCP Proxy replica can decrypt the session ID and reconstruct the upstream state without a shared datastore. It remains the default and requires no external dependency. An external state mode is an opt-in for deployments that need an opaque client-visible identifier, shared lifecycle control, or a session representation that does not grow with the number of selected upstream backends.

The MCP Proxy owns this extension point in `internal/mcpproxy`. The controller continues to translate user configuration and Envoy continues to own networking, routing, and rate limiting; neither the controller nor the external rate-limit service should become an MCP session datastore. This places session validation, upstream session fan-out, and notification resumption beside the code that already implements those MCP semantics.

When external mode is enabled, the proxy reserves an opaque, cryptographically random session ID with at least 128 bits of entropy **before** it fans out `initialize` requests. The identifier conveys no route, backend, tenant, or authentication information. The record begins in `pending` state with a short reservation TTL and is stored under a namespace isolated by configured gateway scope and tenant or namespace. While it is pending, no request may load or use it. After at least one upstream initialization succeeds, the proxy atomically writes only the successfully initialized backend entries and changes the record to `active`, then returns the ID to the client. The client receives the normal aggregated initialize response built only from that successful subset; failed backend names, identifiers, and error details are not exposed. The active record routes only to that immutable initialized subset and never retries or lazily adds a failed backend during the session. If no upstream initialization succeeds, or activation cannot be committed, the proxy does not return the ID and performs best-effort deletion of each successfully initialized upstream session before removing the pending record. This reservation-before-fan-out ordering is required for external mode's fail-closed guarantee.

An active record contains only the state needed to route an MCP session:

- the MCP route identity and a canonical authenticated principal binding;
- each selected backend's name, upstream session ID, and negotiated capabilities;
- a schema version, a record revision, lifecycle state, creation and expiry metadata, and any state needed to validate the record.

Credentials, bearer tokens, cookies, forwarded request headers, and upstream event cursors observed by a proxy are not stored. The proxy derives forwarded headers from every incoming request using the route configuration, as it does for header-encoded sessions. The principal binding is recomputed from the authenticated request on every use and must match the record before the proxy uses an upstream session ID. A canonical principal includes the token issuer, tenant or namespace/policy context, and subject; all components use their authentication-provider canonical forms. External mode rejects an initialization or subsequent session request without this complete principal. It intentionally does not create anonymous bearer sessions.

The authenticated frontend, not the MCP Proxy, produces that principal. After authenticating the request, the frontend strips any client-supplied identity-assertion fields and supplies one immutable `AuthenticatedPrincipal` assertion to the proxy over the trusted local Envoy-to-proxy hop. The handoff must be non-forgeable to clients (for example, trusted listener metadata protected by the local workload boundary) and bound to the authenticated request; it is not an ordinary HTTP header accepted from a caller. The authentication integration canonicalizes issuer, tenant or policy context, and subject before it creates the assertion. The proxy consumes that assertion for initialization, GET, POST, and DELETE; it must not derive durable identity from an unverified JWT claim. A missing assertion, an empty required component, conflicting values, or an assertion from an untrusted hop fails closed before record creation, loading, or upstream dispatch.

#### Reconnection and cursor acknowledgement

The proxy must not use an event merely observed from an upstream, or even written to an HTTP response, as a durable reconnect checkpoint: neither proves the client received it. Instead, every downstream SSE event carries a cryptographically protected, versioned resume token containing the session ID and that event's complete per-backend upstream cursor snapshot. The token is immutable once emitted. In external mode, only a subsequent GET may treat `Last-Event-ID` as that acknowledgement; POST and DELETE ignore the header and must never parse, decrypt, persist, or forward it. After validating a GET token for the active session and principal, the proxy decrypts it and supplies its cursor snapshot to the corresponding upstream streams. A missing token begins a fresh stream. Concurrent streams therefore use their own acknowledged tokens and cannot overwrite one another's progress. The store has no mutable "latest cursor" field and does not compare arbitrary upstream event-ID strings, which are backend-defined and need not be ordered.

Resume-token input is bounded before decryption or parsing. External-mode configuration defines positive limits for encoded token bytes, decoded plaintext bytes, number of backend cursor entries, each backend identifier, and each cursor; each configured value is capped by a feature-wide hard maximum. The proxy rejects a token exceeding an encoded limit before cryptographic work, then authenticates and decrypts it into a size-limited buffer before decoding its version, session ID, principal binding, backend count, and individual lengths. Duplicate backends, unknown backends, empty required fields, malformed encodings, and tokens whose decoded components exceed their limits are rejected before upstream dispatch. The proxy also refuses to emit a token that would exceed those limits, ending the affected stream before writing that event.

The event path is consequently fail-safe without claiming an impossible delivery acknowledgement. The proxy validates the resume token before dispatching upstream GET requests. If it cannot create or validate the token before an event is written, it terminates that stream without writing the event; the client can reconnect with its prior token. Once an event is written, a connection failure is indistinguishable from a client that received it, so the proxy persists nothing and relies on the client to reconnect with the last token it actually received. Reusing an older valid token may replay events; clients must tolerate replay according to MCP's normal SSE reconnection model, but the gateway must never skip an event solely because another replica observed it.

The first implementation should depend on a vendor-neutral session-store contract rather than a datastore client. The contract needs atomic create-pending, acquire-and-renew a revision-bound dispatch lease, compare-and-transition lifecycle operations, revoke-and-drain leases, expire-and-claim cleanup, and expiry-aware reads. Acquiring a lease verifies that the record is active, its route and principal bindings match, and its revision is current; it returns an opaque lease fence bound to that revision. Every upstream dispatch and reconnect verifies its fence, and long-lived GET streams remain registered to it. Each mutation carries the record revision and must fail on a state or revision mismatch; a caller reloads and retries only when the requested operation remains valid. The contract distinguishes absent, expired, pending, closing/closed, invalid-schema, conflict, and temporary-store-unavailable results. A Redis-compatible backend such as Valkey is the first backend to evaluate after maintainers approve this contract; this proposal does not add a Valkey dependency or select a client library.

#### Lifecycle, deletion, and TTL

The record state machine is `pending → active → closing → closed`. Only `active` records can acquire or renew a dispatch lease and use it to dispatch upstream traffic. A client `DELETE` atomically performs a revision-checked `active → closing` transition, increments the revision, revokes every lease for the prior revision, and installs a short tombstone TTL. Revocation cancels registered long-lived GET streams, prevents their reconnects and further event reads, and prevents an admitted but not yet dispatched request from dispatching when it rechecks its fence. The deleting replica waits for revoked lease holders to drain before best-effort upstream cleanup; after cleanup it atomically changes `closing → closed`. The tombstone remains until its TTL expires even when cleanup or the final transition fails. If a lease reaches its expiry or cannot be renewed, its holder stops dispatching and drains.

An active-record TTL is an expiry deadline, not a store operation that deletes the active record. Each replica's lifecycle reaper periodically scans an expiry index, and an acquire or renew operation also invokes `expire-and-claim-cleanup` when it observes a deadline in the past. That operation atomically checks the active revision and deadline, transitions the record to `closing`, increments the revision, revokes all prior leases, and grants exactly one short-lived cleanup-owner lease while retaining the sensitive upstream entries under the closing tombstone. The owner waits for revoked holders to drain, performs best-effort upstream cleanup, and changes the record to `closed`. If it crashes or its ownership lease expires, another reaper may atomically claim the still-closing tombstone and continue cleanup; no claimant may revive or dispatch the session. Only after cleanup completes or the tombstone-retention policy ends may the store delete the record. TTL expiry therefore has the same client-visible result as `closed` and never restores the record. Every replica rejects `pending`, `closing`, and `closed` records, and no state transition or TTL-refresh operation can revive them.

#### Record format and rolling compatibility

The record is a deterministic, bounded binary envelope owned by `internal/mcpproxy`: a fixed format version, canonical field encoding, explicit lengths, and a maximum total record size and per-field size. Decoders reject malformed, oversized, or duplicate required fields; unknown optional fields are ignored only when the envelope version declares them forward-compatible. Unknown required fields or unsupported versions fail closed. A writer may emit a new version only after all serving replicas can read it. During a rolling upgrade, new code must continue reading and writing the prior compatible version (or perform an explicit, revision-checked migration); it must never overwrite an unreadable record. The proposal's implementation tests must exercise old-reader/new-writer and new-reader/old-writer overlap.

#### Datastore security boundary

Upstream session IDs and the complete session record are sensitive, bearer-equivalent gateway-to-backend state. A production backend must use mutually authenticated, encrypted transport; datastore ACLs restricted to the gateway identity and this record namespace; integrity protection for records; encrypted, access-controlled backups and restores; audit logging; and a rotation and revocation process. Where the datastore does not provide authenticated encryption at rest with keys unavailable to datastore operators, the proxy must apply envelope encryption and integrity protection using keys managed outside the datastore (for example, a KMS). Key identifiers, rotation compatibility, and failure behavior are part of the backend configuration contract. Session IDs, principals, plaintext records, and encryption keys must not appear in logs, traces, metrics, or backup diagnostics.

External sessions are independent of header sessions. Enabling the mode affects newly initialized sessions only; existing encrypted header sessions remain valid and continue through the current path until clients close them or they naturally stop using them. The proxy does not silently convert a header session into an external record, because doing so would introduce persistence and identity-binding behavior without the client's explicit session creation in the selected mode. Operators can migrate by enabling external mode for a controlled route or deployment and allowing clients to establish new sessions.

The active-record TTL begins at activation. Before every external-session operation, the proxy validates the record and atomically acquires or renews its dispatch lease; if that admission step fails, it does not forward the request upstream. A lease holder rechecks its fence immediately before every upstream dispatch or reconnect and stops when the fence is revoked or expires. No record mutation is required after upstream dispatch, so an already-dispatched event or request never creates an uncertain cursor or state-transition outcome. External-mode sessions otherwise fail closed: if the store cannot be reached, the record is absent or expired, its schema version is unsupported, its lifecycle state is not active, or its route or principal binding does not validate, the proxy must not forward the request to any upstream. Header-encoded sessions are unaffected by a store outage because they do not use the store.

External mode returns only stable, client-safe errors and never includes session IDs, resume tokens, principals, upstream identifiers, store error text, or upstream response bodies. A malformed, oversized, or unauthenticated session or resume token returns `400 Bad Request` and is not retryable. A valid token whose route or principal binding fails returns `403 Forbidden` and is not retryable. An absent, expired, pending, closing, or closed session returns `404 Not Found`; clients must establish a new session rather than retry the old ID. An unsupported record schema returns `409 Conflict` and requires a new compatible session. A revision or lease conflict returns `409 Conflict` and may be retried only when the operation is idempotent and the client has not received a result. A temporary store outage returns `503 Service Unavailable` with bounded retry guidance (such as `Retry-After`) and is retryable. Internal logs, traces, metrics, and diagnostics may record an approved low-cardinality outcome code, route, and backend count, but use the same redaction rules as client responses.

The implementation must be safe with multiple MCP Proxy replicas. Every replica uses the same store namespace and independently validates route and principal bindings before dispatching. Lifecycle transitions are revision-checked, dispatch leases are revision-fenced and drained, and reconnect tokens are client-acknowledged and stream-specific. Metrics should cover mode selection, record create/load/transition and lease outcomes, validation failures, TTL expiry, cleanup-owner recovery, transition conflicts, store latency, and store-unavailable failures; traces should identify the route and backend count using approved low-cardinality attributes. Logs must redact opaque IDs, upstream session IDs, resume tokens, principals, cookies, forwarded headers, datastore errors, and upstream response bodies. Required e2e coverage includes partial initialization, proving that only successful backends are stored, routed, and reflected in the aggregate response; an event lost between proxy receipt and client delivery; concurrent streams and replicas; a DELETE or expiry racing an admitted request and a long-lived GET, proving it cannot dispatch/reconnect after revocation and is drained before cleanup; expiry detected both by an operation and by the lifecycle reaper, including cleanup-owner crash recovery; pending-activation failure cleanup; store outages at every lifecycle transition; a trusted principal assertion for initialize, GET, POST, and DELETE plus missing, ambiguous, and untrusted assertions; GET-only `Last-Event-ID` handling proving POST and DELETE cannot affect a later notification GET; malformed, oversized, duplicate, and unknown-backend resume tokens and oversized upstream event IDs; principal/issuer/tenant mismatches; anonymous requests; stable error/retry mapping; redaction from client responses, logs, traces, metrics, and backup diagnostics; and mixed-version record reads and writes.

### Notification & Reconnection Handling

Notifications are delivered via long-lived SSE streams in response to GET requests, or inline with POST responses.
The MCP Proxy terminates the client SSE stream, opens multiple SSE streams to matching MCP servers, and merges messages into a single stream for the client.

During merging, the MCP Proxy constructs unified Event IDs so reconnections using `Last-Event-ID` can properly resume across all upstream servers.

### Server-to-Client Requests

MCP includes a small set of JSON-RPC requests sent from the server to the client (e.g., `elicitation/create`).
These arrive via the notification stream, and the client must respond.

To ensure responses are routed to the correct upstream MCP server, the MCP Proxy encodes server information into the JSON-RPC `ID` field.
This allows any MCP Proxy instance—not just the original one—to correctly forward responses.

### Distributed Tracing

The MCP Proxy supports distributed tracing by propagating trace context from incoming requests.
W3C Trace Propagation is done via [the \_meta field](https://modelcontextprotocol.io/specification/2025-06-18/basic#general-fields)
on the JSON-RPC messages.

Several agent SDKs such as the [C#](https://github.com/modelcontextprotocol/csharp-sdk/tree/main/src/ModelContextProtocol.Core),
[Typescript](https://github.com/modelcontextprotocol/typescript-sdk) or
[OpenInference Python MCP](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-mcp), already propagate the trace context in the
`_meta` field, so using that field will make the implementation compatible with existing exosystem. The tracing metadata
looks like:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "weather_tool",
    "arguments": {...},
    "_meta": {
      "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01",
      "tracestate": "congo=t61rcWkgMzE",
      "progressToken": "abc123"  // MCP-defined field
    }
  }
}
```

## Technical Gap between Envoy’s Extension vs the Protocol

It is natural to consider Envoy’s native extension mechanisms (e.g., ExtProc, already used in this project).
However, limitations exist:

- Currently, ExtProc and other extension mechanisms cannot reply with **streaming responses** locally from the filter.
  - This is necessary to terminate client SSE streams and manage them properly.
  - Without this, clients reconnect with exponential backoff, which is undesirable.
  - A possible workaround is replying locally with a dummy response, then using [StreamEncoderFilterCallbacks->addEncodedData] with `streaming_filter=true`. However, this is only available in C++ filters in Envoy’s stable releases.
  - Or, writing a terminal HTTP filter in C++ that constructs all responses locally, by using AsyncClient rather than relying on Envoy's normal HTTP router.
- Currently, ExtProc and most other mechanisms (except native C++ filters) cannot make **streaming callouts** to arbitrary upstream clusters.
  - This is required to aggregate long-lived notification streams from multiple MCP servers.
  - Existing callout mechanisms in DynamicModules/Wasm/Lua are performed in a buffered manner, which is unsuitable for long-lived streams.
  - Technically, ExtProc/DynamicModules could call MCP servers directly, but this bypasses Envoy features like load balancing and rate limiting.
  - This limitation stems from the lack of support for [AsyncClient->startRequest] in extension APIs.
  - This also necessitates the "MCP listener" so the MCP Proxy can reach arbitrary upstreams.

In short, native C++ extensions would require hacky workarounds in addition to higher maintenance costs, while other mechanisms depend on upstream Envoy changes before becoming feasible.

## Future Work & Notes

- The header-encoded default remains appropriate when the number of matching backends is small. For example, Goose recommends limiting tools to 25: [block/goose#2927]. Optional external state is intended for deployments that need its explicit lifecycle and scaling properties, not as a required replacement.
- Switching from the MCP Proxy approach to a normal Envoy filter extension could be considered later.
  - Native C++ extensions are out of scope due to complexity, maintenance burden, and difficulty attracting contributors. This leaves ExtProc/DynamicModules/Wasm/Lua as future options.
  - Each requires non-trivial upstream Envoy changes to be feasible.
    - For example, to make dynamic modules feasible, [envoyproxy/envoy#41181] as well as [AsyncClient->startRequest] API support are needed.
  - We must also consider trade-offs: while native filters **may** provide small performance gains, they could slow iteration speed.
  - Fortunately, the current implementation is straightforward enough to be ported if needed.
    Our full coverage of MCP JSON-RPC methods in e2e tests gives confidence in a smooth transition.

[Model Context Protocol]: https://modelcontextprotocol.io/docs/getting-started/intro
[Streamable HTTP Transport]: https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http
[JSON-RPC]: https://www.jsonrpc.org/specification
[AsyncClient->startRequest]: https://github.com/envoyproxy/envoy/blob/437946fcbdb4861e09d4d64df83d194b5afe3c57/envoy/http/async_client.h#L494
[StreamEncoderFilterCallbacks->addEncodedData]: https://github.com/envoyproxy/envoy/blob/437946fcbdb4861e09d4d64df83d194b5afe3c57/envoy/http/filter.h#L1038
[envoyproxy/envoy#41087]: https://github.com/envoyproxy/envoy/pull/41087
[block/goose#2927]: https://github.com/block/goose/issues/2927
[envoyproxy/envoy#41181]: https://github.com/envoyproxy/envoy/issues/41181
