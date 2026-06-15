Research and prepare all inputs needed to build a competitive intelligence battlecard hub in Lovable.

Ask the user for the following if not already provided in $ARGUMENTS:
- Company name and website
- Industry and target customer description
- Brand guidelines URL (or hex values for primary, accent, and background colors)
- List of 4–8 competitors by name

Then for each competitor, research and output:
- Current homepage tagline and positioning summary
- HQ location and primary target market
- Their genuine strengths — where they actually win
- Where [COMPANY] likely wins against them, inferred from their weaknesses and public positioning
- Newsroom or press page URL
- Suggested accent color for their card (use their brand color if identifiable)
- 3–5 recent news signals worth tracking

Also output:
- 8 competitive matrix dimensions a buyer in this industry would use to evaluate vendors (use deal language, not analyst language)
- Scores (1–5) for each competitor across each dimension, with a note on who leads and why
- 5–8 search query templates for tracking competitive intel in this space
- Extracted brand color tokens: --brand-primary, --brand-accent, --bg-light (from the guidelines URL if provided)

Format the final output as a completed version of the Lovable build prompt from `prompts/lovable-battlecard-template.md`, with all placeholders filled in and ready to paste into Lovable.
