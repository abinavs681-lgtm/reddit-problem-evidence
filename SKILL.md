---
name: reddit-problem-evidence
description: "Validate a problem statement with Reddit evidence: 50+ linked comments per point, a references doc and an evidence-map visual."
---

# Reddit evidence for a problem statement

Use this when the user wants Reddit research that supports or challenges a problem statement, with every claim traceable to a comment link.

## 0. Check the tools
- This skill needs a way to search Reddit and read posts with their comments, such as a Reddit MCP server (for example, one offering reddit_search, reddit_search_subreddit, reddit_get_post and reddit_get_subreddit_posts). Look for one with ToolSearch.
- If none is available, tell the user and offer two routes: set one up, or continue with a smaller version using web search and public Reddit threads.
- If they want to set one up, read references/setup-reddit-tool.md and walk them through it step by step, using a step-by-step visual or a numbered text list, whichever their interface shows best. Go one stage at a time and wait for their confirmation or screenshot.
- Never work around Reddit's rate limits or bot checks.

## 1. Set up the points
- Get the exact problem statement from the user.
- Split it into its parts, usually: who has the problem / what the problem is / why it matters or what it costs them. List 2-4 testable points under each, plus a Challenges column for counter-evidence (e.g. people don't see it as a problem, existing fixes, no willingness to pay).
- Write each point as one plain sentence a non-expert understands. Avoid vague labels: say what they mean.
- Default bar: at least 50 supporting comments per supporting point. Challenges that are absences ("0 people asked for X") can't reach 50: keep them as counts and say so.
- If the scope is large (many points x 50 comments), confirm it with the user first.

## 2. Collect the evidence
- Searching inside a subreddit usually works better than site-wide search. Some tools ignore the query when sorting by comment count.
- Rate limits: run only ONE Reddit-reading process at a time; parallel readers tend to get blocked. If requests start failing, wait 4-5 minutes, then continue. If Reddit asks for a human check, ask the user to complete it; never try to solve it.
- Count a comment only if its words genuinely make the point. Log counter-evidence separately; don't stretch.
- Write rows to a CSV as you go: point,comment_url,subreddit,thread_title,score,paraphrase.
  - comment_url = full https://www.reddit.com + permalink.
  - paraphrase = own words, max 15 words, never quote more than 10 words.
  - Tag rows from adjacent settings (e.g. "(car)", "(wedding)") so the user can filter.
- Check counts with a short Python script (rows per point, threads per point, unique URLs, duplicates).
- Don't collect usernames or anything about individual posters beyond the public comment link.

## 3. References doc
- Make a document the user can keep (a doc artifact if available, otherwise a Markdown or Word file): title, date, a one-line lead quoting the problem statement, a "How this was gathered, and caveats" table (point, comments, threads, main caveat), then one section per point with a table: # | What the comment says | Source (subreddit as the link text).
- Generate each section's table from the CSV with Python, then add the sections one at a time.

## 4. Evidence-map visual
- An inline visual if available (otherwise a single HTML file): the problem statement in a banner with its parts numbered [1] [2] [3]; one card per part with its points, each with a bar proportional to the comment count and "N comments, M threads"; a red-bordered Challenges card; a legend; a link to the references doc at the bottom.
- Keep text plain and short. Don't restate the visual in the reply: give the takeaway and the weakest points.

## 5. Report back
- Say what scope you assumed, the count per point, and where the evidence is weak: adjacent settings, mostly one community, lopsided splits, stories readers doubted.
- Treat findings as leads for interviews, not proof.
