# Getting Started

## Installation

### Prerequisites

- Rust 1.80+
- Node 20+
- pnpm
- Xcode Command Line Tools (macOS)

### Building from source

```sh
git clone https://github.com/hemingtsai/Zroutery.git
cd Zroutery

pnpm install      # installs the Tauri CLI and frontend dependencies
pnpm dev          # development mode (hot reload)
pnpm build        # production build
pnpm test         # cargo test --workspace
```

> The DMG step in `pnpm build` uses `hdiutil` and Finder, so it needs a normal desktop session.
> For just the `.app`, run `pnpm tauri build --bundles app`. The bundle is about 13 MB and also
> contains `zroutery-headless`.

## First Run

On first run a config file and a local access token are created in the config directory:

| Platform | Config directory |
| --- | --- |
| macOS | `~/Library/Application Support/app.zroutery.desktop/` |
| Windows | `%APPDATA%\app.zroutery.desktop\` |
| Linux | `~/.config/app.zroutery.desktop/` |

Two files live there:

- **`config.json`** — all configuration (providers, models, routing, budgets); **no secrets**;
- **`spend.json`** — the spend ledger, so budget limits survive restarts.

Both are written with `0600` permissions, and the directory is set to `0700` when it has to be
created. API keys are stored in the OS credential store (macOS Keychain / Windows Credential
Manager); the config only carries a `key_ref`.

> To relocate the directory, set `ZROUTERY_CONFIG_DIR=/path/to/dir`.

## Three-Step Configuration

1. **Providers**: add a provider (OpenAI-compatible or Anthropic), fill in the base URL, paste the
   API key. **Fetch models** pulls the upstream catalogue. If the provider has a balance endpoint,
   pick its preset right in the add form.
2. **Models**: assign each model a **tier** (`fast` / `standard` / `reasoning` / `frontier`).
   **The tier is always yours to choose; Zroutery never guesses.** A model without a tier can still
   be called by its exact id, but it takes no part in `*-class` routing, and the UI keeps saying so.
3. **Routing**: choose the in-tier strategy, failover attempts and breaker thresholds. See
   [Routing](Routing-EN.md).

Once configured, the exposed models look like:

```
deepseek-deepseek-v4-flash   (fast)          openai-gpt-5.3-sol   (reasoning)
deepseek-deepseek-v4-pro     (standard)      frontier-class  reasoning-class
                                             standard-class  fast-class
```

## Headless Mode

In a headless environment you can run just the proxy:

```sh
cargo run -p zroutery --bin zroutery-headless
```

Optional environment variables:

- `ZROUTERY_CONFIG_DIR=/path/to/dir` — config directory
- `ZROUTERY_KEY_PROVIDER_DEEPSEEK=sk-xxx` — API key (**headless only**; the GUI never reads it)
- `ZROUTERY_NO_PROXY=1` — ignore the system proxy
- `ZROUTERY_LOG=debug` — log level

### Command-line options

```sh
zroutery-headless --elect      # run one election, print each tier's order, exit
zroutery-headless --balances   # check every provider balance, print, exit — good for cron
```

If both flags are given, `--elect` wins. There is no `--help` or `--version`. `--balances` exits
non-zero when any provider check fails.

```sh
$ zroutery-headless --elect
standard-class:
  deepseek-deepseek-v4-pro     primary: 640 ms, 0.0060 CNY per reference request
  openai-gpt-sonnet            fallback 1: 710 ms, 0.0600 CNY per reference request

$ zroutery-headless --balances
deepseek: 48.75 CNY remaining
```

## Connecting Clients

### Anthropic style (including Claude Code)

```sh
export ANTHROPIC_BASE_URL=http://127.0.0.1:8787
export ANTHROPIC_AUTH_TOKEN=zr-…        # Copy token in the UI
export ANTHROPIC_MODEL=standard-class
```

### OpenAI style

```sh
export OPENAI_BASE_URL=http://127.0.0.1:8787/v1
export OPENAI_API_KEY=zr-…
```

### Test the connection

```sh
# Anthropic dialect
curl http://127.0.0.1:8787/v1/messages \
  -H "x-api-key: $TOKEN" -H 'content-type: application/json' \
  -d '{"model":"standard-class","max_tokens":256,"messages":[{"role":"user","content":"hi"}]}'

# OpenAI dialect
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"model":"standard-class","max_tokens":256,"messages":[{"role":"user","content":"hi"}]}'

# Responses dialect
curl http://127.0.0.1:8787/v1/responses \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{"model":"standard-class","input":[{"type":"message","role":"user","content":[{"type":"input_text","text":"hi"}]}]}'

# Unauthenticated health check
curl http://127.0.0.1:8787/health
```

The `x-zroutery-model` / `x-zroutery-provider` response headers tell you who actually answered.

## The Interface

| Page | Contents |
| --- | --- |
| **Overview** | Gateway status, model/provider counts, routing flow, recent requests |
| **Models** | Model list and detail (tier, capabilities, price, latency, failures) |
| **Providers** | Provider list and detail, credentials, balance checks, CC Switch import, model fetch |
| **Routing** | In-tier strategy, election, failover, breaker, Auto Mode classifier pool |
| **Activity** | Request timeline, model health, spend totals, counter reset |
| **Settings** | Appearance and language, window behaviour, vision fallback, gateway, CORS, budgets, aliases and scoring, internal log |

The interface is available in **Chinese and English**, switched in Settings → Appearance (persisted
in browser localStorage, not in the config file). Theme follows the system, or can be pinned to
light or dark.

## Testing

```sh
pnpm test         # cargo test --workspace
cargo test -p zroutery-core                  # core logic only, seconds
cargo test -p zroutery-core --all-features   # includes ml / account
pnpm smoke        # end to end: fake provider → real binary → real HTTP
pnpm test:layout  # headless Chromium measures the real UI controls
```

### Debugging

```sh
ZROUTERY_LOG=debug cargo run -p zroutery --bin zroutery-headless
```

Settings also has an internal log viewer at the bottom, polling every 1.5 seconds.
