# OpenAI DALL·E Competitor Research Findings

## Pricing (USD)

- $15 for 115 credits (≈ $0.032 per image) – https://openai.com/index/dall-e-now-available-in-beta (2023-04-06).
- $0.040 per image (1024×1024, Standard quality) – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- $0.080 per image (1024×1792 or 1792×1024, Standard quality) – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- $0.080 per image (1024×1024, HD quality) – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- $0.120 per image (1024×1792 or 1792×1024, HD quality) – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- $0.02 per image (1024×1024, DALL·E 2) – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- $0.018 per image (512×512, DALL·E 2) – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- $0.016 per image (256×256, DALL·E 2) – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).

## Commercial Use & Indemnity

- The generated output is owned by the user, who may use it for commercial purposes such as selling merchandise, books, or ads, subject to compliance with OpenAI’s Terms – https://community.openai.com/t/can-i-sell-images-that-dall-e-created/595044 (unknown).
- OpenAI assigns all rights to the output to the user, allowing reprint, sale, and merchandise, regardless of whether the output was generated with a free or paid credit – https://community.openai.com/t/can-we-allow-users-to-download-images-generated-by-dall-e-3-from-our-app/740192 (unknown).
- Users are responsible for ensuring that their use does not violate applicable law or OpenAI policies; no explicit indemnification or warranty is provided by OpenAI – https://community.openai.com/t/commercial-use-of-dall-e-output/23140 (unknown).

## Workflow / API Fit

- Image generation is accessible via the REST endpoint `/v1/images/generations` and is documented at https://developers.openai.com/api/docs/models/dall-e-3 (unknown).
- The API supports the `n` parameter to request multiple images (up to 10) per request for DALL·E 2, and returns four images per generation for DALL·E 3 – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- Parameters include `size`, `quality` (low/medium/high), and `style` options, with corresponding price adjustments – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- Official Python client library enables integration; sample code shows prompt construction, user ID tagging, and saving images – https://community.openai.com/t/howto-use-the-new-python-library-to-call-api-dall-e-and-save-and-display-images/495741 (2023-07-31).
- UI for direct usage includes “Variations” and “Edit” functions, allowing batch generation of related images – https://openai.com/index/dall-e-now-available-in-beta (2023-04-06).
- Batch processing beyond per‑request multi‑image output requires client‑side orchestration; no dedicated batch API is advertised – https://developers.openai.com/api/docs/models/dall-e-3 (unknown).

GAPS:
- Detailed indemnification or liability coverage terms are not publicly disclosed.
- Exact US pricing page URL beyond the beta announcement blog post is not separately listed.