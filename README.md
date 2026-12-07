# reddit-problem-evidence

**A Claude skill that tests a problem statement against what real people say on Reddit, with a link behind every claim.**

Give Claude a problem statement. It breaks the statement into testable points, collects Reddit comments that support or challenge each one, and hands back a references doc and an evidence map. Use the output as leads for customer interviews, not as proof.

## What you get

- **Points to test:** the problem statement split into who has the problem, what the problem is, and why it matters, plus a Challenges column for counter-evidence.
- **Linked evidence:** by default at least 50 supporting comments per point, each with its link and a one-line summary in Claude's own words.
- **A references doc:** every comment listed per point, with a caveats table showing where the evidence is weak.
- **An evidence map:** one view showing how strongly each point is backed and what pushes back.

## How it works

```mermaid
flowchart LR
    A[Problem statement] --> B[Split into testable points]
    B --> C[Read Reddit threads one at a time]
    C --> D[Log comments to CSV with links]
    D --> E[References doc]
    D --> F[Evidence map]
    E --> G[Leads for interviews]
    F --> G
```

## Example output (illustrative)

The rows below show the format only. They are made up, not real Reddit data.

Problem statement: *"Remote workers struggle to switch off after work because their home is also their office."*

| Point | What the comment says | Source |
| --- | --- | --- |
| 1a Work and rest share one space | Laptop on the kitchen table means work never feels finished | r/subreddit (comment link) |
| 1b No commute to mark the end of the day | Takes a walk after work to fake a commute home | r/subreddit (comment link) |
| Challenge | Some say they switch off fine with a strict routine | r/subreddit (comment link) |

## Requirements

- Claude with skills enabled (code execution and file creation turned on).
- A tool that can search Reddit and read threads with their comments, such as a Reddit MCP server.
  - No Reddit tool? The skill walks you through setting one up step by step ([setup guide](references/setup-reddit-tool.md)), or falls back to web search, which finds far fewer comments.

## Install

**Claude (web, desktop, mobile)**

1. On this page, click **Code → Download ZIP**.
2. Unzip it and rename the folder from `reddit-problem-evidence-main` to `reddit-problem-evidence`.
3. Zip that folder again. `SKILL.md` must sit inside the `reddit-problem-evidence` folder.
4. In Claude, go to **Customize → Skills**, click **+**, choose **Upload a skill**, and select the ZIP.

**Claude Code, Cursor, Codex and other coding agents**

With Node.js 22.20 or later, run:

```bash
npx skills add abinavs681-lgtm/reddit-problem-evidence
```

Add `-g` to install it for all projects. This uses the open [skills CLI](https://github.com/vercel-labs/skills). You can also copy the `reddit-problem-evidence` folder into `~/.claude/skills/` by hand.

## Use

Ask something like:

> Validate this problem statement on Reddit: <your statement>

Claude confirms the points and scope with you before a large run.

## What's inside

| File | Purpose |
| --- | --- |
| `SKILL.md` | The workflow Claude follows |
| `references/setup-reddit-tool.md` | Step-by-step setup for a Reddit tool, used only when you don't have one |
| `LICENSE` | MIT license |

## Limits

- The Reddit tool in the setup guide ([reddit-mcp-chrome](https://github.com/kugamon/reddit-mcp-chrome)) works only on macOS with Google Chrome and the Claude Desktop app. On other setups the skill uses web search, which finds fewer comments.
- Reading many threads triggers Reddit's rate limits. The skill reads one thread at a time and pauses when requests are refused, so large runs take a while.
- Reddit voices skew towards certain countries and communities. The skill reports where evidence comes mostly from one group, but it can't fix the skew.

## Responsible use

- Follow [Reddit's User Agreement](https://redditinc.com/policies/user-agreement) and the terms of any tool you connect. The skill never tries to get around rate limits or human checks.
- Summaries are paraphrased and quotes are kept to ten words or fewer. The skill doesn't collect usernames or personal details, only links to public comments.
- Treat the results as research leads. Check important claims yourself before relying on them.

## Credits

- Reddit access in the setup guide uses [reddit-mcp-chrome](https://github.com/kugamon/reddit-mcp-chrome) by kugamon.
- This project is independent and isn't affiliated with or endorsed by Anthropic or Reddit.

## License

[MIT](LICENSE)
