# CDN Filter Runtime — Capabilities and Traps

What a proxy-wasm filter (CDN app) can and cannot do on FastEdge, and the host behaviours that silently differ from generic proxy-wasm or from HTTP apps. **Read this before designing or reviewing a CDN app** — most items here are invisible in local tests and only surface on a deployed app.

Every claim carries its provenance:

| Tag | Meaning |
|---|---|
| `[live]` | Measured against a deployed app on a real CDN resource |
| `[source]` | Read from the FastEdge runtime or SDK source |

Last verified: 2026-08-25 (SDK surface re-checked 2026-09-23; hook stages, cache hits and upstream rewrites 2026-12-09).

---

## Capability boundary — filter vs HTTP app

A filter is a core wasm module linked against the proxy-wasm `env` ABI. It is a different execution world from an HTTP app, not a subset of it. Designs that assume symmetry with the HTTP-app SDK fail at deploy.

| Capability | HTTP app | CDN filter |
|---|---|---|
| KV read | ✅ | ✅ same six operations: `open · get · scan · zrange_by_score · zscan · bf_exists` `[source]` |
| KV write | ❌ (API only — see [storage.md](./storage.md)) | ❌ (API only) |
| Cache (`get/set/delete/exists/incr/expire/purge/purgePrefix`) | ✅ | ✅ host-supported; **SDK support varies — check the SDK reference for your language** |
| Secrets / dictionary | ✅ | ✅ via the SDK's proxy-wasm module |
| Outbound `fetch` | ✅ | proxy-wasm `http_call` only |
| Deferred / background work | JS `waitUntil` only (not a timer) | ❌ none |
| State between requests | ❌ | ❌ — consecutive requests hit different nodes `[live]` |

### Use only the SDK's proxy-wasm modules

HTTP-app host APIs are component-model (WIT) imports. A proxy-wasm host cannot resolve them, so **one reference anywhere in a filter makes the app fail to instantiate — HTTP 530 on every path**, including paths that never reach the call `[live]`. It compiles and links with no warning.

- **Rust:** in a filter import only from `fastedge::proxywasm::*`. Never use a top-level `fastedge::` module (`fastedge::cache`, `fastedge::secret`, …) — each has a `fastedge::proxywasm::` counterpart.
- **Check before deploying** — any `gcore:fastedge/...` import in a filter build means a 530 at runtime:
  ```bash
  wasm-tools print app.wasm | grep -o '(import "[^"]*"' | sort -u
  ```

---

## Reading the request — use properties, not headers

Several headers a proxy-wasm developer would reach for are mangled or absent. **All failures are silent** `[live]`.

