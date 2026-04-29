---
name: OpenAPI Extractor Protocol
description: Strategy and workflow for extracting raw OpenAPI/Swagger specifications from React SPAs and Developer Portals, bypassing naive HTML scraping.
---

# OpenAPI Extractor Protocol

## Overview
When tasked with downloading or reading API documentation from modern developer portals (which are often React Single-Page Applications), naive HTML scraping (e.g., `curl`, `wget`, or DOM parsing) will fail because the documentation is loaded dynamically via JavaScript.

This skill provides the mandatory protocol for extracting the underlying "Ground Truth" data: the OpenAPI (Swagger) JSON or YAML specification file.

## Why OpenAPI JSON?
1. **Zero Data Loss:** It contains 100% of the API structure (endpoints, schemas, parameters, errors).
2. **AI-Native:** AI agents process structured JSON specs significantly better than HTML or Markdown.
3. **Bypasses UI:** Avoids hallucination risks associated with poorly formatted DOM extraction.

## When to use this skill
- The user asks you to "scrape", "download", or "read" API documentation from a URL.
- The target URL is a React SPA or uses a modern documentation viewer (Swagger UI, Redoc, Stoplight, ReadMe).
- Previous scraping attempts returned empty HTML (`<div id="root">`) or incomplete data.

## Execution Workflow

### Step 1: Do Not Scrape HTML
Never attempt to scrape the DOM or use `read_url_content` on SPA documentation portals, as it will likely return incomplete scaffolding.

### Step 2: Use the Browser Subagent for Network Interception
To find the hidden API specification, you must intercept the background network requests.

Invoke the `browser_subagent` tool with the following task instructions:
> "Navigate to [DOCUMENTATION_URL]. This is a React SPA that renders API documentation. Open the Developer Tools (Network tab). Look for the underlying OpenAPI/Swagger JSON or YAML specification file being fetched. Filter for requests ending in `.json`, `.yaml`, or containing `swagger` / `openapi` / `docs` in the path. Your goal is to find the direct backend URL(s) to the API definition. Return the URLs."

### Step 3: Download the Specification
Once the `browser_subagent` returns the direct JSON/YAML URLs:
1. Use the `run_command` tool to execute `curl -s -o [FILENAME].json "[API_URL]"`.
2. Save the files into a dedicated directory (e.g., `docs/api_specs/`).

### Step 4: Verification
Confirm the downloaded file is a valid OpenAPI specification by checking the first few lines for `"openapi": "3.x.x"` or `"swagger": "2.0"`.

## Fallback: Playwright Interception
If the `browser_subagent` cannot be used, execute a Node.js script using Playwright to intercept the network traffic:

```javascript
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  page.on('response', async response => {
    const url = response.url();
    if (url.includes('.json') || url.includes('swagger') || url.includes('openapi')) {
      console.log(`[FOUND SPEC]: ${url}`);
    }
  });
  await page.goto('[DOCUMENTATION_URL]', { waitUntil: 'networkidle' });
  await browser.close();
})();
```
