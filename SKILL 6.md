---
name: repomix
description: Pack a codebase/repository into a single AI-friendly file (XML/Markdown/JSON) with token counts, for handing a whole project to another AI, auditing a repo, or summarizing structure. Use when the user asks to pack, bundle, or feed a repository/project to an AI.
---

<!-- Installed 2026-12-07 from https://github.com/yamadashy/repomix (MIT), CLI v1.19.0 at ~/workspace/tools/repomix/ -->

# Repomix

Binary: `~/workspace/tools/repomix/node_modules/.bin/repomix`

## Usage
- Pack a directory: `repomix <dir> --style markdown -o <out.md>`
- Pack a GitHub repo directly: `repomix --remote owner/repo --style markdown -o <out.md>`
- Compress (strip bodies, keep signatures): add `--compress`
- Include/exclude: `--include "src/**/*.ts"`, `--ignore "**/*.test.ts"`
- Token budget check: output reports total tokens; use `--token-count-encoding` if needed.

## Rules
- Never pack directories containing secrets (.env, credentials) for external sharing; Repomix has a security check but verify its report.
- For handing context to Gemini/other AIs, prefer `--compress` when the full pack exceeds the target context.
- Report file size and token count after packing.
