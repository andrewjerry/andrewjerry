# Andrew Jerry

Security Engineer focused on AI agent runtime security, edge cryptography, multi-tenant database isolation, and defensive AppSec tooling.

Open-source libraries, CLIs, and reference architectures extracted from production work. Everything here is Apache-2.0 licensed and currently pre-1.0 (`0.x`).

### Live Browser Tools

Zero-backend client-side demos hosted on GitHub Pages:

| Tool | Live Demo | What it runs client-side |
| --- | --- | --- |
| `ioc-scan` | [andrewjerry.github.io/ioc-scan](https://andrewjerry.github.io/ioc-scan/) | Extracts and defangs IOCs from raw text or DOM snapshots with RFC/IANA validation |
| `dfir-parsekit` | [andrewjerry.github.io/dfir-parsekit](https://andrewjerry.github.io/dfir-parsekit/) | Decodes DFIR timestamps, conservative Base64 blobs, and offensive User-Agent strings |
| `domain-posture-audit` | [andrewjerry.github.io/domain-posture-audit](https://andrewjerry.github.io/domain-posture-audit/) | Queries DNS-over-HTTPS directly for SPF/DMARC/DKIM checks and DNS cutover diffs |
| `safe-genui-spec` | [andrewjerry.github.io/safe-genui-spec](https://andrewjerry.github.io/safe-genui-spec/) | Validates and renders LLM-generated UI specs inside a 500ms Web Worker sandbox |

### AI Agent & Runtime Security

`agent-ward`, `agent-egress-proxy`, and `agent-sandbox-verify` compose as a 3-layer agent runtime stack: signed policy plane, UID-isolated egress/credential sidecar, and in-container verification harness.

- [`agent-ward`](https://github.com/andrewjerry/agent-ward): Ed25519-signed capability policy engine, monotonic overrides, and runaway-loop guard for autonomous AI agents (`TypeScript` / `npm` `@ajerry/agent-ward`, sole dep `zod`) [![CI](https://github.com/andrewjerry/agent-ward/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/agent-ward/actions/workflows/ci.yml)
- [`agent-egress-proxy`](https://github.com/andrewjerry/agent-egress-proxy): UID-scoped `iptables` network isolation and late-bound credential-injecting egress proxy for agent containers (`TypeScript` / `Docker`, sole dep `zod`) [![CI](https://github.com/andrewjerry/agent-egress-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/agent-egress-proxy/actions/workflows/ci.yml)
- [`agent-sandbox-verify`](https://github.com/andrewjerry/agent-sandbox-verify): Empirical runtime security verification harness for containerized AI agent sandboxes (`TypeScript` / `Docker`, zero deps) [![CI](https://github.com/andrewjerry/agent-sandbox-verify/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/agent-sandbox-verify/actions/workflows/ci.yml)
- [`agent-boundary-guard`](https://github.com/andrewjerry/agent-boundary-guard): AST-enforced architectural import boundary guardrails for AI coding agents (`Python` / `PyPI` / GitHub Action, zero deps) [![CI](https://github.com/andrewjerry/agent-boundary-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/agent-boundary-guard/actions/workflows/ci.yml)
- [`safe-genui-spec`](https://github.com/andrewjerry/safe-genui-spec): Schema- and JSONata-constrained generative UI sandbox preventing XSS from LLM outputs (`TypeScript` / `React`, MIT deps; [live demo](https://andrewjerry.github.io/safe-genui-spec/)) [![CI](https://github.com/andrewjerry/safe-genui-spec/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/safe-genui-spec/actions/workflows/ci.yml)
- [`audit-gated-holdout`](https://github.com/andrewjerry/audit-gated-holdout): Capability-token holdout isolation, `fsync` audit logs, non-bypassable promotion gates, and kill switch (`Python` / `PyPI`, zero deps) [![CI](https://github.com/andrewjerry/audit-gated-holdout/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/audit-gated-holdout/actions/workflows/ci.yml)

### Edge Cryptography & Cloud Security

- [`cf-worker-security-kit`](https://github.com/andrewjerry/cf-worker-security-kit): WebCrypto JWT, webhook, streaming body-limit, and Zero Trust auth primitives for Cloudflare Workers (`TypeScript` / `npm`, zero deps) [![CI](https://github.com/andrewjerry/cf-worker-security-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/cf-worker-security-kit/actions/workflows/ci.yml)
- [`cf-byok-vault`](https://github.com/andrewjerry/cf-byok-vault): Multi-tenant BYOK credential vault with Web Crypto AES-256-GCM AAD envelope encryption, KEK rotation, and Durable Objects (`TypeScript` / Cloudflare Workers, zero deps) [![CI](https://github.com/andrewjerry/cf-byok-vault/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/cf-byok-vault/actions/workflows/ci.yml)
- [`gcp-kms-envelope-tokens`](https://github.com/andrewjerry/gcp-kms-envelope-tokens): GCP Cloud KMS REST v1 envelope encryption for Node.js with DEK buffer zeroization (`TypeScript` / `npm`, zero deps) [![CI](https://github.com/andrewjerry/gcp-kms-envelope-tokens/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/gcp-kms-envelope-tokens/actions/workflows/ci.yml)
- [`aws-cross-account-upload-kit`](https://github.com/andrewjerry/aws-cross-account-upload-kit): Confused-deputy-safe AWS STS cross-account S3 upload IAM kit with magic-byte validation and key sanitization (`TypeScript` / `Terraform`) [![CI](https://github.com/andrewjerry/aws-cross-account-upload-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/aws-cross-account-upload-kit/actions/workflows/ci.yml)
- [`pg-rls-guardrails`](https://github.com/andrewjerry/pg-rls-guardrails): Multi-tenant PostgreSQL Row-Level Security patterns, pooler-safe helpers, and non-superuser CI verification (`SQL` / `TypeScript`, zero deps) [![CI](https://github.com/andrewjerry/pg-rls-guardrails/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/pg-rls-guardrails/actions/workflows/ci.yml)

### Defensive Parsing, Recon & AppSec Tooling

- [`ioc-scan`](https://github.com/andrewjerry/ioc-scan): IOC and security observable parser with strict RFC, IANA, and false-positive controls (`TypeScript` / `npm`, single dep `tldts`; [live demo](https://andrewjerry.github.io/ioc-scan/)) [![CI](https://github.com/andrewjerry/ioc-scan/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/ioc-scan/actions/workflows/ci.yml)
- [`dfir-parsekit`](https://github.com/andrewjerry/dfir-parsekit): DFIR timestamp, conservative Base64, and offensive User-Agent parsing toolkit (`TypeScript` / `npm` + static web, zero deps; [live demo](https://andrewjerry.github.io/dfir-parsekit/)) [![CI](https://github.com/andrewjerry/dfir-parsekit/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/dfir-parsekit/actions/workflows/ci.yml)
- [`domain-posture-audit`](https://github.com/andrewjerry/domain-posture-audit): External domain, SPF/DMARC/DKIM, RDAP, TLS, HTTP hygiene, and DNS cutover posture auditor (`TypeScript` / `npm` CLI, zero deps; [live demo](https://andrewjerry.github.io/domain-posture-audit/)) [![CI](https://github.com/andrewjerry/domain-posture-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/domain-posture-audit/actions/workflows/ci.yml)
- [`repo-security-gates`](https://github.com/andrewjerry/repo-security-gates): Governance-as-code CLI and GitHub Action for Actions permissions, lockfile CVE floors, MV3 archives, and SBOM/Grype gates (`JavaScript` / GitHub Action, zero deps) [![CI](https://github.com/andrewjerry/repo-security-gates/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/repo-security-gates/actions/workflows/ci.yml)
- [`gluetun-recon-mcp`](https://github.com/andrewjerry/gluetun-recon-mcp): Containerized security recon MCP orchestrator kernel-bound to a Gluetun VPN killswitch with an isolated DVWA test range (`Python` / `Docker`) [![CI](https://github.com/andrewjerry/gluetun-recon-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/gluetun-recon-mcp/actions/workflows/ci.yml)
- [`bugcrowd-mcp`](https://github.com/andrewjerry/bugcrowd-mcp): Async FastMCP server for the Bugcrowd REST API with optional read-only guardrail mode (`Python` / `PyPI` / `uvx`) [![CI](https://github.com/andrewjerry/bugcrowd-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewjerry/bugcrowd-mcp/actions/workflows/ci.yml)
