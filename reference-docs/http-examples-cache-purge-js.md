Now I have the pattern and structure needed. Here is the reference document:

<!--
  auto-updated: true
  sources:
    - id: fastedge-sdk-js
      ref: v2.8.0
      commit: 38cf3adab5a618a9ec2bb65eff9021969f24c45f
      updated: 2026-12-18
-->

# FastEdge Cache Purge — JavaScript Examples

**Module**: `fastedge::cache`
**Import**: `import { Cache } from 'fastedge::cache';`
**SDK**: `@gcoredev/fastedge-sdk-js` `^2.8.0`
**App type**: HTTP
**Language**: JavaScript / TypeScript

---

## Overview

`Cache.purge` and `Cache.purgePrefix` perform bulk invalidation of cache keys without requiring knowledge of individual key names. Use them to invalidate entire namespaces or all keys owned by an application in a single call. Both operations return the count of keys deleted, which is useful for monitoring and audit logging.

---

## API Reference

### `Cache.purgePrefix(prefix)`

```ts
Cache.purgePrefix(prefix: string): Promise<number>
```

Deletes all cache keys owned by this application that begin with `prefix`. Resolves with the count of keys deleted.

**Parameters**:
- `prefix` — string prefix to match against; all matching keys are deleted

**Returns**: `Promise<number>` — the number of keys deleted

**Scope**: Only keys belonging to the calling application are affected. Keys owned by other applications cannot be reached.

---

### `Cache.purge()`

```ts
Cache.purge(): Promise<number>
```

Deletes every cache key owned by this application and tears down the application's key index entirely. Resolves with the count of keys deleted.

**Parameters**: none

**Returns**: `Promise<number>` — the number of keys deleted

**Scope**: Only keys belonging to the calling application are affected.

---

## Patterns

### Pattern 1 — Three-Step Purge Sequence (seed → purge-prefix → purge)

Demonstrates namespace-based invalidation followed by a full wipe.

```js
import { Cache } from 'fastedge::cache';

const SEED_ENTRIES = [
  { key: 'user:1', value: 'Alice' },
  { key: 'user:2', value: 'Bob' },
  { key: 'user:3', value: 'Carol' },
  { key: 'product:1', value: 'Widget' },
  { key: 'product:2', value: 'Gadget' },
];

const SEED_TTL = 300; // 5 minutes

async function eventHandler(event) {
  try {
    const url = new URL(event.request.url);
    const action = url.searchParams.get('action');

    switch (action) {
      case 'seed': {
        // Populate keys across two namespaces (user: and product:)
        await Promise.all(
          SEED_ENTRIES.map(({ key, value }) =>
            Cache.set(key, value, { ttl: SEED_TTL }),
          ),
        );
        return Response.json({ action, seeded: SEED_ENTRIES.length });
        // → { "action": "seed", "seeded": 5 }
      }

      case 'purge-prefix': {
        // Remove only keys that begin with the given prefix
        const prefix = url.searchParams.get('prefix') ?? '';
        const purged = await Cache.purgePrefix(prefix);
        return Response.json({ action, prefix, purged });
        // GET /?action=purge-prefix&prefix=user:
        // → { "action": "purge-prefix", "prefix": "user:", "purged": 3 }
      }

      case 'purge': {
        // Wipe all remaining keys owned by this application
        const purged = await Cache.purge();
        return Response.json({ action, purged });
        // → { "action": "purge", "purged": 2 }
      }

      default:
        throw new Error(
          `Unknown action: "${action}". Use one of: seed, purge-prefix, purge.`,
        );
    }
  } catch (error) {
    return Response.json({ error: error.message }, { status: 500 });
  }
}

addEventListener('fetch', (event) => {
  event.respondWith(eventHandler(event));
});
```

---

### Pattern 2 — Namespace Invalidation After Content Change

Invalidate all entries under a namespace prefix when underlying data changes (e.g., a product catalog update).

```js
import { Cache } from 'fastedge::cache';

async function handleCatalogUpdate(event) {
  try {
    // Invalidate all cached product entries after a catalog update
    const purged = await Cache.purgePrefix('product:');
    return Response.json({ invalidated: purged, namespace: 'product:' });
  } catch (error) {
    return Response.json({ error: error.message }, { status: 500 });
  }
}
```

---

### Pattern 3 — Full Cache Wipe on Deploy or Config Change

Clear the application's entire cache when deploying a new version or applying a breaking configuration change.

```js
import { Cache } from 'fastedge::cache';

async function handleDeploy(event) {
  try {
    const purged = await Cache.purge();
    return Response.json({ action: 'deploy-cache-cleared', purged });
  } catch (error) {
    return Response.json({ error: error.message }, { status: 500 });
  }
}
```

---

## Gotchas and Constraints

| Constraint | Detail |
|---|---|
| Application scope only | Both `purge` and `purgePrefix` affect only the calling application's keys. They cannot touch another application's cache entries. |
| POP-local consistency | The cache is strongly consistent within a POP but not replicated across data centers. Purging in one POP does not clear cached values in other POPs. |
| Globally replicated storage | For cross-POP key/value storage, use `fastedge::kv` instead of `fastedge::cache`. |
| Count return value | Both operations return the number of keys deleted. Use this for monitoring and audit logging, not to determine success (zero is valid when no keys exist). |
| Bulk vs single-key operations | Use `Cache.purge` / `Cache.purgePrefix` only when multiple keys must be invalidated at once. For known individual keys, use `Cache.delete` (covered in the cache-basic and cache examples). |

---

## Error Handling

Wrap all `Cache.*` call sites in a single `try/catch`:

```js
try {
  const purged = await Cache.purgePrefix('user:');
  return Response.json({ purged });
} catch (error) {
  return Response.json({ error: error.message }, { status: 500 });
}
```

Host-level errors arrive as Promise rejections. The same `try/catch` block handles both synchronous validation errors and async host failures.

---

## Project Configuration

**package.json**:
```json
{
  "name": "fastedge-example-cache-purge",
  "type": "module",
  "scripts": {
    "build": "fastedge-build src/index.js dist/cache-purge.wasm"
  },
  "dependencies": {
    "@gcoredev/fastedge-sdk-js": "^2.8.0"
  }
}
```

---

## See Also

- FastEdge Cache JavaScript Examples (atomic counters, `getOrSet`, rate-limiting patterns)
- FastEdge Cache Basic JavaScript Examples (single-key `set`, `get`, `exists`, `delete` operations)
- fastedge::kv reference (globally replicated key/value storage; use when cross-POP consistency is required)
- platform-overview (POP topology, request lifecycle)
- best-practices (error handling patterns, response construction)
