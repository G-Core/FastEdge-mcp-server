# FastEdge MCP Server - Development settings

End-users should follow [STANDALONE-SETUP.md](./STANDALONE-SETUP.md) — prod image against prod endpoints, only `GCORE_API_KEY` required. This file is for in-house development.

---

## In-house dev: prod schemas against preprod endpoints

The 99% in-house workflow: use the published image (prod schemas baked in) but route API calls at **preprod**. Schemas drift rarely, so prod schemas describing preprod endpoints work most of the time.

`.vscode/mcp.json`:

```json
{
  "servers": {
    "fastedge-assistant": {
      "type": "stdio",
      "command": "bash",
      "args": [
        "-c",
        "docker run --rm -i --pull=always -v ${workspaceFolder}:/workspace -e WORKSPACE_ROOT=/workspace -e \"GCORE_API_KEY=$GCORE_API_KEY\" -e \"GCORE_API_BASE=$GCORE_API_BASE\" -e \"BATCH_MAX_CALLS=$BATCH_MAX_CALLS\" ghcr.io/g-core/fastedge-mcp-server:latest"
      ],
      "env": {
        "GCORE_API_KEY": "your_preprod_api_key_here",
        "GCORE_API_BASE": "https://api.preprod.world",
        "BATCH_MAX_CALLS": "5"
      }
    }
  }
}
```

Drop any `env` entry you don't need — unset vars fall through to the server's defaults (`BATCH_MAX_CALLS` → 5, `GCORE_API_BASE` → baked prod URL). The `-e` flags are harmless when the outer var is empty.

### `--pull=always`

Keeps you on the current image (the fastedge-plugin release cycle drives version bumps here). Adds ~1-3s to MCP server startup for the manifest check against ghcr.io.

Offline or slow network? Drop `--pull=always` and manage upgrades manually:

```sh
docker pull ghcr.io/g-core/fastedge-mcp-server:latest
```

**Releases are gated** (`create-release.yaml`):
- The job runs in the `release` GitHub environment, which requires a reviewer and allows only `main` and `v*` tags, so every release waits for an approval, including the one the fastedge-plugin release starts through `sync-and-release.yaml`.
- The GitHub App credentials are environment secrets, not repository secrets: the `release` environment holds them for `create-release.yaml` (only a manual dispatch uses the App token), and the `main-only` environment, which allows only `main`, holds them for `sync-and-release.yaml`.
- It builds the image and runs the token-broker isolation gate (`scripts/tests/test-broker-isolation.sh`) before anything is pushed.
- Actions are pinned by commit SHA (Dependabot keeps them current).
- The base image is pinned by digest in the Dockerfile's `BASE_IMAGE`: update the tag and digest together when you publish a new base. Use the multi-arch **index** digest (`docker buildx imagetools inspect ghcr.io/g-core/fastedge-mcp-server-base:<tag>`), because releases build amd64 and arm64.
- The base image (`ghcr.io/g-core/fastedge-mcp-server-base`) is public and holds the shared build tools (Rust via rustup, the wasm targets, WASI SDK, Node, pnpm); other FastEdge repos build in it too, pinned by digest. Publish a new one with **Build and Publish Base Docker Image** from `main`, with a new version: each version is published once and never moves, and there is no `latest` tag. The run summary shows the digest to pin.

**Pre-release tags don't move `latest`.** Any `v*` tag publishes to public ghcr. A plain `vX.Y.Z` tag also moves `latest`, which every plugin user pulls. A pre-release tag `vX.Y.Z-N` publishes only `:X.Y.Z-N` (`.github/build-push-docker/action.yaml`). Public is still public, though: keep unreleased work in a private registry.

### Environment Variables

| Variable                | Required | Default                                      | Purpose                                                                                                                              |
| ----------------------- | -------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `GCORE_API_KEY`         | No       | —                                            | API authentication (legacy `FASTEDGE_API_KEY` also accepted). Without it, the container runs in session mode: portal login plus the token broker (see STANDALONE-SETUP.md). |
| `GCORE_API_BASE`        | No       | Baked at build time (prod: `api.gcore.com`)  | Runtime override for the Gcore API base URL. In-house devs set this to `https://api.preprod.world` to hit preprod with prod schemas. Must be an allowlisted origin (`ALLOWED_API_ORIGINS` in `src/api-client.ts`), otherwise the server exits at startup. |
| `FASTEDGE_SESSION`      | No       | unset                                        | `ephemeral`: every sign-in is sealed to the broker's in-memory key ("don't keep", forced; the page shows no choice); one approval per server start, 4 h / 8 h at most. Unset: users choose per sign-in on the Approve page. Any other value, or `ephemeral` together with an API key, stops the container (exit 2). See STANDALONE-SETUP.md → Ephemeral sessions. |
| `BATCH_MAX_CALLS`       | No       | `5`                                          | Max calls per `batch_execute` invocation. Bump for batches that exceed 5 steps (total runtime still capped at 3 min).                |
| `WORKSPACE_ROOT`        | No       | `/workspace` (Docker) / cwd (local)          | Where the server looks for user files for build/upload operations. Usually left at the Docker default.                               |

