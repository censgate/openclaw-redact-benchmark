# openclaw-redact-benchmark

Extended verification and benchmarks for
[`@censgate/openclaw-redact`](https://github.com/censgate/openclaw-redact).

This repository intentionally keeps Docker-backed verification and benchmark
tooling outside the plugin source repository. The plugin repo remains focused on
the shipped package, while this repo validates released package versions against
the Redact API and an OpenClaw gateway.

## Prerequisites

- Node.js 22.14 or newer
- Docker with Compose
- Network access to pull `ghcr.io/censgate/redact:full`
- For tier 2, network access to pull `ghcr.io/openclaw/openclaw`

## Install

```bash
npm ci
```

## Package Under Test

The host-run verification suite imports the npm dependency pinned in
`package-lock.json`. Update `@censgate/openclaw-redact` when testing a new
published release.

The gateway E2E Docker image installs `@censgate/openclaw-redact@latest` by
default. Override it with `OPENCLAW_REDACT_PACKAGE`:

```bash
make verify-openclaw-e2e OPENCLAW_REDACT_PACKAGE=@censgate/openclaw-redact@0.1.3
```

## Verification

See [docs/VERIFICATION.md](docs/VERIFICATION.md) for the detailed verification
matrix and environment options.

Tier 1 starts Redact in Docker and runs the Vitest hook harness against the
published package dependency:

```bash
make verify
```

Tier 2 builds an OpenClaw gateway image, installs the configured package, starts
a mock OpenAI-compatible LLM, and asserts raw PII from the test prompt does not
reach the mock LLM request body:

```bash
make verify-openclaw-e2e
```

Pin the OpenClaw image tag when needed:

```bash
make verify-openclaw-e2e OPENCLAW_TAG=2026.4.24
```

## Benchmarks

With a Redact API running:

```bash
npm run benchmark
```

With the tier-2 compose stack up:

```bash
OPENCLAW_BENCHMARK=1 npm run benchmark:openclaw-gateway
```

Benchmarks are informational and are not release gates.
