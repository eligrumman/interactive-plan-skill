---
name: interactive-plan
description: Launch interactive discussion UI for any text, code, plan, or idea. Use when user says "lets discuss it", "discuss this", "interactive plan", "interactive review", "lets review this", "plan review", "review plan", or wants to annotate/comment on any document interactively.
allowed-tools: Bash(~/.claude/skills/interactive-plan/scripts/plan-server *)
---

# Interactive Plan

Launch an interactive web app for reviewing and discussing any document, plan, code, or idea with Google Docs-style inline commenting and AI replies.

## Usage

### Existing file
If the user references a file (`.md`, `.py`, `.txt`, etc.), pass the path directly:

```bash
~/.claude/skills/interactive-plan/scripts/plan-server /path/to/file
```

### Inline text or pasted content
If the user pastes text, shares an idea, or you just generated a plan/document, save it to a temp file first:

```bash
cat > /tmp/<slug>.md << 'CONTENT_EOF'
<the content here>
CONTENT_EOF
~/.claude/skills/interactive-plan/scripts/plan-server /tmp/<slug>.md
```

Use a descriptive slug (e.g., `/tmp/auth-design.md`, `/tmp/api-refactor.md`).

### After generating a plan
If you just produced a plan or document and the user wants to discuss it interactively, save it to a temp file and launch.

## What the server does
1. Starts a local web server
2. Launches a cloudflared tunnel (installing if needed)
3. Prints the public URL for mobile/desktop access

**Always share the tunnel URL with the user** so they can open it on any device.

## Features
- Line-level inline commenting on any document
- AI replies to comments via `claude --print`
- Mermaid diagram support with node-level commenting
- Real-time file updates via WebSocket (edit file externally -> browser updates)
- Filter tabs: All / Commented / Clean
- Dark theme, mobile-first responsive design
- Comments persisted in `{file}.comments.json`
