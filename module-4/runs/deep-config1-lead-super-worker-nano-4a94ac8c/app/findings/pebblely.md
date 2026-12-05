# Pebblely Competitive Research Findings

## 1. Pricing (USD)

- **Lite plan**: $9 per month for 30 images. [Source: https://www.usagepricing.com/blueprint/pebblely (Nov 9, 2026)](https://www.usagepricing.com/blueprint/pebblely)
- **Basic plan**: $19 per month for 200 images. [Source: https://www.usagepricing.com/blueprint/pebblely (Nov 9, 2026)](https://www.usagepricing.com/blueprint/pebblely)
- **Pro plan**: $39 per month for 500 images. [Source: https://www.usagepricing.com/blueprint/pebblely (Nov 9, 2026)](https://www.usagepricing.com/blueprint/pebblely)
- **Annual billing discount**: effective $7.5/mo (Lite), $15/mo (Basic), $32/mo (Pro). [Source: https://www.usagepricing.com/blueprint/pebblely (Nov 9, 2026)](https://www.usagepricing.com/blueprint/pebblely)
- **Free tier**: No permanent free tier; previously offered a free tier (40 images) which was removed in 2026. [Source: https://www.usagepricing.com/blueprint/pebblely (Nov 9, 2026)](https://www.usagepricing.com/blueprint/pebblely)
- **Free trial / freemium**: Pebblely offers a free version to try the service before purchase, but no permanent free plan. [Source: https://pebblely.com/terms (Nov 9, 2026)](https://pebblely.com/terms)

## 2. Commercial‑Use and Indemnity Caveats

- **Commercial usage rights**: Generated images are owned by the subscriber and may be used commercially. [Source: https://pebblely.com/terms (Nov 9, 2026)](https://pebblely.com/terms)
- **Liability limitation**: The Terms of Service cap Pebblely’s liability at the amount paid and require users to hold Pebblely harmless from indirect, consequential, or third‑party claims, including IP infringement. [Source: https://pebblely.com/terms (Nov 9, 2026)](https://pebblely.com/terms)
- **Indemnification scope**: The TOS does not provide explicit IP indemnification for users; liability for IP claims is limited to fees paid. [Source: https://pebblely.com/terms (Nov 9, 2026)](https://pebblely.com/terms)
- **Comparison note**: Independent analysis describes Pebblely’s commercial indemnification as “Basic” versus “Full” indemnification offered by Adobe Firefly. [Source: https://www.rewarx.com/blogs/pebblely-vs-adobe-firefly-ai-product-photography (Nov 2026)](https://www.rewarx.com/blogs/pebblely-vs-adobe-firefly-ai-product-photography)
- **Data policy**: No publicly available Data Processing Agreement (DPA) or explicit GDPR statements; privacy policy mentions collection of product images but does not detail training use. [Source: https://aifoxx.com/trust/pebblely (Nov 2026)](https://aifoxx.com/trust/pebblely)

## 3. Workflow / API Fit

### 3.1 Ease of Integration
- **Low learning curve**: Users can start generating images within ~15 minutes. [Source: https://www.rewarx.com/blogs/pebblely-vs-adobe-firefly-ai-product-photography (Nov 2026)](https://www.rewarx.com/blogs/pebblely-vs-adobe-firefly-ai-product-photography)
- **Web UI**: Non‑technical users can create images via prompts, reference images, and background selection. [Source: https://www.softwaresuggest.com/pebblely (Nov 2026)](https://www.softwaresuggest.com/pebblely)

### 3.2 API Availability & SDKs
- **REST API**: Provides programmatic access to background creation, background removal, and bulk image generation. [Source: https://apis.io/apis/pebblely/pebblely (Nov 2026)](https://apis.io/apis/pebblely/pebblely)
- **Authentication**: Requires an `X-Pebblely-Access-Token` header; server‑side calls recommended to avoid CORS errors. [Source: https://www.nemovideo.com/alternative/pebblely (Nov 2026)](https://www.nemovideo.com/alternative/pebblely)
- **Rate limit**: Default limit is 1 query per second. [Source: https://www.nemovideo.com/alternative/pebblely (Nov 2026)](https://www.nemovideo.com/alternative/pebblely)
- **Free credits**: New API accounts receive 20 free credits; enterprise volume pricing available for >100k images/month. [Source: https://www.nemovideo.com/alternative/pebblely (Nov 2026)](https://www.nemovideo.com/alternative/pebblely)
- **Documentation**: API docs hosted at `pebblely.com/docs`. [Source: https://www.nemovideo.com/alternative/pebblely (Nov 2026)](https://www.nemovideo.com/alternative/pebblely)
- **SDKs**: No public SDKs or client libraries mentioned in reviewed sources; integration requires direct HTTP calls. [Source: https://apis.io/apis/pebblely/pebblely (Nov 2026)](https://apis.io/apis/pebblely/pebblely)

### 3.3 Batch Processing & UI Features
- **Bulk processing**: API supports bulk image generation and background removal across multiple images. [Source: https://www.nemovideo.com/alternative/pebblely (Nov 2026)](https://www.nemovideo.com/alternative/pebblely)
- **Background options**: Over 40 background themes available; custom prompts and reference image uploads supported. [Source: https://www.softwaresuggest.com/pebblely (Nov 2026)](https://www.softwaresuggest.com/pebblely)

## 4. GAPS

- Detailed enterprise pricing tiers beyond “volume pricing” not found.
- Explicit IP indemnification language (e.g., coverage for third‑party IP claims) is not clearly disclosed.
- Availability of official SDKs or client libraries is unconfirmed.
- Specific SLA or uptime guarantees for the API are not publicly stated.
- Clarity on whether the free “trial” version grants full commercial usage rights is ambiguous.