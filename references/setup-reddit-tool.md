# Setting up a Reddit tool (for users who don't have one)

Use this when no Reddit search/read tool is available. Walk the user through setup one stage at a time, and wait for them to confirm (or send a screenshot) before moving on.

## How to present it
- Ask first: which computer (Mac or Windows) and which browser they use, and whether they have the Claude Desktop app.
- Show the steps in whichever form is easiest for them:
  - If the interface can show a step-by-step card or an inline visual, use it for the overview (one card per stage).
  - Otherwise use a short numbered list in plain words.
- Give one stage at a time, with exact text to copy in code blocks. Avoid jargon; say where to click.
- If they send a screenshot, read it and tell them exactly what to do next (e.g. "click at the end of line 1").

## Option A: reddit-mcp-chrome (Mac + Chrome + Claude Desktop)
Open source: https://github.com/kugamon/reddit-mcp-chrome. It reuses the user's own Chrome sign-in to Reddit. Only works on macOS with Google Chrome.

Stage 1: Install uv (the tool that runs the server)
1. Open Terminal: press Cmd+Space, type Terminal, press Enter.
2. Paste this and press Enter:
   ```
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
3. Quit Terminal (Cmd+Q), open it again, and run:
   ```
   uvx --version
   ```
   A version number means it worked.

Stage 2: Open the Claude Desktop config file
1. In Claude Desktop: Claude menu > Settings > Developer > Edit Config.
2. Open the selected file, `claude_desktop_config.json`, in a text editor (TextEdit or VS Code).

Stage 3: Add the Reddit entry
- If the file is empty or only `{}`, replace everything with:
  ```json
  {
    "mcpServers": {
      "reddit": {
        "command": "uvx",
        "args": ["reddit-mcp-chrome"]
      }
    }
  }
  ```
- If it already has content and contains `"mcpServers": {`, add this right after that line, keeping the comma:
  ```json
      "reddit": {
        "command": "uvx",
        "args": ["reddit-mcp-chrome"]
      },
  ```
- If it has content but no `mcpServers`, click at the end of line 1 (the first `{`), press Enter, and paste:
  ```json
    "mcpServers": {
      "reddit": {
        "command": "uvx",
        "args": ["reddit-mcp-chrome"]
      }
    },
  ```
- Never delete their existing lines. Ask them to check for red underlines (typos) and save with Cmd+S.

Stage 4: Restart and sign in
1. Quit Claude Desktop fully with Cmd+Q, then reopen it.
2. Open reddit.com in Chrome once, ideally signed in.
3. The first time the tool runs, macOS may ask about "Chrome Safe Storage": click Always Allow.

Stage 5: Test
- In a new chat, ask Claude to search a subreddit for a topic.
- If Reddit asks for a human check, the user completes it in the Chrome window that opens, then tries again.

Troubleshooting
- Tool not listed or "server failed": check Claude Desktop > Settings > Developer for the reddit entry and its log.
- Claude can't find uvx: run `which uvx` in Terminal and replace `"uvx"` in the config with the full path it prints (e.g. `/Users/<name>/.local/bin/uvx`).
- Requests failing after heavy use: wait 4-5 minutes; keep to one reader at a time.

## Option B: anyone else (Windows, other browsers, no Desktop app)
- Say plainly that Option A won't work for them.
- Offer the fallback: Claude uses web search and fetches public Reddit threads directly. It finds fewer comments per point, so suggest a lower bar (e.g. 15-20 per point) and say so in the report.
- They can also look for another Reddit MCP server that supports their system, and add it the same way (Stages 2-5). Don't recommend a specific one unless you have checked it.
