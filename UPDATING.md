# Updating the plugin

This repository is the only home of the Treecat plugin for Claude. Its skill is a copy of the one the Treecat MCP server serves.

## When

- A treecat-mcp release changed `skills/treecat/` (the skill text or its generated `reference/tools.md`).
- The connector's address, the data it sends, or its paid actions changed: update `README.md` too. The listing shows it, and Anthropic's scan checks that it discloses all of this.

## Steps

1. Replace `skills/treecat/` with the released skill (the zip has a `treecat/` folder; this is what production serves):

   ```powershell
   Invoke-WebRequest https://mcp.treecat.io/skill/treecat.zip -OutFile "$env:TEMP\treecat-skill.zip"
   Remove-Item -Recurse -Force skills\treecat
   Expand-Archive "$env:TEMP\treecat-skill.zip" -DestinationPath skills
   ```

2. Raise `version` in `.claude-plugin/plugin.json` (for example 1.0.0 → 1.0.1). The directory ships only a new version.
3. Check: `claude plugin validate --strict .`
4. Commit and push to `main`. Once listed, the directory scans each new commit on that branch.

## Rules to keep

- `name` stays `treecat`.
- `.mcp.json` points only at `https://mcp.treecat.io/mcp`, with no headers or secrets.
- Only the manifest, `.mcp.json`, Markdown files and `skills/`: no hooks, commands, agents, scripts or top-level `bin/`.
- Each text file under 256 KiB (`reference/tools.md` is about 120 KB); a larger one holds the release for manual review.
- `SKILL.md` mentions every file in `skills/treecat/`.
- The repository must be public before the listing goes live.
