# LLM Safety Evaluation Edge Runtime (`llm-safety-eval-worker`)

An asynchronous serverless edge gateway built on the Cloudflare Workers v8 isolation runtime. This service isolates upstream foundational models from client-side execution contexts, enforcing precise input constraints and processing multi-turn safety degradation telemetry data.

## System Architecture Highlights

* **Isolated Credentials Management**: Bypasses client-side key leakage hazards by encapsulating the Anthropic API layer safely behind an encrypted serverless edge boundary.
* **Origin-Locked Defense Routing**: Utilizes strict cross-origin resource sharing (CORS) validation checks, actively dropping any non-GET/non-POST payloads outside of `https://github.io`.
* **Zero-Dep Footprint**: Written natively in standard vanilla ECMAScript modules to maintain an incredibly small code footprint and guarantee low execution latency at edge nodes.

## Development & Sandbox Guide

```bash
# 1. Clone this serverless stack
git clone https://github.com
cd llm-safety-eval-worker

# 2. Spin up local cloudflare emulation loop
npm install
npx wrangler dev

# 3. Provision production environment secrets
npx wrangler secret put ANTHROPIC_API_KEY

# 4. Deploy changes globally to the edge
npx wrangler deploy
```
