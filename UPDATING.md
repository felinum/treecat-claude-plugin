# Updating the plugin

This repository is the only home of the Treecat plugin for Claude. Its skill is a copy of the one the Treecat MCP server serves.

## When

- A treecat-mcp release changed `skills/treecat/` (the skill text or its generated `reference/tools.md`).
- The connector's address, the data it sends, or its paid actions changed: update `README.md` too. The listing shows it, and Anthropic's scan checks that it discloses all of this.

## Steps

1. Replace the `skills/treecat/` folder with the `skills/treecat/` folder of the released treecat-mcp version (the same skill production serves).
2. Raise `version` in `.claude-plugin/plugin.json` (for example 1.0.0 → 1.0.1). The directory ships only a new version.
3. Run the plugin validator of Claude Code on this folder. Its only expected warning is the unknown field `privacyPolicyUrl`: the directory reads it, Claude Code ignores it.
4. Commit and push to `main`. Once listed, the directory scans each new commit on that branch.

## Rules to keep

- `name` stays `treecat`.
- `.mcp.json` points only at `https://mcp.treecat.io/mcp`, with no headers or secrets.
- Only the manifest, the icon, `.mcp.json`, Markdown files and `skills/`: no hooks, commands, agents, scripts or top-level `bin/`.
- No shell commands in any file here: the directory's scan flags download-and-run steps and reads of local settings.
- The icon stays a square PNG, 512–2048 px, under 2 MB. The directory takes the icon only when a submission is first saved.
- Never name the icon or any other image by its file name in a file here: the directory's scan refuses an image that a file names, as code that could run it.
- Each text file under 256 KiB (`reference/tools.md` is about 120 KB); a larger one holds the release for manual review.
- `SKILL.md` mentions every file in `skills/treecat/`.
- The repository must be public before the listing goes live.
