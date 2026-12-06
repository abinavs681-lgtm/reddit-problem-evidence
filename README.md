# reddit-problem-evidence

A Claude skill that checks a problem statement against what people actually say on Reddit.

Give Claude a problem statement and it will:

1. Split it into testable points (who has the problem, what it is, why it matters) plus a Challenges column.
2. Collect at least 50 Reddit comments supporting each point, each with its link and a one-line summary in Claude's own words.
3. Build a references doc listing every comment, with caveats per point.
4. Draw an evidence map showing how strongly each point is backed, and what pushes back.

The results are leads to test in interviews, not proof.

## Requirements

- Claude with skills enabled (code execution and file creation turned on).
- A tool that can search Reddit and read threads with their comments, such as a Reddit MCP server. If you don't have one, Claude walks you through setting one up step by step (see `references/setup-reddit-tool.md`), or falls back to web search, which finds far fewer comments.

## Install

1. Download this folder as a ZIP (the ZIP must contain the `reddit-problem-evidence` folder with `SKILL.md` inside).
2. In Claude, go to Customize > Skills, click "+", then "Upload a skill", and choose the ZIP.

## Use

Ask something like: "Validate this problem statement on Reddit: <your statement>".

## Notes

- Reading Reddit at volume triggers rate limits. The skill reads one thread at a time and pauses when Reddit refuses requests. Respect Reddit's terms of use.
- Summaries are paraphrased and quotes are kept short, so the output can be shared without copying people's posts.
