# Stylizit

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-blue" alt="License: CC BY 4.0"></a>
  <a href="https://code.claude.com/docs/en/skills"><img src="https://img.shields.io/badge/Claude-Skill-D97757" alt="Claude Skill"></a>
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen" alt="dependencies: none">
  <img src="https://img.shields.io/badge/status-active-blue" alt="status: active">
</p>

**Free stylized game assets for your agent. Search, look, download.**

Stylizit is an agent skill for [freestylized.com](https://freestylized.com). It searches the library, shows preview images, and downloads what your agent picks. Textures, skyboxes, foliage, 3D models, and alpha masks.

Works with **Claude Code**, **Codex**, **OpenCode**, and **Antigravity**.

## Install

```bash
git clone https://github.com/WitnessVisuals/Stylizit.git
```

Copy the `freestylized` folder into your agent's skills folder.

| Agent | Global folder | Project folder | Invoke |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` | `/freestylized` |
| Codex | `~/.agents/skills/` | `.agents/skills/` | `$freestylized` or `/skills` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` | `@freestylized` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` | auto |

```bash
# example: global install for Claude Code
cp -R Stylizit/freestylized ~/.claude/skills/
```

```powershell
# Windows
Copy-Item -Recurse -Force .\Stylizit\freestylized "$HOME\.claude\skills\"
```

Codex 0.176+ hides skill descriptions from its skill list by default. Invoke with `$freestylized` or `/skills`.

## Use it

Ask for what you need:

> Find a mossy roof tile texture. Show me the previews, then download the 1K version.

The agent searches, checks the previews, and fetches the zip.

## License

Stylizit © 2026 Witness Visuals. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

Free to reuse with credit: give appropriate credit to **Witness Visuals / Stylizit**, link the license, and indicate if changes were made.

Assets downloaded from freestylized.com follow the terms on their item pages.
