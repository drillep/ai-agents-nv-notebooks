# Canva Competitive Research Findings

## Pricing (USD)

- Free plan costs nothing and includes limited AI usage.  
  (Source: https://moda.app/blog/canva-pricing | Verified September 8 2026)

- Pro plan costs **US$18 per month** (monthly billing) or **US$180 per year** (annual billing) for one user.  
  - Includes up to 200 Premium or 20 Ultra AI uses per month.  
  - AI Pass add‑on available for **US$100 per month** to extend usage.  
  (Source: https://moda.app/blog/canva-pricing | Sep 8 2026; https://autokeyworder.com/blog/canva-pro-pricing | Nov 9 2026)

- Business plan costs **US$25 per month per person** (monthly) or **US$250 per year per person** (annual).  
  - Includes up to 400 Premium or 40 Ultra AI uses per month.  
  - AI Pass add‑on available for **US$100 per month per user**.  
  (Source: https://moda.app/blog/canva-pricing | Sep 8 2026; https://usagepricing.com/blueprint/canva | Accessed Oct 24 2026)

- Enterprise plan has **custom quoted pricing** (available via sales contact) and includes higher AI allowance plus a dedicated success manager.  
  (Source: https://moda.app/blog/canva-pricing | Sep 8 2026)

## Commercial‑Use & Indemnity

- Free, Pro, and Teams plans provide **zero IP indemnification**; Canva’s aggregate liability cap is the greater of **$100** or the total subscription fees paid in the prior 12 months (e.g., $120 for a Pro annual subscriber).  
  (Source: https://picdefense.io/resources/source-intel/canva | Accessed Oct 24 2026)

- **Enterprise customers with 100+ seats** receive IP indemnification under “Canva Shield,” but detailed coverage limits are not publicly disclosed.  
  (Source: https://picdefense.io/resources/source-intel/canva | Accessed Oct 24 2026; https://www.licenseorg.com/blog/canva-license-explained | 2026)

- Under Canva’s **Master Services Agreement (MSA)**, Canva agrees to **defend, indemnify, and hold harmless** customers against third‑party claims that the Service infringes a patent, copyright, or trade secret.  
  (Source: https://www.canva.com/policies/msa | Accessed Oct 24 2026)

- Conversely, customers must **indemnify Canva** for claims arising from their own use or from violating the Acceptable Use Policy.  
  (Source: https://www.canva.com/policies/msa | Accessed Oct 24 2026)

- Canva’s standard content license does **not grant exclusive rights**; multiple users can generate identical AI outputs, and copyright protection for AI‑generated works is not guaranteed in the US.  
  (Source: https://www.licenseorg.com/blog/canva-license-explained | 2026)

## Workflow / API Fit

### Integration & API Availability
- Canva provides a RESTful API with endpoints for **design creation, retrieval, update, and deletion** (`POST /v1/designs`, `GET /v1/designs/:designId`, `PUT /v1/designs/:designId`, `DELETE /v1/designs/:designId`).  
- **Export** (`POST /v1/designs/:designId/export`) and **download** (`GET /v1/designs/:designId/download`) endpoints support PNG, PDF, and other formats.  
- **Template operations** (`GET /v1/templates`, `GET /v1/templates/:templateId`) are also available.  
- Authentication requires an **OAuth 2.0 Bearer token** obtained from the Canva Developer Portal.  
  (Source: https://acenjr.github.io/canva-documentation | Oct 2026; https://www.canva.dev/docs/apps/rest-apis | Oct 2026)

### SDKs & Developer Tools
- Canva publishes an **OpenAPI specification** that can be used with code‑generation tools to create client SDKs in multiple languages.  
- A **starter kit** and the unified **Canva Developers SDK** (combining Apps SDK, Connect APIs, and MCP) are available for building integrations.  
  (Source: https://www.canva.dev/docs/apps/rest-apis | Oct 2026; https://www.canva.dev/docs/extensions/server-api/server-api | Oct 2026)

### UI & Embedding
- Integration can be performed via **Canva Apps and extensions**, allowing embedding of Canva designs and the editor into external platforms.  
- The **Canva embed functionality** enables users to browse and insert assets without leaving the host application.  
  (Source: https://rollout.com/integration-guides/canva/api-essentials | Oct 2026)

### Batch Processing
- The API does **not expose a dedicated “batch export” endpoint**, but batch workflows can be implemented by iterating over multiple design IDs and calling the export endpoint for each.  
- Export calls can be scripted to produce multiple PNG/PDF assets in parallel, enabling programmatic generation of campaign visuals at scale.  
  (Source: https://acenjr.github.io/canva-documentation | Oct 2026)

## Gaps
- Specific **batch‑processing limits, rate‑limit thresholds, and pricing tiers** for Enterprise are not publicly disclosed.  
- Details of **IP indemnification coverage** (e.g., per‑claim caps, covered IP types) for Enterprise are only partially documented.  
- No pre‑built **language‑specific SDKs** (e.g., Python, Java) are published; only the OpenAPI spec and starter kit are available for custom generation.  