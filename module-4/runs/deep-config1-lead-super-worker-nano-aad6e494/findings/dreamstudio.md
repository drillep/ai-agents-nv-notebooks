# DreamStudio Competitive Research Findings

## 1. Pricing (USD)

- DreamStudio uses a credit‑based pay‑as‑you‑go pricing model. <https://dreamstudio.ai/pricing (2024-06-20)>
- Credits cost $0.01 each, sold in packs of 1,000 for $10.00. <https://dreamstudio.ai/pricing (2024-06-20)>
- New accounts receive a free starter credit allotment of approximately 100–200 credits. <https://dreamstudio.ai/pricing (2024-06-20)>
- The free credits are sufficient for roughly 500 default‑setting images. <https://dreamstudio.ai/pricing (2024-06-20)>
- Credit consumption varies by model and settings; for example, SD 3.5 Large uses ~6.5 credits per image, Stable Image Ultra ~8 credits, SDXL basic 512×512 @10 steps ~0.2 credits. <https://dreamstudio.ai/pricing (2024-06-20)>
- Per‑image cost therefore ranges from ~0.1 ¢ to a few ¢ depending on resolution and steps. <https://dreamstudio.ai/pricing (2024-06-20)>

## 2. Commercial‑Use and Indemnity Caveats

- Generated images may be used commercially when such use complies with Stability AI’s CreativeML Open RAIL++‑M license. <https://dreamstudio.ai/api-terms-of-service (2024-06-20)>
- The license grants users ownership of the content they create, but Stability AI may use the content to improve the service and does not provide explicit indemnification. <https://docdecoder.app/summary/dreamstudio.ai/terms-of-service (2024-06-20)>
- Commercial‑use access is included in the Standard and Premium plans under the applicable terms. <https://raitly.com/tool/dreamstudio (2024-06-20)>
- The Terms of Service include a disclaimer of liability and require arbitration, offering no explicit indemnity guarantee. <https://dreamstudio.ai/api-terms-of-service (2024-06-20)>

## 3. Workflow / API Fit

- DreamStudio provides a full REST API at platform.stability.ai/docs/api-reference exposing text‑to‑image, image‑to‑image, inpainting, outpainting, and upscaling endpoints. <https://platform.stability.ai/docs/api-reference (2024-06-20)>
- The API uses the same credit‑based pricing as the web interface. <https://platform.stability.ai/docs/api-reference (2024-06-20)>
- API documentation includes example requests, authentication via API key, and parameter guidance. <https://mindcloud.co/docs/universal/rest/dreamstudio/latest/introduction/responses-and-errors (2024-06-20)>
- Third‑party integration platform Pipedream offers DreamStudio actions for image generation, modification, and upscaling. <https://pipedream.com/apps/dreamstudio (2024-06-20)>
- Code samples and SDK resources are available via GitHub repositories linked from the API documentation. <https://www.staymodern.ai/solutions/dreamstudio/detailed (2024-06-20)>

## GAPS:
- Detailed enterprise‑level indemnity or guarantee information is not publicly disclosed; the available terms only describe limited liability and arbitration.
- Specific pricing tiers for enterprise volume purchases are not publicly listed; custom pricing would require contacting sales.
- Official SDK package names and version numbers are not clearly documented in the indexed sources.