## Building and running locally

```sh
pnpm install
pnpm run build
./build-local.sh
```

## Schemas

API schemas are committed to `src/generated/` and regenerated against prod on each plugin release. To regenerate manually:

```sh
pnpm run generate:schemas:prod
```

`generate:schemas:prod` defaults to `SPEC_BASE_URL=https://api.gcore.com`; you can still override it (e.g. `SPEC_BASE_URL=https://… pnpm run generate:schemas:prod`) if you need a different source.

### Rebuild with preprod schemas (in-house only — edge case)

Only needed if you're actively testing an endpoint whose preprod/prod schema has diverged. For the 99% case, use `GCORE_API_BASE=https://api.preprod.world` above and keep the published image.

```sh
pnpm run build:preprod      # = generate:schemas:preprod + build:server
./build-local.sh            # builds fastedge-mcp-server:local
# point your .vscode/mcp.json image ref at fastedge-mcp-server:local
```

## Tests

```sh
pnpm run test           # every node:test suite + test:reference-index
pnpm run test:api       # node:test suite (API handlers, timeouts, batch budget)
pnpm run test:session-auth   # session cache, login callback, connect codes
pnpm run test:broker         # token broker: frames, request policy, client/broker pair
```

### Token broker container gate (needs Docker and jq; not part of `test`)

```sh
docker build -t fastedge-mcp-server:session-poc .
pnpm run test:broker-isolation          # or: bash scripts/tests/test-broker-isolation.sh <image>
```

This runs the real image in session mode with a canary token, then attacks it as build code would (as the server's uid, with its privileges). It checks:
- startup refusals;
- the identities of both processes;
- that the broker's environment is clean;
- the cache, `/proc` and socket isolation;
- a filesystem-wide search for a readable copy of the canary token;
- tool calls through the broker (one call goes to `api.preprod.world`).

It must pass before session login is released, and after any change to `docker-entrypoint.sh`, `src/broker.ts`, `src/auth/broker.ts`, `src/auth/store.ts` or the `Dockerfile`.

#### Platform sign-off (before session login is released)

The gate has passed on rootful Docker on Linux amd64. It also has to pass on each platform below, because uid isolation, `/proc` access and bind-mount ownership differ between them:

| Platform | Who | Result |
|---|---|---|
| Docker Desktop, macOS, Apple Silicon (also covers **arm64**) | | ⬜ |
| Docker Desktop, macOS, Intel (if available) | | ⬜ |
| Docker Desktop, Windows (WSL 2 backend) | Gordon, 2026-10-07 | ✅ gate 37/37 (before ephemeral mode) with the workspace in WSL and on `C:`; real login from a Windows client |
| Rootless Docker, Linux | Gordon, 2026-10-07 | ✅ gate 37/37 (before ephemeral mode; Linux Mint 22.3, kernel 6.17, Docker 29.2.1); found and fixed a `HOST_GID=10002` refusal bug (`968d74d`) |

**Steps (macOS and Linux):**

```sh
git clone -b feat/token-gen https://github.com/G-Core/FastEdge-mcp-server.git && cd FastEdge-mcp-server
docker build -t fastedge-mcp-server:session-poc .
bash scripts/tests/test-broker-isolation.sh 2>&1 | tee broker-gate-$(uname -s)-$(uname -m).log
```

On macOS, Docker Desktop must be running and sharing `/var/folders` (the default). If `docker build` fails on Apple Silicon because the base image has no arm64 variant, that's a finding too: report it.

**Steps (Windows):** run the same commands in a **WSL 2** shell (for example Ubuntu) with Docker Desktop's WSL integration turned on, not in PowerShell or Git Bash. Then run the gate once more with the workspace on the Windows drive, which is how most Windows users mount their projects:

```sh
# <you> is your Windows user name (the folder under C:\Users)
GATE_WS_PARENT=/mnt/c/Users/<you> bash scripts/tests/test-broker-isolation.sh 2>&1 | tee broker-gate-windows-cdrive.log
```

**Steps (rootless Docker, Linux):** use the macOS/Linux steps with `DOCKER_HOST` pointing at the rootless daemon. Run `docker info | grep -i rootless` to confirm. Setup notes:
- Install `uidmap`, then run `dockerd-rootless-setuptool.sh install` (add `--force` if rootful Docker also runs). It switches your CLI to the `rootless` context; `docker context use default` switches back.
- With an encrypted home folder (ecryptfs), image layers fail to unpack (`overlay … invalid argument`). Set `"data-root"` in `~/.config/docker/daemon.json` to a folder on a normal disk, then `systemctl --user restart docker`.
- The rootless daemon has its own image store: `docker save <image> | docker --context rootless load`.

**Send back** the log file, plus:
- `docker version` and `docker info` (the OS, kernel and security options lines);
- on Linux, also `cat /proc/sys/kernel/yama/ptrace_scope`.

Every row must say `ok`. A `FAIL` on a `build code can't: …` row, or a missing `All broker isolation checks passed.`, blocks the release. The `gcore_api reaches the API…` row needs internet access to `api.preprod.world`; report it separately if only that row fails.
