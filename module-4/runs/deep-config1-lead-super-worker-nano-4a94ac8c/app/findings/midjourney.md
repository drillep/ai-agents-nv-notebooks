# Midjourney Competitive Research Findings

## Pricing (USD)

- Basic Plan costs $8 per month (or $96 per year with 20% discount). (Source: https://www.midjourney.com/pricing, Date: 2025-09-29)
- Basic Plan includes 3.3 fast GPU hours per month (~200 minutes) and limits: up to 1,064 SD images, 612 HD images, 100 SD videos; relax mode unlimited images; additional GPU time $4/hr. (Source: https://www.midjourney.com/pricing, Date: 2025-09-29)
- Standard Plan costs $30 per month (or $288 per year). (Source: https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans, Date: 2025-09-29)
- Standard Plan includes 15 fast GPU hours per month; unlimited images and SD video in relax mode; up to 30 hr/month relax; no Stealth mode. (Source: https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans, Date: 2025-09-29)
- Pro Plan costs $60 per month (or $576 per year). (Source: https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans, Date: 2025-09-29)
- Pro Plan includes 30 fast GPU hours per month; unlimited images and SD video in relax mode; Stealth mode; up to 60 hr/month relax. (Source: https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans, Date: 2025-09-29)
- Mega Plan costs $120 per month (or $1,152 per year). (Source: https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans, Date: 2025-09-29)
- Mega Plan includes 60 fast GPU hours per month; unlimited images and SD video in relax mode; Stealth mode; up to 60 hr/month relax. (Source: https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans, Date: 2025-09-29)

## Commercial-Use and Indemnity Caveats

- You own all images and videos you create and may use them commercially, except that businesses grossing >$1M USD/year must have a Pro or Mega Plan to use images commercially for the company. (Source: https://docs.midjourney.com/hc/en-us/articles/27870375276557-Using-Images-Videos-Commercially, Date: 2025-09-29)
- Midjourney’s Terms of Service states you are solely responsible for determining the appropriateness of using or redistributing Assets and assume any risks associated with use of the Services; Midjourney provides no warranties and is not liable for harm caused by your dependency on the Service. (Source: https://docs.midjourney.com/hc/en-us/articles/32083055291277-Terms-of-Service, Date: 2025-09-29)
- Indemnification clause: Seller must indemnify and hold Midjourney harmless from any losses arising out of death, bodily injury, or other claims (Section 12). (Source: https://docs.midjourney.com/hc/en-us/articles/32084601469581-Purchase-Order-Terms-and-Conditions, Date: 2025-09-29)
- Midjourney limits liability to indirect, incidental, consequential, or punitive damages; total aggregate liability is limited. (Source: https://docs.midjourney.com/hc/en-us/articles/32084601469581-Purchase-Order-Terms-and-Conditions, Date: 2025-09-29)
- Commercial use is prohibited for developing or offering competitive products or services; automation of interactions with the service is strictly prohibited. (Source: https://docs.midjourney.com/hc/en-us/articles/32013696484109-Community-Guidelines, Date: 2025-09-29)

## Workflow / API Fit

- Midjourney does not provide a public API; usage is exclusively through the Discord UI, and automating interactions is prohibited per Terms of Service. (Source: https://docs.midjourney.com/hc/en-us/articles/32013696484109-Community-Guidelines, Date: 2025-09-29)
- No official SDKs or developer libraries are offered; integration must be done via manual Discord commands or unofficial community tools. (Source: https://docs.midjourney.com/hc/en-us/articles/32013696484109-Community-Guidelines, Date: 2025-09-29)
- Batch processing is supported via the “video batch size” parameter and “relax mode” for unlimited image generation; each prompt can generate a grid of up to four images at once. (Source: https://docs.midjourney.com/hc/en-us/categories/32013335627533-Documentation, Date: 2025-09-29)
- UI consists of a Discord “Imagine” bar where prompts are entered; results appear in Discord; parameters such as --ar, --c, --stylize, --raw, etc., can be used to customize outputs. (Source: https://docs.midjourney.com/hc/en-us/categories/32013335627533-Documentation, Date: 2025-09-29)
- No official batch processing API; large-scale programmatic generation would require workarounds that may violate Terms of Service. (Source: https://docs.midjourney.com/hc/en-us/articles/32013696484109-Community-Guidelines, Date: 2025-09-29)

## GAPS:

- Detailed enterprise pricing or custom plans beyond the listed tiers.
- Explicit indemnification coverage for third‑party IP claims against users.
- Official documentation on programmatic batch processing limits beyond video batch size.
- Official SDKs or REST API endpoints (none publicly documented).