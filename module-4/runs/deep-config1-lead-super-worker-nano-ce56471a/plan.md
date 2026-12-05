# Competitive Analysis Plan for Image Generation Service

## Subject
Our new image generation service (unspecified).

## Market
Image generation models/services for:
- Campaign visuals
- Social ads
- Web banners
- Product mockups

## Competitor Set Discovery
We will conduct a competitor-scout phase to enumerate relevant competitors in the image generation space targeting the above use cases. This will involve:
- Internet search for leading image generation APIs and platforms
- Review of industry reports, blogs, and forums (e.g., Hugging Face, Replicate, Stability AI, Midjourney, DALL-E, etc.)
- Identification of both established players and emerging startups
- Filtering for services offering commercial use, API access, and suitability for ad/marketing workflows

From the scout results, we will select **8 competitors** for deep-dive analysis based on relevance, market presence, and differentiation.

## Analysis Dimensions
Each selected competitor will be researched on the following dimensions:
1. **Pricing**: Subscription tiers, pay-as-you-go rates, free credits, enterprise custom pricing.
2. **Commercial-use and Indemnity Caveats**: License terms, allowed commercial applications, indemnification policies, copyright considerations, any restrictions on generated content.
3. **Workflow/API Fit**: API documentation quality, SDK availability, integration ease, supported input/output formats, rate limits, latency, customization options (e.g., fine-tuning, prompt engineering), batch processing, and compatibility with common ad production tools (e.g., Photoshop plugins, CI/CD pipelines).

## Process
1. **Competitor Scout** (Days 1-2):
   - Run targeted searches to compile a list of potential competitors.
   - Record findings in a temporary scout log.
   - Select top 8 competitors based on predefined criteria.

2. **Deep Dive Research** (Days 3-5):
   - Assign each competitor to a researcher (or researcher will handle multiple if needed).
   - Each researcher investigates their assigned competitor across the three dimensions.
   - Researchers write their findings to a unique markdown file named `competitor_<name>.md` (e.g., `competitor_midjourney.md`).

3. **Synthesis** (Day 6):
   - Consolidate individual competitor files into a comparative analysis.
   - Create a summary matrix highlighting strengths, weaknesses, and gaps.
   - Draft recommendations for positioning our service.

4. **Review & Finalization** (Day 7):
   - Internal review of the analysis.
   - Incorporate feedback.
   - Finalize the report.

## Deliverables
- Scout log (raw list of competitors).
- Eight competitor research files (`competitor_*.md`).
- Comparative analysis matrix (in `analysis_matrix.md` or similar).
- Final competitive analysis report (`competitive_analysis_report.md`).
- This plan (`plan.md`).

## Storage
All files will be stored in the current working directory under clear naming conventions.

## Notes
- Ensure all research respects copyright and uses publicly available information.
- Cite sources where applicable.
- Maintain confidentiality of any proprietary information accessed.