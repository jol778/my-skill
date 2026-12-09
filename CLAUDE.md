# Blender Skills Project

Blender Skills Pack for Cursor and Claude Code with Blender MCP integration.

## Project Structure

```
.claude-plugin/          # plugin.json + marketplace.json
.claude/skills/          # 94 specialist skills + shared references
.cursor/mcp.json         # Blender MCP (Cursor)
.mcp.json                # Blender MCP (Claude Code)
docs/BLENDER_MCP_SETUP.md
```

## Agent Instructions

1. For Blender asset tasks, read **blender-director** first for complex work
2. **If user attaches a reference image:** read `references/reference-image-match.md` and complete Reference Analysis before MCP execution
3. **Check Blender MCP** — if connected, execute via MCP; never narrate UI steps
4. Read MCP tool schemas before calling (see `references/mcp-tools.md`)
5. Follow universal pipeline in `references/asset-pipeline.md`
6. Validate before export using `references/validation-checklist.md`
7. For reference tasks, also run `references/visual-match-checklist.md`
8. Use naming conventions from `references/naming-conventions.md`

## MCP Setup

Blender must be running with the BlenderMCP addon connected. See `docs/BLENDER_MCP_SETUP.md`.

## Key Files

- `QUICKSTART.md` — Installation
- `SKILLS_GUIDE.md` — Decision trees and workflows
- `README.md` — Overview

## Installing new skills (owner workflow)

The owner (jol778) adds skills by naming one, e.g. "install skill X from github.com/owner/repo".
When asked:

1. Fetch the skill folder (the directory holding `SKILL.md`) from the given source.
2. Read every file before adding it — especially scripts. Refuse anything that exfiltrates data,
   runs hidden network calls, or does something other than what its description says; tell the owner.
3. Copy it to `.claude/skills/<skill-name>/`. If the name collides with an existing skill, ask.
4. If it references other skills as `<plugin>:<skill>`, rename to `blender-skills:<skill>` when that skill is bundled here.
5. Credit the source and license in `THIRD_PARTY_NOTICES.md`.
6. Bump the patch/minor version in `version.json`, `.claude-plugin/plugin.json` and
   `.claude-plugin/marketplace.json`; update the skill count.
7. Commit and push to `main`, then tell the owner to update the plugin on claude.ai.
