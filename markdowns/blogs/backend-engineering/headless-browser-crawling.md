---
title: "Crawling JavaScript-Rendered Sites with a Headless Browser"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 15
---

# Crawling JavaScript-Rendered Sites with a Headless Browser

## Learning Objectives
- Explain why a plain HTTP client fails to extract content from many modern websites
- Use a headless browser to render a page fully before extracting data from it
- Combine a headless browser with a crawling framework to do this at scale, respectfully and reliably

## Why This Matters
A plain HTTP GET request returns whatever HTML the server sent — for a huge share of modern websites, that's a nearly empty shell, with the actual content assembled afterward by JavaScript running in a browser. A simple HTTP client library has no JavaScript engine, so it never sees that content; it only sees the shell. Extracting data from these sites requires something that behaves like a real browser: fetches the page, executes its scripts, waits for the resulting content to appear, and only then hands you the fully rendered HTML.

## The Concept
A headless browser is a real browser engine (the same rendering engine behind a normal Chrome or Firefox window) running without a visible window, controllable by code. It loads a page exactly as a user's browser would — running JavaScript, firing network requests the page itself makes, waiting on conditions like "this element exists now" — and then exposes the resulting, fully-rendered DOM for extraction.

At small scale, driving a headless browser directly is enough. At the scale of crawling many pages across many sites, a dedicated crawling framework adds the pieces a hand-rolled script quickly needs anyway: a request queue with retry and backoff, duplicate-URL filtering, concurrency limits per domain, and respect for `robots.txt` and rate limits — so the crawl doesn't hammer a single target site and get blocked (or cause real harm to a site's infrastructure).

## Code Example
Consider a job board aggregator that needs to pull listings from partner sites whose job postings are rendered client-side after an initial page load.

```python
# Minimal headless-browser extraction for one page
import asyncio
from playwright.async_api import async_playwright


async def extract_job_listings(url: str) -> list[dict]:
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
        await page.goto(url, wait_until="networkidle")

        # Wait explicitly for the JS-rendered listing container to appear —
        # don't assume it's there just because navigation finished.
        await page.wait_for_selector(".job-listing-card", timeout=10_000)

        cards = await page.query_selector_all(".job-listing-card")
        listings = []
        for card in cards:
            title = await card.query_selector(".job-title")
            company = await card.query_selector(".company-name")
            listings.append({
                "title": (await title.inner_text()).strip() if title else None,
                "company": (await company.inner_text()).strip() if company else None,
            })

        await browser.close()
        return listings
```

At the scale of many partner sites, wiring the same rendering step into a crawling framework adds queueing, retries, and politeness controls without rewriting all of that by hand:

```python
# crawler.py — using a crawling framework's headless-browser integration
from crawlee.playwright_crawler import PlaywrightCrawler, PlaywrightCrawlingContext

crawler = PlaywrightCrawler(
    max_requests_per_crawl=500,
    max_concurrency=4,             # cap simultaneous pages, per-domain politeness
    headless=True,
)


@crawler.router.default_handler
async def handle_listing_page(context: PlaywrightCrawlingContext) -> None:
    await context.page.wait_for_selector(".job-listing-card", timeout=10_000)
    cards = await context.page.query_selector_all(".job-listing-card")

    for card in cards:
        title_el = await card.query_selector(".job-title")
        company_el = await card.query_selector(".company-name")
        await context.push_data({
            "url": context.request.url,
            "title": (await title_el.inner_text()).strip() if title_el else None,
            "company": (await company_el.inner_text()).strip() if company_el else None,
        })

    # Follow "next page" links discovered on this page, staying inside the crawl.
    await context.enqueue_links(selector="a.pagination-next")


async def main():
    await crawler.run(["https://partner-job-board.example/listings"])


if __name__ == "__main__":
    asyncio.run(main())
```

## Common Pitfalls
- Waiting only for page navigation to finish (`load` or `domcontentloaded`) instead of waiting for the specific element the data depends on, causing extraction to run before client-side rendering has actually populated the content.
- Running unconstrained concurrency against one target site, which looks like a denial-of-service attempt and often gets the crawler's IP blocked — respect `robots.txt` and set a sensible per-domain concurrency cap and delay.
- Not handling site structure changes gracefully — a missing selector should log and skip that item, not crash the entire crawl run.
- Ignoring a site's terms of service or robots directives; headless-browser crawling raises the stakes on doing this responsibly and legally, not just technically correctly.
- Forgetting to close browser contexts/pages, leaking memory over a long-running crawl across thousands of pages.

## Try It Yourself
Add exponential backoff and a maximum of three retries for pages that fail to render the expected selector within the timeout, logging the failed URL to a separate "needs review" list instead of silently dropping it after the final retry.

## Further Reading
- Playwright official documentation, "Page" and "Auto-waiting"
- Crawlee documentation (a crawling framework with first-class Playwright and Puppeteer integration)
- The Web Robots Pages, "robots.txt" specification, for the etiquette and legal baseline of automated crawling

## Key Takeaways
- A plain HTTP client cannot see JavaScript-rendered content; a headless browser executes the page's scripts and exposes the resulting DOM.
- Wait for the specific content you need, not just for navigation to complete, since rendering can finish after the page "load" event fires.
- A dedicated crawling framework adds queueing, retries, deduplication, and politeness controls that a hand-rolled script needs anyway at scale.
- Responsible crawling respects `robots.txt`, rate limits, and a target site's terms — this matters as much as the technical implementation.
