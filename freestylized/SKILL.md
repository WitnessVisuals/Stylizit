---
name: freestylized
description: Search, preview and download free stylized game assets from freestylized.com. Textures, skyboxes, 3D models and alpha masks. Falls back to 3dtexel.com for free CC0 stylized PBR materials when freestylized.com does not have what is needed.
---

# FreeStylized assets

freestylized.com is a library of free, royalty-free stylized game assets. It runs on WordPress, and everything here is public. No account, API key or special headers needed. Give curl a browser user agent (`-A "Mozilla/5.0"`).

The flow is: REST search (previews come embedded) → look at the preview image → fetch the item page for its download link.

## Sources

- **Primary: freestylized.com.** Always search here first. The sections up to "Fallback: 3dtexel.com" cover it.
- **Fallback: 3dtexel.com.** Use it only when a freestylized.com search did not find what is needed. It has 298 free CC0 stylized PBR materials. By default the user has no 3dtexel.com API key set up, so normal operation is freestylized.com only. Without a key, do not use 3dtexel.com at all; see [Fallback: 3dtexel.com](#fallback-3dtexelcom).

## Asset types

| Kind | REST post type | Count | Download |
|---|---|---|---|
| PBR textures / materials | `material` | 370 | R2 zip (1K / 2K / 4K) |
| Skyboxes | `skybox` | 122 | R2 zip (2K) |
| Foliage | `foliage` | 50 | R2 zip (2K) |
| 3D models | `3d_models` | 96 | Google Drive zip |
| Alpha masks | `alpha` | 75 | R2 zip |
| Smart materials | `smart_material` | 30 | Patreon only |
| Asset packs | `asset_pack` | 21 | Patreon only |

REST base: `https://freestylized.com/wp-json/wp/v2/`

## Search

Example for textures; swap `material` for any post type. `_embed=wp:featuredmedia` adds each hit's preview image data:

```bash
curl -sL -A "Mozilla/5.0" "https://freestylized.com/wp-json/wp/v2/material?search=moss&per_page=10&_embed=wp:featuredmedia&_fields=id,slug,title,link,featured_media,_embedded"
```

- `search=` matches words in the title. Titles carry tag words in parentheses: `Wooden_Roof_Tiles_09 (blue, moss, wooden, roof, tiles, old, irregular)`.
- Category/tag filters: `&categories=25`, `&tags=50`. Ids come from `/wp-json/wp/v2/categories?per_page=100&_fields=id,name,count` (e.g. 25 Stylized, 24 Golden Hour, 5 Aquatic, 106 Ground) and `/tags`.
- `per_page=100` max, then `&page=2…`; totals in the `X-WP-Total` header.
- All types at once: `https://freestylized.com/wp-json/wp/v2/search?search=moss&subtype=any&per_page=20` → `id, subtype, title, url`.

## Previews

Each hit's preview is in `_embedded["wp:featuredmedia"][0].media_details.sizes`:

| Size | Dimensions |
|---|---|
| `thumbnail` | 150×150 |
| `medium` | 300×300 |
| `medium_large` | 768×768 |
| `large` | 1024×1024 |
| `full` / `source_url` | original |

```bash
curl -sL -A "Mozilla/5.0" -o preview.webp "<sizes.medium.source_url>"
```

Textures are shown on a sphere; other types show an asset thumbnail. Item pages may also embed a `.webm` turntable video.

## Download links

The REST API doesn't include download URLs. They're in the item's HTML page (`link`):

```bash
curl -sL -A "Mozilla/5.0" "https://freestylized.com/material/wooden_roof_tiles_09/" \
  | grep -oE 'https://[^"]+\.zip|https://drive\.google\.com/[^"]+' | sort -u
```

Zip files sit on a public Cloudflare R2 bucket with predictable paths, so they can also be built straight from the slug:

| Kind | URL pattern |
|---|---|
| Textures | `https://pub-a67cbe8efa4c4ce3b56e525e91e4c311.r2.dev/Textures/{1k,2k,4k}/{slug}_{res}.zip` |
| Skyboxes | `https://pub-a67cbe8efa4c4ce3b56e525e91e4c311.r2.dev/Skybox/2k/{slug}_2k.zip` |
| Foliage | `https://pub-a67cbe8efa4c4ce3b56e525e91e4c311.r2.dev/Foliage/2k/{slug}_2k.zip` |
| Alphas | `https://pub-a67cbe8efa4c4ce3b56e525e91e4c311.r2.dev/Alphas/fs_{slug}.zip` |
| 3D models | Google Drive link on the item page (`drive.google.com/uc?export=download&id=…`) |

Patreon-only: `.sbs`/`.sbsar` sources, 4K/8K skyboxes, `smart_material` and `asset_pack`.

## Downloading

```bash
curl -sSL --fail -A "Mozilla/5.0" -o wooden_roof_tiles_09_1k.zip \
  "https://pub-a67cbe8efa4c4ce3b56e525e91e4c311.r2.dev/Textures/1k/wooden_roof_tiles_09_1k.zip"
unzip -q -o wooden_roof_tiles_09_1k.zip -d downloads/
```

Google Drive links work with plain `curl -L` (`&confirm=t` for the confirm step; `gdown <id>` handles larger files). Prefer 1K/2K texture versions.

## Zip contents

- **Textures** (`{slug}_{res}/`): 7 seamless PNG maps: `*_basecolor`, `*_normal_gl`, `*_normal_dx`, `*_roughness`, `*_metallic`, `*_height`, `*_ambientocclusion`. 1024² at 1K, 2048² at 2K. `normal_gl` is OpenGL (Godot, Unity, Blender); `normal_dx` is DirectX (Unreal).
- **Skyboxes** (`{slug}_cubemap_2k/`): `px nx py ny pz nz` faces + `cubemap_layout.png`; the full sky image `{slug}_2k.png` sits at the zip root.
- **Foliage**: PNG maps: basecolor, normals, opacity, masks, height, AO, IDs.
- **Alphas** (`fs_{slug}/`): a single PNG mask.
- **3D models**: FBX with LODs + 2K textures.

File-name casing varies per asset (`Wooden_Roof_Tiles_09_…` vs `wooden_roof_tiles_09_…`).

## Fallback: 3dtexel.com

Use 3dtexel.com only when freestylized.com search did not find what is needed (try a few keywords, categories and relevant post types first). If freestylized.com has a suitable asset, use it and stop here.

### API key

Not set up by default. Look for a key in this order:

1. `TEXEL_API_KEY` environment variable.
2. `3dtexel-key.txt` in the same folder as this `SKILL.md` (the key on one line).

Never print, log or commit the key. Never write it into project files; only `3dtexel-key.txt` next to the installed skill.

### No key set up

When freestylized.com does not find what is needed and no 3dtexel.com key is found:

1. Explain to the user that freestylized.com did not have what was needed, and that 3dtexel.com has 298 free CC0 stylized PBR materials whose downloads need a free account API key (created at `https://3dtexel.com/api-keys/`, with the download scope).
2. Ask the user whether they can provide a 3dtexel.com API key.
3. If they send a key in chat: save it (trimmed, key only) as `3dtexel-key.txt` next to this `SKILL.md` so future runs find it, then continue below.
4. If they decline or cannot: do not ask again in this session, and keep working with freestylized.com assets only.

Without a key, do not start a 3dtexel.com search, even though its search and previews are public.

### Search and previews

Always pass `group=pbr&style=stylized&free=1`. Without `free=1`, paid AI items (3,431 vs 298 free) pollute results.

```bash
curl -sL -A "Mozilla/5.0" "https://3dtexel.com/wp-json/3dtexel/v1/public/search?group=pbr&style=stylized&free=1&q=moss&per_page=50&page=1"
```

- `q=` matches title words (`moss`, `roof tiles`). Add `&category=<key>` to filter; keys come from `https://3dtexel.com/wp-json/3dtexel/v1/public/categories?group=pbr&style=stylized&free=1`: `brick`, `floor`, `gemstones`, `ground`, `metal`, `painted`, `roof`, `sand`, `scifi`, `snow`, `stone`, `tile`, `wall`, `weathered`, `wood`.
- `per_page` max 50, `page` 1 to 50. Rate limit 120 requests/min.
- Titles repeat across different items, so always key on `id`, never on title.
- Each item: `id`, `title`, `url`, `thumbnail` (768×768 WebP), `license` (`CC0 1.0 (public domain)`), `resolutions`, `material_props` (`metallic`, `roughness_mult`, `specular`, `metallic_map`).

Preview: fetch `thumbnail` as is, or replace `-768x768` with `-1024x1024` in the URL for a 1024×1024 WebP.

```bash
curl -sL -o preview.webp "<thumbnail>"
```

### Download

Free items only: the search above returns `price.free: true` and `license: "CC0 1.0 (public domain)"`. Always send `"max_credits": 0`; free CC0 items cost 0 credits and the cap blocks any accidental charge.

```bash
SKILL_DIR="/path/to/skills/freestylized"
KEY="${TEXEL_API_KEY:-$(tr -d '\r\n' < "$SKILL_DIR/3dtexel-key.txt")}"
curl -sS -X POST "https://3dtexel.com/wp-json/3dtexel-api/v1/assets/23092/download" \
  -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d '{"resolution":"2k","max_credits":0}'
```

- Optional `Idempotency-Key` header accepts any unique string; reuse it on retries. Errors come as `{"error":{"code","message"}}`: 401 missing or invalid key, 402 price above `max_credits` (paid item), 429 rate limited.
- Response: `asset` (`id`, `title`, `url`), `charged_credits` (0 for free CC0), `credits` (account balance), `files`, `expires_in_seconds` (1800), `license` (`id: "cc0"`, `attribution_required: false`), `note`.
- `files` holds the file URLs: `albedo`, `normal`, `roughness`, `height`, `ao`; `metallic` only when `material_props.metallic_map` is true; `emissive` on some materials (e.g. crystals). The map URLs are signed; an `emissive` URL may be a plain WebP under `wp-content/uploads/`. `files` also carries `resolution`, `normal_format`, `asset_type` and `material_props`. Download every key whose value starts with `http`.
- Tested Dec 2026: free CC0 downloads returned `charged_credits: 0` and `files.resolution: "2k"` in all 15 categories, and checked maps were 2048×2048 PNGs even when `1k` or `4k` was requested. Read `files.resolution` for what was actually delivered and check which keys exist in `files`.
- `normal` is DirectX (`normal_format: "directx"`). Flip its green channel for OpenGL engines (Godot, Unity, Blender); use as is in Unreal.
- Signed URLs expire in about 30 minutes and need no Authorization header. Download all files right away. Calling the download endpoint again is free and issues fresh URLs.
- Files are loose maps, no zip. Save them into the project's texture folder named by their keys (`albedo.png`, `normal.png`, `roughness.png`, `height.png`, `ao.png`, `metallic.png`, `emissive.webp`), keeping the delivered format.

## Notes

- freestylized.com item pages state: *"Royalty Free License: Free to use for all Commercial and Non-Commercial purposes."* Skybox pages note AI use alongside traditional painting.
- 3dtexel.com free assets are CC0 1.0 (public domain): commercial use and modification allowed, no attribution required.
- Counts above are from a Dec 2026 probe.

You're not limited to only using textures found this way, depending on the request, whats needed, making it is an option too, although prefer professionally already made textures such as the ones found here as the quality will always be high
