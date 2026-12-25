---
name: freestylized
description: Search, preview and download free stylized game assets from freestylized.com. Textures, skyboxes, 3D models and alpha masks.
---

# FreeStylized assets

freestylized.com is a library of free, royalty-free stylized game assets. It runs on WordPress, and everything here is public. No account, API key or special headers needed. Give curl a browser user agent (`-A "Mozilla/5.0"`).

The flow is: REST search (previews come embedded) → look at the preview image → fetch the item page for its download link.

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

## Notes

- Item pages state: *"Royalty Free License: Free to use for all Commercial and Non-Commercial purposes."* Skybox pages note AI use alongside traditional painting.
- Counts above are from a Dec 2026 probe.
