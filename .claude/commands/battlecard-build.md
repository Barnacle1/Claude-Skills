Build a competitive intelligence battlecard hub using the research output provided in $ARGUMENTS (or ask the user to paste it now if not provided).

Using the filled-in competitor data, generate the following Lovable build prompt:

---

Build a competitive intelligence battlecard hub for **[COMPANY NAME]**. The app should have:

### Hub homepage (`/`)
- A branded header with the company logo and "Competitive Intelligence" label
- A card grid of [N] competitors (name, tagline, HQ, "View battlecard →" link)
- A competitive matrix table scoring each vendor 1–5 across [8 DIMENSIONS FROM RESEARCH]
- A "Front-runners by dimension" section calling out who leads each category and why
- A link to a live social/news feed dashboard

### Dynamic battlecard pages (`/battlecard/:competitor`)
Each page shows:
- Competitor name, tagline, HQ, target market
- Curated positioning paragraph
- "Where [Competitor] wins" — their genuine strengths
- "Where [COMPANY NAME] wins" — win themes vs. this competitor specifically
- Live "Recent news" feed (last 30 days) scraped from their newsroom/press page and web search, with body-verification that the competitor name actually appears in each article
- Live summary scraped from the competitor's homepage
- A "Refresh intel" button to re-fetch live data

### Live data pipeline using Firecrawl
- Scrape each competitor's homepage for a live summary
- Scrape their news/press page for article links and titles
- Web search for recent news using [SIGNAL QUERIES FROM RESEARCH] with time-filtered queries
- Verify that search-enriched articles mention the competitor by name in the body before displaying
- Deduplicate by URL; filter out login pages, help centers, and evergreen pages

### Data model
Populate the competitors array with this data for each competitor:
```ts
{
  slug: string
  name: string
  tagline: string
  homepage: string
  newsPage: string
  hq: string
  targetMarket: string
  positioning: string
  strengths: string[]
  yourCompanyWins: string[]
  accentColor: string
}
```

### Design
Use semantic CSS variables:
- `--brand-primary`: [PRIMARY HEX FROM RESEARCH]
- `--brand-accent`: [ACCENT HEX FROM RESEARCH]
- `--bg-light`: [BACKGROUND HEX FROM RESEARCH]

### Tech stack
TanStack Start, Tailwind CSS, Firecrawl API. Connect the Firecrawl connector so `FIRECRAWL_API_KEY` is available to server functions.

---

Output the complete, filled-in version of this prompt using all data from the research step, ready to paste directly into Lovable.
