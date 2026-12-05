Okay, I understand. I will act as the lead agent for a competitive research system, focusing on image generation services. I will not rely on pre-existing knowledge and will delegate research to subagents, synthesizing their findings into a final report. I will adhere strictly to the operating rules, especially regarding sourcing and avoiding unsupported claims.

Here's my plan:

**1. PLAN**

*   **SUBJECT:** New image generation service (unnamed, but implied to be a competitor in the image generation market)
*   **MARKET/CATEGORY:** Image generation - specifically for campaign visuals, social ads, web banners, and product mockups. Target buyer is marketing/creative professionals and businesses.
*   **COMPETITOR SET:** Initially unknown. I will dispatch a competitor scout to identify potential competitors. Based on the request for "at least 8 competitors" I will aim to identify a set of 8-10 for initial research. I will then narrow down to the top 3 for detailed analysis.
*   **DIMENSIONS:**
    *   Pricing (USD, US pricing page)
    *   Commercial-use caveats (with citation)
    *   Indemnity caveats (with citation)
    *   Workflow / API fit

**2. DISCOVER**

I will dispatch a competitor scout to identify relevant competitors.

```tool_code
task(agent="competitor-scout", instruction="Identify the top 10 image generation models and services, including API providers, creative-suite tools, and stock-photo generators that could help provide campaign visuals, social ads, web banners, and product mockups.  Focus on tools actively marketed to businesses and professionals. Return a numbered list with a one-sentence description of each. Do not evaluate them, just list them.", output_file="competitor_list.md")
```

**3. DELEGATE**

(This step will be executed *after* the competitor scout returns its list. I will then create the tasks for the competitor researchers.)
