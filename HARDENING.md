# Cloudvisor hardening notes

This fork (`devisory-engineering/hermes-workspace`) is the audited, pinned version of `outsourc-e/hermes-workspace` adopted as our internal Pantheon operations console. This document captures the deltas from upstream and **why** they exist.

> **Pin & sync workflow:** See `AUDIT_PIN.md` (on Olympus install) and the upstream-sync recipe. Upstream changes never auto-flow here — every sync is a manual `git fetch` + reviewed diff + Themis (or human) sign-off.

## Hardening deltas from upstream

### 1. Self-hosted fonts (no Google CDN call on app load)

**Why.** Upstream's `src/styles.css:1` did `@import url('https://fonts.googleapis.com/...')` which hit Google's CDN on every page render — sending client IP + UA to Google on app load. The only default-on third-party request in the codebase.

**What changed.**
- `src/styles.css` — replaced the Google Fonts `@import` with `@fontsource` local imports.
- `package.json` — added deps: `@fontsource-variable/inter`, `@fontsource/eb-garamond`, `@fontsource-variable/jetbrains-mono`.
- `src/routes/__root.tsx` — removed `https://fonts.googleapis.com` and `https://fonts.gstatic.com` from the CSP (no longer needed).

**Verify:** Open the workspace in a browser with DevTools Network tab. On first page load, you should see **zero requests** to `fonts.googleapis.com` or `fonts.gstatic.com`. Fonts load from `/node_modules/@fontsource*/...` via Vite's dev server (or from the bundle in prod).

### 2. Playground multiplayer — opt-in only (was opt-out via empty env)

**Why.** Upstream's `src/screens/playground/hooks/use-playground-multiplayer.ts:177` hardcoded `wss://hermes-playground-ws.myaurora-agi.workers.dev/playground` as the fallback WebSocket URL when `VITE_PLAYGROUND_WS_URL` was unset. Even if an operator forgot the env var, the app would connect to the upstream-owned Cloudflare Worker.

**What changed.**
- Fallback URL replaced with `''` (empty string). When neither `window.__HERMES_PLAYGROUND_WS_URL` nor `VITE_PLAYGROUND_WS_URL` is set, multiplayer is **off**.
- Multiplayer remains fully functional if the operator explicitly sets `VITE_PLAYGROUND_WS_URL` — e.g., to a self-hosted Worker.

### 3. HermesWorld — opt-in only (was opt-out)

**Why.** Upstream's `src/screens/chat/components/chat-sidebar.tsx:1038` showed the HermesWorld sidebar link unless `VITE_HERMESWORLD_ENABLED='0'`. Forgetting the env var meant the link was visible, and clicking it loads `https://hermes-world.ai/play/` (iframe) — an upstream-owned domain.

**What changed.** Inverted the default: the HermesWorld link is shown **only** when `VITE_HERMESWORLD_ENABLED='1'`. The feature can still be turned on explicitly, but accidental exposure can no longer happen.

### 4. `.npmrc` — `strict-builds=false`

**Why.** pnpm v11 promoted "ignored build scripts" from a warning to a hard error during `runDepsStatusCheck`. This breaks `pnpm dev` even on a clean install with the same lockfile. Adding `strict-builds=false` to project `.npmrc` restores the v10 behavior (warning, not error) so contributors don't have to manually `pnpm approve-builds` to start the dev server.

This is a build-system quality-of-life change, not a security change.

## What we did NOT change

Things flagged in the audit as **opt-in via user navigation** were left intact:

- `https://registry.smithery.ai/servers` — MCP marketplace, fetched only when the user opens the MCP screen. Useful feature; kept.
- `https://api.resend.com/emails` — HermesWorld name reservation emails. Won't fire because HermesWorld is now opt-in.
- `cdn.simpleicons.org`, `cdn.jsdelivr.net` — lazy icon loads only when icons render. Low risk. We may self-host these in a future PR if compliance pressure warrants.

## Audit reference

Full security audit performed against upstream commit `e1470084` on 2026-05-16. No telemetry SDKs found (PostHog/Sentry/Mixpanel/Segment/Amplitude/GA all absent), no boot-time phone-home, no auto-update on the web/vite build (`electron-updater` is Electron-only and we don't build the Electron target). Periodic UI polls hit only the workspace's own backend. Device-identity is local Ed25519 key signing, never transmitted.

Audit memo: see Cloudvisor-internal `memory/project_hermes_workspace_audit_2026_05_16.md`.

## Defense-in-depth: Olympus egress firewall

Even with the deltas above, Olympus also runs a Layer 3 nftables egress allowlist that drops all `hermes`-user traffic to `*.workers.dev` and known telemetry SDK endpoints. The firewall is documented separately in `~/cloudv/pantheon/docs/plans/2026-05-16-olympus-egress-firewall-design.md`. Together: belt + suspenders.

## How to verify after sync

After bumping the Olympus install's pinned SHA to a newer commit:

```bash
ssh hermes@olympus.pancake-aldebaran.ts.net
cd ~/hermes-workspace
git pull
tmux kill-session -t hwspace
# restart workspace per /tmp/hwspace-setup.sh
```

Then in a browser at `http://olympus.pancake-aldebaran.ts.net:3737/`:

1. DevTools → Network → reload → confirm **no** requests to `fonts.googleapis.com` or `fonts.gstatic.com`.
2. Sidebar should **not** show HermesWorld link (unless `.env` has `VITE_HERMESWORLD_ENABLED=1`).
3. Navigate to `/playground` → console should log `[Hermes MP] connecting to WS:` with an empty URL (unless `.env` has `VITE_PLAYGROUND_WS_URL=...`).