| Read via | Result |
|---|---|
| property `request.host` | ✅ clean client-requested host (before any origin host rewrite) on the edge tier; on shield nodes it may carry a `shield_` prefix |
| property `request.x_real_ip` | ✅ true client IP, IPv4 and IPv6 |
| property `request.path` | ⚠️ **includes the query string** — see below |
| property `request.query` | ✅ query without `?`; not set by the host when there is no query (how "not set" surfaces — `None`, empty buffer — depends on the SDK) |
| property `request.asn` / `.country` / `.city` / `.region` / `.continent` | ✅ |
| property `source.address` | ❌ does not exist (Envoy's name) — returns nothing |
| header `host` | ❌ mangled to `<domain>_cache_sharded` |
| headers `:path`, `:authority` | ❌ absent |
| headers `x-real-ip`, `x-forwarded-for`, `cookie`, `user-agent` | ✅ intact (`cookie` is visible even with `ignore_cookie: true`) |

### `request.path` includes the query string

```
GET /x?a=1&b=2
request.path  = "/x?a=1&b=2"
request.query = "a=1&b=2"
```

Prefix checks are unaffected; **equality checks silently fail on any request with a query** — auth callbacks are exactly where equality checks live. Split on `?` first. Corollary: because it is path+query, `request.path` works directly as a relative `Location` for a same-origin redirect, which avoids the mangled `host` header.

---

## Security — gating filters

### The CDN does not normalise the path before the filter runs

`[live]` Traversal and separator sequences arrive verbatim:

```bash
curl --path-as-is ".../app/x/../test"  # request.path = "/app/x/../test"
curl --path-as-is ".../app//test"      # request.path = "/app//test"
```

A filter that bypasses auth on a prefix (`/auth/`, `/public/`) will wave through `/auth/../admin`, which the origin may normalise back to `/admin`. **That is an authentication bypass**, and it is the natural way to write the code.

Reject suspicious sequences before any prefix bypass, and **fail closed** — fall through to the auth check. Never normalise the path yourself and proceed; you will not match the origin's rules.

```rust
fn has_suspicious_sequence(path: &str) -> bool {
    if path.contains("..") || path.contains("//") || path.contains('\\') { return true; }
    let lower = path.to_ascii_lowercase();
    lower.contains("%2e") || lower.contains("%2f")
        || lower.contains("%5c") || lower.contains("%25")   // %25 catches double-encoding
}
```

### Only the before-cache hook sees cache hits

See [Hook stages and the cache](#hook-stages-and-the-cache). To gate every request at the edge, including cache hits, enable `onRequestHeaders` **before cache** with `execute_on_edge: true` for every protected path, including paths with [rule overrides](./cdn-integration.md#path-scoped-overrides-via-cdn-rulesets). Do not rely on a shield-only gate or the after-cache hook to protect edge cache hits.

---

## Hook stages and the cache

`onRequestHeaders` can be attached at two stages ([cdn-integration.md](./cdn-integration.md)): **before cache** (`on_request_headers`, runs in nginx) and **after cache** (`on_request_headers_after_cache`, runs in core-proxy). `onRequestBody`, `onResponseHeaders` and `onResponseBody` run in core-proxy.

`[live, edge tier only]`

| Hook | Cache hit | Cache miss |
|---|---|---|
| `onRequestHeaders` before cache | ✅ runs | ✅ runs |
| `onRequestHeaders` after cache, `onRequestBody`, `onResponseHeaders`, `onResponseBody` | ❌ not run | Can run if the request reaches core-proxy and the corresponding event occurs; body hooks require a body |

- **Cost:** the before-cache hook pays for whatever it does (KV reads, cache ops) on every request, hits included.
- **Response hooks run only on a cache miss, not on every request** (`onResponseBody` may still run several times for one response, once per body chunk). Headers that `onResponseHeaders` adds on the miss are stored with the response and served on every hit. Per-request response logic only works on responses the CDN does not cache.
- A `no-store` response from a filter is not cached. Varying the cache key on a session cookie fragments the cache per visitor.
- **Both stages on:** the before-cache hook runs first. The after-cache hook runs only on a cache miss that reaches core-proxy. Custom properties do not pass from one stage to the other.
- **Custom properties** (`set_property` on a non-built-in path) set in the after-cache `onRequestHeaders` reach the later hooks of the same request. Set in the **before-cache** `onRequestHeaders`, they do not. Carry data from before cache to the later hooks in a request header instead, **added** (proxy-wasm `add`): before cache, a `set`/`replace` of a header the client did not send does not add it. The origin receives that header too.

Only `execute_on_edge` was measured; the shield tier is unverified.

### Rewriting the upstream: `request.url` and `request.host`

`[live]` Where a write happens decides what runs afterwards:

| Write in `onRequestHeaders` | Before cache | After cache |
|---|---|---|
| `request.path`, `request.query` | Origin gets the new path; on a miss, the later hooks run | Origin gets the new path; the later hooks run |
| `request.url` with a host, or `request.host` | **Request goes straight to the new address.** core-proxy and the shield are skipped, and so is every later hook: the after-cache `onRequestHeaders`, `onRequestBody`, `onResponseHeaders`, `onResponseBody` | Request goes to the new address; the later hooks run |
| `Host` header the new address receives | The client's | The resource's host header setting |
| `request.host` without a scheme | Sent over `http` | Sent over `https` |
| `request.url` without a host (`/new?x=1`) | Ignored: origin gets the original URL | Not measured |
| `request.url` or `request.host` whose host does not resolve or resolves to a private address | Ignored: request goes to the configured origin and the later hooks run | Not measured |
| `request.path` or `request.query` written as well as `request.url`/`request.host` | Applied to the new address | Not measured |
| Response headers added in the same `onRequestHeaders` | Still reach the client | Not measured |

A before-cache upstream rewrite skips all later hooks for that request, so do not rely on their headers, body changes, or logs. If the rewrite only needs to run on cache misses, do it in `onRequestHeaders` after cache to keep the later hooks. On a cache hit, the cached response is served without running the rewrite.

In the later hooks after an after-cache reroute, `request.path` and `request.query` read the rewritten values; `request.host` still reads the client's host.

---

## Synthetic responses

`[live]` A filter can serve a complete response via `send_http_response`: any status, arbitrary headers, multiple `Set-Cookie` headers on one response, and bodies up to at least 1 MB without truncation. Single-app designs (challenge pages, interstitials, error pages) do not need a second HTTP app.

---

## What local testing cannot prove

`@gcoredev/fastedge-test` runs proxy-wasm filters locally to check **flow logic** such as routing, header manipulation and gate decisions. Local resource tests can also model before-cache behaviour such as discarding custom properties set in `onRequestHeaders` or skipping later hooks after a direct upstream rewrite. The local runner has no CDN cache or separate after-cache stage. Verify cache hits, the after-cache stage and any other host-dependent behaviour your app relies on against a deployed CDN resource.

---

## See Also

- [storage.md](./storage.md) — KV and Cache semantics, limits, measured performance
- [cdn-integration.md](./cdn-integration.md) — attaching filters to CDN resources
- [error-codes.md](./error-codes.md) — 530 diagnosis
