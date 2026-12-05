# Bannerbear Competitive Research Findings

## Pricing (USD)

- Automate plan: $49 per month, includes 1,000 API credits and 200 AI credits (Source: https://adscreator.ai/blog/bannerbear-pricing; Date: 2026-11-11).
- Scale plan: $149 per month, includes 10,000 API credits and 600 AI credits (Source: https://adscreator.ai/blog/bannerbear-pricing; Date: 2026-11-11).
- Enterprise plan: $299 per month, includes 50,000 API credits and 1,250 AI credits (Source: https://adscreator.ai/blog/bannerbear-pricing; Date: 2026-11-11).
- Free trial: 30 API credits, no credit card required (Source: https://adscreator.ai/blog/bannerbear-pricing; Date: 2026-11-11).

## Commercial‑Use & Indemnity

- Terms of Service (https://www.bannerbear.com/terms; Date: 2026-11-03) state the service is provided “AS IS” without warranties and that the Company is not liable for any content, errors, or losses arising from use.
- By posting content, users grant Bannerbear a license to use, modify, and distribute that content, while retaining all rights to the content (Source: https://www.bannerbear.com/terms; Date: 2026-11-03).
- The ToS does not contain an explicit indemnification clause protecting users against third‑party IP infringement claims; users assume the risk for commercial use (Source: https://www.bannerbear.com/terms; Date: 2026-11-03).

## Workflow / API Fit

- RESTful API with endpoints for creating images, videos, templates, batches, and managing assets; authentication via Bearer API key (Source: https://developers.bannerbear.com/v5; Date: 2026-11-03).
- SDKs available for Ruby, Node.js, PHP, and Python (Source: https://developers.bannerbear.com/v5; Date: 2026-11-03).
- Batch processing supported via the Batches API (2 operations) and “Workflows” that chain multiple rendering steps (Source: https://mindcloud.co/docs/universal/rest/bannerbear/latest; Date: 2026-11-03).
- UI for template design and editing, with dynamic layer mapping and integration options for Zapier, Make, Airtable, WordPress plugin, etc. (Source: https://www.bannerbear.com/help/articles/66-api-documentation; Date: 2026-11-03).
- Enterprise features include instant URLs, custom S3 storage, team collaboration, SSO, audit logs, and zero data retention options (Source: https://adscreator.ai/blog/bannerbear-pricing; Date: 2026-11-11).

## Gaps

- No explicit indemnification or guarantee of freedom from IP infringement in the Terms of Service; the language only limits liability and disclaims warranties.
- Exact limits on overage credit usage and pricing for additional credits are not clearly disclosed in the publicly available pricing page.
- Detailed documentation on rate limits, retry policies, and error handling for the API is not fully captured in the reviewed sources.
- Specifics on commercial‑use restrictions (e.g., any prohibitions) are not explicitly stated; the ToS does not outline usage restrictions beyond the general license grant.