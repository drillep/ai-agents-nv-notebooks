# Stability AI Competitive Research Findings

## Pricing

- Pay-as-you-go credit price is $0.01 per credit, with 25 free credits on signup. (Source: https://usagepricing.com/blueprint/stability-ai — 2026-06-14)
- Subscription plans include Basic ($10/month), Standard ($30/month), Pro ($60/month), and Mega ($120/month). (Source: https://onlineai.tools/tools/stability-ai — 2024-08)
- Per-image costs range from 2.5 credits ($0.025) for SD 3.5 Flash to 8 credits ($0.08) for Stable Image Ultra. (Source: https://onlineai.tools/tools/stability-ai — 2024-08)
- Credit bundles are available starting at $10 for 100 credits. (Source: https://tokentally.griffin.codes/models/stability-ai — 2024-08)
- Enterprise license pricing is custom and available upon contacting sales. (Source: https://usagepricing.com/blueprint/stability-ai — 2026-06-14)

## Commercial-use and Indemnity

- Aggregate liability is capped at the greater of $100 or the amount paid for services in the six months preceding a claim. (Source: https://wiki.licenseware.io/wiki/stability-ai-terms-of-service-and-acceptable-use — no date specified)
- Customers indemnify Stability AI for use, breaches, products or fine‑tunes they create, and for inputs and outputs. (Source: https://wiki.licenseware.io/wiki/stability-ai-terms-of-service-and-acceptable_use — no date specified)
- Users retain ownership of their submitted content and the outputs they generate, within limits permitted by law. (Source: https://wiki.licenseware.io/wiki/stability-ai-terms-of-service-and-acceptable_use — no date specified)
- Indemnification is one‑way: the user must indemnify Stability AI against claims arising from the user’s use and outputs. (Source: https://stability.ai/explainers/can-ai-generated-music-be-used-commercially — no date specified)
- The Terms of Service (2025) limit liability and require user indemnification; the service is provided “as is” without warranties. (Source: https://stability.ai/terms-of-service — 2025)

## API & Workflow Fit

- The REST API runs on `https://api.stability.ai/v2beta/` and uses Bearer token authentication via an API key in the Authorization header. (Source: https://docs.stability.ai/api-reference.md — no date specified)
- Interactive documentation includes a playground for testing endpoints directly in the browser. (Source: https://docs.stability.ai/api-reference.md — no date specified)
- Batch generation is supported via the `samples` parameter, allowing multiple images to be produced in a single request. (Source: https://docs.stability.ai/api-reference.md — no date specified)
- SDKs and integration tools include JavaScript/TypeScript client libraries, Postman collections, and OpenAPI/Swagger specifications. (Source: https://www.apitracker.io/a/stability-ai — no date specified)
- API endpoints cover image, audio, and 3D model generation with parameters such as `cfg_scale`, `steps`, `sampler`, and support upscaling and edit/control operations. (Source: https://onlineai.tools/tools/stability-ai — 2024-08)

## Gaps

- Specific batch processing limits (e.g., maximum number of samples per request) are not clearly documented in the sources reviewed.
- Detailed pricing for enterprise custom plans beyond the mention of custom pricing is not publicly available.
- Exact dates for many of the licensing and terms pages are not publicly disclosed, making it difficult to assess recency.