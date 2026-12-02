<div align="center">

# magpie-dragonapi

<p>
  <a href="README.md">简体中文</a> · <a href="README.en.md"><b>English</b></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-On--Demand%20%7C%20%E6%8C%89%E9%9C%80%E7%BB%B4%E6%8A%A4-d29922?style=flat-square" alt="Status: On-Demand" />
  <img src="https://img.shields.io/badge/Version-v2.1.4-1f6feb?style=flat-square" alt="Version v2.1.4" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js >= 20" />
  <img src="https://img.shields.io/badge/License-MIT-6e7681?style=flat-square" alt="License MIT" />
</p>

<p><b>DragonAPI in Magpie: provider plugin, model marketplace, balance/usage dashboard, and per-group key manager</b><br/>
Integrates <a href="https://newapi.dragon3api.com/">DragonAPI</a> into Magpie with a read-only model catalog &amp; usage console plus a local UI for minting per-group API keys.</p>

</div>

> [!NOTE]
> **Maintenance Status: On-Demand** — Feature-complete and maintained on demand (bug fixes and community PRs). For flagship projects, visit [Fish-under-sea](https://github.com/Fish-under-sea).

---

## ✨ Overview & Architecture

Package version **2.1.4** (`@fish-under-sea/magpie-dragonapi`). Focused strictly on provider integration, read-only dashboards, and key management (no in-page top-ups). It acts in two roles:

| Role | Responsibility |
| :--- | :--- |
| **Provider Plugin** | Maps `/api/pricing` into Magpie's model catalog; reads balance and per-call usage with `sk-` keys; routes video models through Magpie's `/v1/videos` endpoints |
| **Page Plugin + Local Service** | Magpie plugin pages run inside a `connect-src 'none'` sandbox and cannot issue direct network requests, so the plugin starts a `127.0.0.1` HTTP server (default port `3517`) and navigates the page there |

> [!TIP]
> **Why not copy NearToken's flow?**
> 1. **No device auth**: DragonAPI does not expose `/api/dsh/device/*` and requires human verification on sign-in, so PATs must be created in a browser session.
> 2. **Groups belong to keys**: DragonAPI ignores `x-neartoken-group` headers; in `TokenAuth`, `userGroup = tokenGroup` — each key is bound to one group.
>
> Therefore this plugin maps **1 group = 1 Magpie account** (routed automatically by upstream `AccountServes`), and supports either pasting an `sk-` key or minting a per-group key via PAT.

---

## 🚀 Installation & 3-Step Setup

Published on [npm](https://www.npmjs.com/package/@fish-under-sea/magpie-dragonapi) and [GitHub Releases](https://github.com/Fish-under-sea/magpie-dragonapi/releases):

| Method | Steps |
| :--- | :--- |
| **Discover (Recommended)** | Magpie → Discover → Unofficial → select **DragonAPI** and install |
| **CLI** | `magpie plugin add @fish-under-sea/magpie-dragonapi` |
| **Offline Tarball** | Download `fish-under-sea-magpie-dragonapi-<version>.tgz` from [Releases](https://github.com/Fish-under-sea/magpie-dragonapi/releases), extract it, and run `magpie plugin add <dir>` |

After installation, **DragonAPI** appears in both `Settings → Plugins` and the provider list. You can browse the model marketplace without credentials using the public `/api/pricing` catalog.

### 3-Step Account Setup

1. **Create a key on DragonAPI**: Go to [Console → API Keys](https://newapi.dragon3api.com/console), choose the target **group** (which determines available models and multipliers), and copy the `sk-` key.
2. **Add an account in Magpie**: Open **DragonAPI** in the provider list → *Add Account* and pick either:
   - **DragonAPI API Key**: Paste your `sk-…` key directly.
   - **Auto-mint key by group with PAT**: Requires saving a PAT in the plugin page first; select a group and the plugin creates and binds a new key automatically.
3. **Multiple groups**: Repeat step 2 for each group you need; each account exposes only its own group's models.

---

## 🔑 Personal Access Token (PAT)

Minting keys, listing keys, and reading wallet/account usage require a `nap-` PAT created in your browser (legacy tokens are retired with `ACCESS_TOKEN_LEGACY_RETIRED`):

1. Sign in to the console → Avatar → **Security** → **Access Tokens** → Create.
2. Select scopes:
   - `profile:read` — account profile, wallet balance, and available groups (**required for minting keys**)
   - `api_key:read` — list API keys
   - `api_key:write` — create / delete API keys
   - `api_key:reveal` — reveal full key secret
   - `usage:read` — account-level usage logs
   - `wallet:read` — subscriptions, plans, and referral summary (read-only)
3. Copy the `nap-` token and save it in the plugin's **Access Token** tab.

### Storage & Verification Behavior

- Stored locally at `<magpie-config-dir>/dragonapi-state.json` with `0600` permissions; **no `sk-` secrets are ever stored there** (they remain in Magpie's `plugin-auth.json`).
- On save, the plugin probes four read-only endpoints in parallel (profile / keys / usage / wallet, 12s timeout each):
  - All 4 return `401/403`: rejected with an explicit scope/validity message.
  - Partially valid: saved with warnings detailing missing scopes and affected features.
  - Site unreachable or challenge page: saved as *Unverified* for later refresh.
  - Disk write error: reported immediately with the target path.

---

## 🖥️ UI Features & Liquid Glass

Four tabs (*Account Overview*, *Model Marketplace*, *Usage Logs*, *Access Token*) in a fixed-height viewport with independent panel scrolling:

| Tab / View | Highlights |
| :--- | :--- |
| **Model Marketplace** | Left filters for 14 groups (with multipliers & counts) and 11 vendors (with brand icons); search & type tabs on the right. **One card per model** aggregating all groups and showing cross-group price ranges (e.g. `\$0.12–0.32/M`); strictly read-only with no fake toggles or synthetic health scores |
| **Model Details** | Centered modal showing price badge, overview, human-readable billing explanation (`p/c/cr` & `service_tier`), per-tier pricing, usage-unit pricing, and **cross-group price comparison** (current group highlighted), with raw billing expressions collapsible |
| **Account Overview** | Account card (wallet balance, spend, bindings), daily/weekly/monthly usage charts, read-only **Subscriptions & Plans** (`wallet:read`), **Referral Program** (pending/total earnings, copyable link, transfer to balance), and **API Keys** table with a centered *+ Create API Key* dialog |
| **Usage Logs** | Filter by day/week/month, model, group, type, token name, or request ID; privacy-masked summary bar; 9 detail columns (time, group, model, cost, payload size, streaming throughput, tokens/cache, TTFT/latency, details) with pagination (clearly labelled as recent batch, not full billing history) |
| **Access Token** | Save/clear PAT, required-scope guide, verified scopes, and health diagnostics |

- **PAT-only mode**: Works without binding an `sk-` key; when PAT is present, account-level logs are used exclusively without double-counting bound-key logs, and wallet balance is shown separately from key quotas.
- **Demo mode**: Append `?demo` to preview all four tabs with mock data.
- **Liquid Glass (Magpie 2.4.0+)**: `page/boot.js` forwards `_magpie/bridge.js` and the initial glass snapshot so `ui/host.js` reconnects `magpie.glass` / `onGlass`. `ui/style.css` consumes `--magpie-glass-<region>-fill/-blur` and `data-magpie-glass` directly (including group/category intro cards), falls back cleanly to opaque fills when glass is off or reduced transparency is enabled, and auto-adjusts text contrast when `< 3`.

---

## 💰 Pricing Calculation & Known Limitations

The plugin handles both site billing models and explicitly reports **Unknown Price** when a formula cannot be resolved:

| Billing Type | Formula | Reliability |
| :--- | :--- | :--- |
| Multiplier | `model_ratio × group_ratio × 2` USD / 1M tokens | Exact |
| Expression (Chat) | Extracts `p` / `c` / `cr` / `cc` from `tier(...)` in `billing_expr` | Exact (tier labelled) |
| Expression (Video) | Extracts `u("seconds")` / `u("resolution")` into a range | Range estimate; console is authoritative |
| Unparseable / `auto` group | Shown as *Unknown Price* with reason (`auto` depends on routed channel) | — |

### Known Limitations

| Limitation | Cause & Impact |
| :--- | :--- |
| Cannot bind accounts directly inside the page | Sandbox cannot mutate Magpie's account store; use the PAT auto-mint login method in *Add Account* |
| No device auth / 1 key per group | Upstream platform design; multiple groups require multiple Magpie accounts |
| Video per-second pricing is a range | Actual charge varies by resolution/spec on the console |
| Unverified `priceRate` | Recharge multiplier on the frontend cannot be verified without a browser session; actual log costs are unaffected |
| Standalone server cannot read bound `sk-` keys | Keys stay in plugin process memory; key quotas show `—` while PAT wallet & logs remain available |

---

## 🛠️ Standalone Server & Development

### Standalone Mode

```powershell
node serve.mjs
```

Starts the same local service on `127.0.0.1:3517` (exits cleanly if the plugin is already listening).

### Testing & Live Preview

```bash
# Run unit tests (backed by real snapshot 证据-站点定价快照-2026-11-10.json)
node --test "tests/*.test.mjs"

# Live-reload UI development (isolated state in .dev-state/)
node dev.mjs                                  # http://127.0.0.1:3671/?theme=dark
node dev.mjs --sandbox                        # Sandbox iframe /__sandbox?theme=dark
node dev.mjs --upstream http://127.0.0.1:3517 # Proxy to a running plugin service
```

> Always verify both top-level and `/__sandbox` modes when changing requests, storage, or navigation: Magpie's `sandbox="allow-scripts"` iframe has an opaque origin where `localStorage` throws `SecurityError` and relative `fetch` calls fail.

### Project Structure

```text
index.mjs               Provider plugin entry: config / auth / provider.models + local server
lib/site.mjs            Site HTTP client (separate sk- and PAT channels with typed errors)
lib/pricing.mjs         Multiplier & expression pricing parsers and detail views
lib/catalog.mjs         /api/pricing → Magpie model table (group × model)
lib/catalog-source.mjs  Single source of truth for catalog caching, conditional requests & refresh
lib/status-source.mjs   Single source of truth for site parameters & fallback
lib/usage.mjs           Usage log parsing, aggregation, and time windows
lib/store.mjs           Atomic 0600 local state storage (PAT & account metadata)
lib/service.mjs         Local HTTP service & /api/* (uses injected sources, no duplicate caches)
page/                   Bootstrap page forwarding host bridge to local service
ui/                     Web UI, cross-group model aggregator (model-agg.js), vendor icons (MIT)
serve.mjs / dev.mjs     Standalone runner / live-reload dev server
```

---

## 📄 License

[MIT](LICENSE)
