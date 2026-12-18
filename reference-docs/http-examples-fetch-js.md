<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-18
-->

## fetch — Outbound HTTP Requests

### Overview

FastEdge JS supports outbound HTTP requests via the standard `fetch(url, options)` API. The runtime exposes a subset of the browser Fetch API sufficient for downstream service calls.

---

### API Signature

```js
fetch(url: string, options?: RequestInit): Promise<Response>
```

**Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | `string` | Yes | Absolute URL of the downstream resource |
| `options` | `RequestInit` | No | Standard fetch init object (method, headers, body, etc.) |

**Returns**: `Promise<Response>`.

---

### Usage Pattern

**Simple GET request**

```js
async function app(event) {
  return await fetch('http://jsonplaceholder.typicode.com/users');
}

addEventListener('fetch', (event) => {
  event.respondWith(app(event));
});
```

- `fetch()` result can be returned directly from the handler — the runtime forwards the downstream response to the client.
- `event.respondWith()` accepts a `Promise<Response>`.

---

### Dependencies

| Package | Version |
|---------|---------|
| `@gcoredev/fastedge-sdk-js` | `^2.8.0` |

**Build command**: `fastedge-build src/index.js dist/outbound-fetch.wasm`

**Module format**: ESM (`"type": "module"` in `package.json`).

---

### Constraints

- `fetch()` is available globally within the handler scope — no explicit import required.
- Module format: ESM (`"type": "module"` in `package.json`).
