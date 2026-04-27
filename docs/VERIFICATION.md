# Verification Suite

This repository contains the extended verification suite for
`@censgate/openclaw-redact`. It tests published package builds, not local plugin
source.

## Tier 1 vs Tier 2

| Tier | Command | What it proves |
|------|---------|----------------|
| Tier 1 | `make verify` | Direct plugin hooks against a real Redact API container; matrix, edge, API contract, and leakage checks; writes `verification-report.json`. |
| Tier 2 | `make verify-openclaw-e2e` | OpenClaw gateway plus mock OpenAI-compatible LLM; installs the configured package in the gateway image and asserts selected raw PII literals do not reach the mock LLM request body. |

## Package Selection

Host-run tests use the `@censgate/openclaw-redact` dependency pinned by
`package-lock.json`.

Gateway E2E installs `OPENCLAW_REDACT_PACKAGE`, defaulting to
`@censgate/openclaw-redact@latest`:

```bash
make verify-openclaw-e2e OPENCLAW_REDACT_PACKAGE=@censgate/openclaw-redact@0.1.3
```

## Prerequisites

- Docker with Compose
- Node.js 22.14 or newer
- Ports `8080`, `18789`, and `13000` available on the host

## Run Tier 1

```bash
make verify
```

Override the Redact endpoint if needed:

```bash
make verify REDACT_VERIFY_ENDPOINT=http://127.0.0.1:9090
```

## Run Tier 2

```bash
make verify-openclaw-e2e
```

Pin the OpenClaw image tag:

```bash
make verify-openclaw-e2e OPENCLAW_TAG=2026.4.24
```

## Benchmarks

With Redact running:

```bash
npm run benchmark
```

With the tier-2 stack up:

```bash
OPENCLAW_BENCHMARK=1 npm run benchmark:openclaw-gateway
```

Benchmarks are informational and are not release gates.
