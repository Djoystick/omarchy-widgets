# Model Status

Monitor availability, time to first token (TTFT) and ping of models on up to
three OpenAI-compatible API providers directly from a home-screen tile and its
full-screen view.

## Setup

Open the widget and tap **SET UP** (or tap the **gear** on the full-screen
view) for a slot. Each of the three slots has its own:

- **Label** — shown on the tab and in the status card;
- **Base URL** — for example `https://api.example.com/v1`; a bare host gets
  `/v1` appended automatically;
- **API key** — optional, stored only as a secret widget state on the phone;
- **Threads** — how many models are probed at once (1–16).

A slot is enabled as soon as it has a Base URL. Providers that need no key can
leave the key field empty.

## What it shows

- **Availability** — successful probes out of all listed models, with a donut
  gauge and trend across the last 48 runs.
- **TTFT** — measured from sending a streamed chat completion until the first
  non-empty SSE `data:` chunk (or the full JSON reply when the provider
  rejects streaming). SSE keepalive comments do not count.
- **Ping** — time until the provider returns response headers.
- **Per-model list** — status, TTFT and ping next to each model, with filters
  for OK, problems and untested models, plus one-tap copy of the summary.

The latency card, the tile footer and the model list all use TTFT; the model
list shows ping beside it.

## Requirements and privacy

The widget declares `python` and `openssl` in `requires`. It embeds its own
local probe proxy and starts it on `https://127.0.0.1:18765`; the proxy
generates a loopback-only certificate in
`~/.cache/omalauncher-model-status-proxy`, publishes its SHA-256 pin for the
widget to verify, and stores probe results in
`~/.cache/omalauncher-model-status-p1.json` … `p3.json`.

API keys stay in secret widget states and are sent only to the local proxy,
which forwards them as `Authorization` headers to the provider you configured.
No provider URL, key or credential is hardcoded in the widget, and the proxy
does not write keys to disk or logs.

## Languages

The interface is localized in English and Russian.
