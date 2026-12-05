# Competitive Analysis Plan

## Subject
New image generation service (to be launched) targeting campaign visuals, social ads, web banners, and product mockups.

## Market / Category
AI-powered image generation models and services, including API providers, creative-suite tools, and stock-photo generators, suitable for marketing and advertising visuals.

## Buyer / Segment
Marketing teams, advertisers, designers, and businesses needing ready-to-use visuals for campaigns, social media, web banners, and product mockups.

## Competitor Set (as identified by scout)
1. Midjourney – https://www.midjourney.com
2. Adobe Firefly – https://firefly.adobe.com
3. Canva AI Image Generator – https://www.canva.com/ai-image-generator/
4. DALL·E 3 (Bing Image Creator) – https://www.bing.com/images/create
5. Jasper Art – https://www.jasperai.com/art
6. DreamStudio – https://dreamstudio.ai
7. DeepAI – https://deepai.org/machine-learning-model/text2img
8. Dream by Wombo – https://wombo.art

## Comparison Dimensions (identical for all researchers)
- Pricing (USD, from vendor's US pricing page, with date)
- Commercial-use and indemnity caveats (with citation)
- Workflow / API fit (description of how the service integrates into typical marketing creative workflows, availability of API, SDKs, plugins, etc.)

## Ownership
Each competitor will be researched by a dedicated competitor-researcher subagent, with findings stored in individual files under `findings/`:
- findings/midjourney.md
- findings/adobefirefly.md
- findings/canva.md
- findings/dalle3.md
- findings/jasperart.md
- findings/dreamstudio.md
- findings/deepai.md
- findings/dreambywombo.md

## Process
1. Run competitor-scout (already done) to generate list.
2. Deploy 8 competitor-researcher agents in parallel, each assigned one competitor and the dimensions above.
3. Assess findings for completeness; if any gaps, redispatch affected agents.
4. Synthesize findings into notes.md, select top-3 competitors based on overall suitability for the stated use cases (campaign visuals, social ads, web banners, product mockups).
5. Fact-check draft.
6. Output final report limited to top-3 competitors with requested details.
