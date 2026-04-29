# OpenAPI Extractor Protocol (Antigravity Skill)

An AI Agent Skill designed to stop agents from writing brittle HTML DOM scrapers when tasked with reading API documentation. 

Modern developer portals (Swagger UI, Redoc, Stoplight) are often React Single-Page Applications (SPAs). When an AI tries to scrape them using `curl` or `read_url_content`, it usually gets an empty `<div id="root">`, causing the agent to either fail or hallucinate API endpoints.

This skill trains the agent to act like a systems engineer: **bypass the UI entirely and use network interception to extract the underlying OpenAPI/Swagger JSON or YAML specification.**

## Why this matters
- **Zero Hallucination:** Agents get the 100% accurate, machine-readable JSON specification.
- **AI-Native:** JSON/YAML is significantly easier for an LLM to parse than DOM trees or Markdown.
- **Universal Application:** Works on almost any modern API developer portal.

## Installation

```bash
npx skills add nader443/openapi-extractor-skill
```

## How to use it
Just tell your agent:
> "Use the openapi-extractor skill to download the API documentation from [URL]"

The agent will automatically deploy a headless browser (or Playwright script), intercept the XHR/fetch requests, locate the Swagger `.json` file, and download it for perfect context.
