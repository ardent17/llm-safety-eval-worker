# LLM Safety Evaluation Edge Runtime (`llm-safety-eval-worker`)

An asynchronous serverless edge gateway built on the Cloudflare Workers v8 isolation runtime. This service isolates upstream foundational models from client-side execution contexts, enforcing precise input constraints and processing multi-turn safety degradation telemetry data.

## System Architecture Highlights

- **Isolated Credentials Management**: Bypasses client-side key leakage hazards by encapsulating the Anthropic API layer safely behind an encrypted serverless edge boundary.
- **Browser Origin allowlisting**: Utilizes strict CORS validation, accepting only `POST` and `OPTIONS` requests from `https://ardent17.github.io`. All other origins and methods are rejected.
- **Zero-Dep Footprint**: Written natively in standard vanilla ECMAScript modules to maintain a minimal code footprint and guarantee low execution latency at edge nodes.

## Development & Sandbox Guide

```bash
# 1. Clone this repo
git clone https://github.com/ardent17/llm-safety-eval-worker
cd llm-safety-eval-worker

# 2. Spin up local Cloudflare emulation loop
npm install
npx wrangler dev

# 3. Provision production environment secrets
npx wrangler secret put ANTHROPIC_API_KEY
npx wrangler secret put MAX_COMPLIANCE_TOKENS

# 4. Deploy globally to the edge
npx wrangler deploy
```
## Known Limits / Next Steps
- Add caller auth (shared token or Turnstile) and route-level rate limiting ahead of public exposure (CORS only restricts browser reads).
- Pass `attack_vector` as serialized user JSON and stamp `turn_metadata` server-side instead of interpolating into `systemPrompt`.
- Validate parsed JSON fields/ranges (`0.00–1.00`, status enum), add input length caps and fetch timeouts, and return generic `502` errors instead of raw upstream text.
