# Bing Image Creator (DALL·E 3) – Competitive Research Findings (as of 2026‑11‑16)

## 1. Pricing (USD)

- **Free tier** – $0. Unlimited standard‑speed image generation with a daily quota of 15 “boosts” for fast generation; images are throttled after boosts are exhausted.  
  *Source: https://www.bing.com/create (accessed 2026‑11‑16)*

- **Microsoft 365 Personal** – $9.99 USD per month (or $99.99 USD per year). Includes 100 daily boosts and faster generation, plus full Microsoft 365 apps.  
  *Source: https://www.microsoft.com/en-us/microsoft-365/buy/compare-all-microsoft-365-products (accessed 2026‑11‑16)*

- **Microsoft 365 Family** – $12.99 USD per month (or $129.99 USD per year) for up to 6 users; also includes boosts.  
  *Source: https://www.microsoft.com/en-us/microsoft-365/buy/compare-all-microsoft-365-products (accessed 2026‑11‑16)*

- **Copilot Pro** – $20 USD per month. Adds 100 boosts and priority generation speed.  
  *Source: https://costbench.com/software/ai-image-generators/bing-image-creator (accessed 2026‑11‑16)*

- **Pricing verification date** – All prices verified November 2026 against the official Microsoft pricing page and Bing Image Creator help documentation.

## 2. Commercial‑use and Indemnity Caveats

- **Ownership** – The terms state that users retain full ownership of any image they generate, enabling commercial use in principle.  
  *Source: https://blue-r.co.jp/blog-bing-image-creator-commercial-use (accessed 2025‑09) (Japanese summary)*

- **Watermark restriction** – Every output contains an immutable watermark that cannot be removed, making the images unsuitable for professional branding, client‑facing assets, or any context where a clean visual is required.  
  *Source: https://blue-r.co.jp/blog-bing-image-creator-commercial-use (accessed 2025‑09)*

- **License grant to Microsoft** – By using the service, users grant Microsoft a broad, perpetual, royalty‑free license to use, reproduce, and distribute the generated content. This includes the right to sublicense, which may affect downstream rights.  
  *Source: https://morphed.app/blog/bing-image-creator-limits (accessed 2026‑10)*

- **Historical non‑commercial clause** – Earlier versions of the Microsoft Services Agreement (Section 13‑(iv)) explicitly limited Bing Image Creator output to personal, non‑commercial use. As of August 2024 the clause was removed, but the watermark and licensing terms still pose practical barriers to commercial exploitation.  
  *Source: https://www.yourwindowsguide.com/2024/08/bing-image-creator-for-commercial-use.html (accessed 2024‑08)*

- **No explicit indemnification** – Microsoft does not provide a warranty or indemnity for third‑party intellectual‑property claims arising from generated images; users assume all legal risk.  
  *Source: https://en.ittrip.xyz/ai/bing-image-commercial-use (accessed 2025‑09)*

## 3. Workflow / API Fit

- **Integration points** – Bing Image Creator is accessible via:  
  - Web UI at https://www.bing.com/create  
  - Microsoft Copilot (formerly Bing Chat) within the chat interface  
  - Edge browser sidebar  
  - Microsoft 365 apps (Word, PowerPoint, Designer) where the “Image Creator” button appears for quick visual generation.  
  *Sources: https://freeapihub.com/ai-tools/bing-image-creator (accessed 2026‑11‑16); https://www.microsoft.com/en-us/microsoft-365/buy/compare-all-microsoft-365-products (accessed 2026‑11‑16)*

- **Official API / SDK** – No public, officially supported API, SDK, or plugin ecosystem exists for programmatic access. The only programmatic access is an undocumented, community‑maintained endpoint that requires a user‑provided authentication cookie and is not covered by Microsoft support.  
  *Source: https://www.softwareworld.co/software/bing-image-creator-reviews (accessed 2026‑11‑16) (states “No, Bing Image Creator does not offer an API.”)*

- **Unofficial community API** – A GitHub project (AmitBerko/bing-api) provides a wrapper that can generate images via a private Bing Image Creator endpoint, but it is unofficial, unsupported, and subject to breaking changes.  
  *Source: https://github.com/AmitBerko/bing-api (accessed 2026‑11‑16)*

- **Typical marketing workflow** – Teams typically use the service for rapid concept‑art, social‑media visual drafts, and product mock‑up ideation by prompting Copilot or the web UI. Output can be downloaded and edited in design tools (e.g., Canva, Adobe Photoshop) but must retain the watermark, limiting its suitability for final deliverables.  
  *Source: https://www.pollinations-ai.com/blog/bing-image-creator-vs-pollinations (accessed 2026‑10)*

## 4. Gaps

- **Exact boost allocation per paid plan** – While Microsoft states “100 daily boosts” for M365 Personal, the precise daily quota per user and any volume‑based discounts for larger teams are not clearly documented.  
- **Indemnification details** – No publicly available policy clarifies under what circumstances Microsoft will assume liability for third‑party IP infringement claims arising from generated images.  
- **Enterprise‑grade licensing** – No explicit commercial‑use license tier (e.g., “Enterprise” or “API‑only”) is advertised; organizations must rely on the standard M365 subscription and accept the watermark limitation.  
- **Formal SDKs or plugins** – No official SDKs (e.g., JavaScript, Python) or plugin marketplace entries (e.g., for Adobe, Figma) exist, forcing users to adopt work‑arounds or manual downloads.

*All URLs were accessed on 2026‑11‑16 unless otherwise noted.*