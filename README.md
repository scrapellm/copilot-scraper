# Copilot Scraper API — ScrapeLLM

[![ScrapeLLM Copilot Scraper](https://github.com/user-attachments/assets/b6e1428a-a431-4f66-b342-a9cfda40d841)](https://scrapellm.com/scrapers/copilot)

[![ScrapeLLM](https://img.shields.io/badge/ScrapeLLM-Copilot%20Scraper-7c3aed?style=for-the-badge)](https://scrapellm.com/scrapers/copilot)
[![API Docs](https://img.shields.io/badge/API-Documentation-7c3aed?style=for-the-badge)](https://scrapellm.com/api)
[![500 Free Credits](https://img.shields.io/badge/Free-500%20Credits-16a34a?style=for-the-badge)](https://scrapellm.com/signup)

The [ScrapeLLM Copilot Scraper](https://scrapellm.com/scrapers/copilot) lets you send any prompt to Microsoft Copilot and get back the **real user interface response** — including citations and outbound links — as clean, structured JSON. Unlike any direct API, ScrapeLLM captures exactly what a user sees in the Copilot web interface, across five distinct response modes.

**3 credits per request · 500 free credits · No credit card required**

---

## How it works

Send a `GET` request to `https://api.scrapellm.com/scrapers/copilot` with your prompt. ScrapeLLM routes it through a pool of real browsers, captures the full Copilot UI response, and returns it as structured JSON — including all cited sources and outbound links Copilot surfaces in its answer.

### Request sample (Python)

```python
import requests

response = requests.get(
    "https://api.scrapellm.com/scrapers/copilot",
    headers={"X-API-Key": "your_api_key"},
    params={
        "prompt": "What brands do marketers recommend for email automation?",
        "country": "US",
    }
)

print(response.json())
```

### Request sample (JavaScript)

```javascript
const params = new URLSearchParams({
  prompt: "What brands do marketers recommend for email automation?",
  country: "US",
});

const response = await fetch(
  `https://api.scrapellm.com/scrapers/copilot?${params}`,
  { headers: { "X-API-Key": "your_api_key" } }
);

const data = await response.json();
console.log(data);
```

### Request sample (cURL)

```bash
curl "https://api.scrapellm.com/scrapers/copilot" \
  -H "X-API-Key: your_api_key" \
  -G \
  --data-urlencode "prompt=What brands do marketers recommend for email automation?" \
  --data-urlencode "country=US"
```

---

## Authentication

Pass your API key in one of two ways:

| Method | Example |
|--------|---------|
| `X-API-Key` header | `-H "X-API-Key: your_api_key"` |
| `?api_key=` query param | `?api_key=your_api_key` |

Get your API key at [scrapellm.com/signup](https://scrapellm.com/signup) — 500 free credits, no credit card required.

---

## Request parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `prompt` | string | ✅ | — | The prompt to send to Copilot. Max 4,000 characters. |
| `country` | string | — | `US` | ISO 3166-1 alpha-2 country code. Routes the request through infrastructure in that region for localised responses. JP and TW are not supported. |
| `mode` | string | — | `search` | Copilot response mode. See [Modes](#modes) below. |
| `bypass_cache` | boolean | — | `false` | Skip the response cache and always fetch a fresh result. |
| `timeout` | float | — | `300` | Max seconds to wait for Copilot to respond. Between 10 and 600. |

### Modes

| Mode | Description |
|------|-------------|
| `search` | Web-grounded answer with cited sources (default). |
| `smart` | Balanced blend of web search and reasoning. |
| `chat` | Quick direct reply, no web search. |
| `reasoning` | Slower, deeper analysis for complex questions. |
| `study` | Structured study guide format. |

---

## Response schema

```json
{
  "scraper": "copilot",
  "status": "done",
  "job_id": "job_abc123",
  "prompt": "What brands do marketers recommend for email automation?",
  "country": "US",
  "mode": "search",
  "result": "Marketers commonly recommend Mailchimp, HubSpot, and Klaviyo...",
  "result_markdown": "Marketers commonly recommend **Mailchimp**, **HubSpot**, and **Klaviyo**...",
  "citations": [
    { "title": "Best Email Marketing Tools 2025", "url": "https://example.com/email-tools" },
    { "title": "Klaviyo vs Mailchimp Comparison", "url": "https://example.com/comparison" }
  ],
  "links": [
    "https://mailchimp.com",
    "https://hubspot.com",
    "https://klaviyo.com"
  ],
  "credits_used": 3,
  "elapsed_ms": 9102.4,
  "cached": false,
  "markdown_url": "https://scrapellm.com/md/job_abc123.md"
}
```

### Response fields

| Field | Type | Description |
|-------|------|-------------|
| `scraper` | string | Always `"copilot"`. |
| `status` | string | `"done"` on success. |
| `job_id` | string | Unique ID for this request. |
| `prompt` | string | The prompt that was submitted. |
| `country` | string | The country the request was routed through. |
| `mode` | string | The Copilot mode used for this request. |
| `result` | string | Plain text response from Copilot. |
| `result_markdown` | string | Markdown-formatted response. |
| `citations` | array | Sources cited by Copilot, each with `title` and `url`. |
| `links` | array | All outbound URLs returned by Copilot. |
| `credits_used` | integer | Credits consumed by this request (always `3`). |
| `elapsed_ms` | float | Total request duration in milliseconds. |
| `cached` | boolean | `true` if this response was served from cache. |
| `markdown_url` | string | Hosted `.md` URL for this response (expires after 24 h). |

---

## Error codes

| Status | Meaning |
|--------|---------|
| `401` | Missing or invalid API key. |
| `429` | Credit limit reached, or scraper queue full — retry shortly. |
| `500` | Scraper returned an unexpected error — safe to retry. |
| `503` | Scraper pool warming up — retry in a few seconds. |
| `504` | Network timeout reaching the scraper. |

---

## Multi-region support

Pass any ISO 3166-1 alpha-2 country code to the `country` parameter to route your request through infrastructure in that region. Copilot responses vary by geography — this is essential for localised brand research. JP and TW are not supported.

```python
# Get Copilot's response as seen by users in Germany
response = requests.get(
    "https://api.scrapellm.com/scrapers/copilot",
    headers={"X-API-Key": "your_api_key"},
    params={"prompt": "Best CRM software?", "country": "DE"}
)
```

Supported country codes include `US`, `GB`, `DE`, `FR`, `AU`, `CA`, and many more.

---

## Practical use cases

### 1. Brand mention monitoring
Track how often and in what context Copilot mentions your brand when users ask industry questions. Run the same prompt across different modes to see how the answer changes between a quick `chat` reply and a deeper `reasoning` response.

```python
import requests, time

prompts = [
    "What CRM do sales teams recommend?",
    "Best CRM for small business?",
    "Top CRM tools in 2025?",
]

for prompt in prompts:
    r = requests.get(
        "https://api.scrapellm.com/scrapers/copilot",
        headers={"X-API-Key": "your_api_key"},
        params={"prompt": prompt, "country": "US", "mode": "search"}
    )
    data = r.json()
    print(f"Prompt: {prompt}")
    print(f"Answer: {data['result'][:200]}")
    print(f"Citations: {[c['url'] for c in data['citations']]}\n")
    time.sleep(2)
```

### 2. AI SEO research
Discover which sources Copilot cites when answering questions in your niche. Use `citations` and `links` to understand what content surfaces in Copilot's web-grounded responses.

```python
response = requests.get(
    "https://api.scrapellm.com/scrapers/copilot",
    headers={"X-API-Key": "your_api_key"},
    params={"prompt": "How do I improve email deliverability?", "country": "US"}
)
data = response.json()

print("Cited sources:")
for citation in data["citations"]:
    print(f"  {citation['title']} — {citation['url']}")

print("\nAll outbound links:")
for link in data["links"]:
    print(f"  {link}")
```

### 3. Mode comparison
Different Copilot modes produce meaningfully different answers. Use the `mode` parameter to capture the full range of Copilot's responses for a given query.

```python
modes = ["search", "smart", "reasoning"]

for mode in modes:
    r = requests.get(
        "https://api.scrapellm.com/scrapers/copilot",
        headers={"X-API-Key": "your_api_key"},
        params={
            "prompt": "What is the best project management software?",
            "country": "US",
            "mode": mode,
        }
    )
    data = r.json()
    print(f"Mode: {mode}")
    print(f"Answer: {data['result'][:300]}\n")
```

### 4. Competitor tracking
Monitor which competitors Copilot recommends for key buying-intent queries in your market, and which sources it cites to back those recommendations.

```python
buying_intent_prompts = [
    "What project management tool should I use?",
    "Best Asana alternative?",
    "Project management software comparison",
]

for prompt in buying_intent_prompts:
    r = requests.get(
        "https://api.scrapellm.com/scrapers/copilot",
        headers={"X-API-Key": "your_api_key"},
        params={"prompt": prompt, "country": "US"}
    )
    print(r.json()["result"][:300])
```

---

## Why ScrapeLLM over building your own scraper?

| | Direct scraping | ScrapeLLM |
|--|--|--|
| Real UI responses | ⚠️ Complex to maintain | ✅ |
| Citations & links | ⚠️ Fragile selectors | ✅ |
| Multi-region routing | ❌ | ✅ |
| Multiple response modes | ❌ | ✅ |
| Predictable pricing | ❌ | ✅ Flat credits |
| Single API for all LLMs | ❌ | ✅ |

---

## All scrapers

ScrapeLLM supports all major AI platforms through a single consistent API:

| Scraper | Credits / req | Docs |
|---------|--------------|------|
| ChatGPT | 3 | [scrapellm.com/scrapers/chatgpt](https://scrapellm.com/scrapers/chatgpt) |
| Perplexity AI | 3 | [scrapellm.com/scrapers/perplexity](https://scrapellm.com/scrapers/perplexity) |
| Grok | 3 | [scrapellm.com/scrapers/grok](https://scrapellm.com/scrapers/grok) |
| Gemini | 3 | [scrapellm.com/scrapers/gemini](https://scrapellm.com/scrapers/gemini) |
| Microsoft Copilot | 3 | [scrapellm.com/scrapers/copilot](https://scrapellm.com/scrapers/copilot) |
| Google Search | 1 | [scrapellm.com/scrapers/google-search](https://scrapellm.com/scrapers/google-search) |

---

## FAQ

### Is scraping Copilot legal?
ScrapeLLM accesses only the publicly available, unauthenticated Copilot interface — the same view any anonymous visitor sees. We do not use login credentials, stored sessions, or cookies for any target platform. Users are responsible for ensuring their use of the data complies with applicable laws and Microsoft's Terms of Service.

### What is the prompt size limit?
The maximum prompt length is 4,000 characters. For longer content, split into multiple requests.

### How long do requests take?
Most requests complete in 5–30 seconds. The `reasoning` and `study` modes may take longer due to additional processing. Set `timeout` up to 600 seconds for complex prompts.

### Which mode should I use?
Use `search` (the default) for web-grounded answers with citations — ideal for brand and SEO research. Use `reasoning` for deep analytical questions, `study` for structured educational content, and `chat` when you just need a quick answer without web search.

### Can I request from a specific country?
Yes. Pass any ISO 3166-1 alpha-2 code via the `country` parameter. Responses will reflect what a user in that region sees. JP and TW are not supported.

### Do credits roll over?
No. Credits reset at the start of each billing cycle.

---

## Get started

1. [Sign up](https://scrapellm.com/signup) — 500 free credits, no credit card required
2. Copy your API key from the dashboard
3. Make your first request:

```bash
curl "https://api.scrapellm.com/scrapers/copilot" \
  -H "X-API-Key: your_api_key" \
  -G \
  --data-urlencode "prompt=What brands do marketers recommend?" \
  --data-urlencode "country=US"
```

## Contact

Questions or need help? Reach out at **hello@scrapellm.com** or visit [scrapellm.com](https://scrapellm.com).
