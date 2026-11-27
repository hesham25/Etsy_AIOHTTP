# Etsy Async Search Scraper (aiohttp)

A concurrent Etsy search scraper built on asyncio and aiohttp. It generates paginated search URLs across price bands, fetches pages concurrently under a semaphore, parses the listing cards, and streams the results to CSV.

The point of the build is the async pattern: many search pages fetched in parallel with controlled concurrency, parsed with XPath, and written out row by row instead of being held in memory.

## What it does

- Builds search URLs for a query across price ranges and page numbers
- Fetches pages concurrently with aiohttp, throttled by an asyncio semaphore
- Parses each results page and extracts listing title and link per item
- Appends results to a CSV file as they arrive, with elapsed-time reporting

## Tech stack

- Python 3, asyncio
- aiohttp for concurrent HTTP
- requests-html for parsing (XPath)
- pandas and the csv module for output handling

## Requirements

- Python 3.8+
- Your own request headers for Etsy. The header block in `esty_scraper.py` ships with placeholders: fill in a current user-agent and, if the pages you target require it, your own session cookies. Never commit real session cookies to a public repository.

## Setup

1. Install dependencies:

   ```
   pip install aiohttp requests-html pandas
   ```

2. Open `esty_scraper.py` and set your headers, then adjust the search query and the URL ranges at the bottom of the file to the slice you want to collect.

3. Run it:

   ```
   python esty_scraper.py
   ```

## Usage

Listings are printed as they are parsed and written to the CSV in the same folder. Concurrency is controlled by the semaphore in `main()`; raise it carefully and respect the site's rate limits.

## Tests

No automated tests. Output was verified against live search pages during development.

## Notes

Etsy markup and anti-bot behaviour change often, so selectors and headers may need refreshing before a new run.
