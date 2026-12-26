<p align="center">
  <img src="assets/banner.webp" alt="Stylizit: stylized game assets for your agent" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-blue" alt="License: CC BY 4.0"></a>
  <a href="freestylized/SKILL.md"><img src="https://img.shields.io/badge/Agent-Skill-D97757" alt="Agent Skill"></a>
</p>

<p align="center">
  <a href="https://code.claude.com/docs/en/skills"><img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=claude&logoColor=white" alt="Claude Code"></a>
  <a href="https://developers.openai.com/codex"><img src="https://img.shields.io/badge/Codex-10A37F?logo=gnometerminal&logoColor=white" alt="Codex"></a>
  <a href="https://opencode.ai"><img src="https://img.shields.io/badge/OpenCode-3B82F6?logo=opencode&logoColor=white" alt="OpenCode"></a>
  <a href="https://antigravity.google"><img src="https://img.shields.io/badge/Antigravity-4285F4?logo=google&logoColor=white" alt="Antigravity"></a>
</p>

<h3 align="center">Search → Preview → Download</h3>

<p align="center">
  Stylizit is an agent skill for <a href="https://freestylized.com">freestylized.com</a>.<br>
  Stylized textures, skyboxes, foliage, 3D models, and alpha masks, straight into your agent.
</p>

<p align="center">
  <img src="assets/flow.webp" alt="Search, preview, download" width="100%">
</p>

## Assets

<p align="center">
  <img src="assets/asset-types.webp" alt="Textures, skyboxes, foliage, 3D models, alphas" width="100%">
</p>

| <img src="assets/icons/textures.webp" alt="Textures" width="56"><br>**Textures** | <img src="assets/icons/skyboxes.webp" alt="Skyboxes" width="56"><br>**Skyboxes** | <img src="assets/icons/foliage.webp" alt="Foliage" width="56"><br>**Foliage** | <img src="assets/icons/3d-models.webp" alt="3D Models" width="56"><br>**3D Models** | <img src="assets/icons/alphas.webp" alt="Alphas" width="56"><br>**Alphas** |
| :---: | :---: | :---: | :---: | :---: |
| Seamless PBR, 1K to 4K | 2K cubemaps | Opacity cutouts | FBX with LODs | PNG masks |

## Use it

Ask your agent for an asset:

> Find a mossy roof tile texture. Show me the previews, then download the 1K version.

The agent searches, checks the previews, and fetches the zip.

<p align="center">
  <img src="assets/demo.webp" alt="Stylizit session in a terminal" width="820">
</p>

Every item has a preview image, so your agent can look before it downloads. Textures render on a sphere:

<p align="center">
  <img src="assets/previews.webp" alt="Stylized PBR material previews" width="460">
</p>

<p align="center">
  <img src="assets/mosaic.webp" alt="Stylized tile pattern" width="100%">
</p>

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

## License

Stylizit © 2026 Witness Visuals. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

Free to reuse with credit: give appropriate credit to **Witness Visuals / Stylizit**, link the license, and indicate if changes were made.

Assets downloaded from freestylized.com follow the terms on their item pages.

<p align="center">
  <img src="assets/sky.webp" alt="" width="100%">
</p>
