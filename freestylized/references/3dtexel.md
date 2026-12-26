# 3dtexel.com API (fallback)

298 free CC0 stylized PBR materials in 15 categories (Dec 2026). Public API `https://3dtexel.com/wp-json/3dtexel/v1/public/`; keyed API `https://3dtexel.com/wp-json/3dtexel-api/v1/`. Get the key as described in `SKILL.md`.

## Search

```bash
curl -sL -A "Mozilla/5.0" "https://3dtexel.com/wp-json/3dtexel/v1/public/search?group=pbr&style=stylized&free=1&q=moss&per_page=50&page=1"
```

- Always pass `group=pbr&style=stylized&free=1`; without `free=1`, paid AI items (3,431 vs 298 free, Dec 2026) pollute results.
- `q=` matches title words (`moss`, `roof tiles`); add `&category=<key>` to filter. Keys from `.../public/categories?group=pbr&style=stylized&free=1`: `brick`, `floor`, `gemstones`, `ground`, `metal`, `painted`, `roof`, `sand`, `scifi`, `snow`, `stone`, `tile`, `wall`, `weathered`, `wood`.
- `per_page` max 50, `page` 1 to 50. Public rate limit 120 req/min per IP; keyed calls answer `X-RateLimit-Limit: 90`.
- Titles repeat across items: key on `id`.
- Hits are free CC0 (`price.free: true`, `license: "CC0 1.0 (public domain)"`) with `id`, `title`, `url`, `thumbnail` (768×768 WebP), `resolutions`, `material_props` (`metallic`, `roughness_mult`, `specular`, `metallic_map`).

## Preview

```bash
curl -sL -o preview.webp "https://3dtexel.com/wp-content/uploads/2025/09/Untitled_Sphere-Camera-231-768x768.webp"
```

Swap `-768x768` for `-1024x1024` in `thumbnail` for a 1024×1024 WebP.

## Download (free CC0 only, needs key)

```bash
KEY="${TEXEL_API_KEY:-$(tr -d '\r\n' < "$SKILL_DIR/3dtexel-key.txt")}"   # SKILL_DIR: folder holding SKILL.md
curl -sS -X POST "https://3dtexel.com/wp-json/3dtexel-api/v1/assets/23092/download" \
  -H "Authorization: Bearer $KEY" \
  -H "Content-Type: application/json" \
  -d '{"resolution":"2k","max_credits":0}'
```

- Always send `"max_credits": 0`: free CC0 downloads cost 0 credits and the cap blocks any charge.
- Response: `charged_credits` (0), `files`, `expires_in_seconds` (1800), `license` (`id: "cc0"`, `attribution_required: false`). Errors are `{"error":{"code","message"}}`; 401 = missing, invalid or revoked key.
- `files` holds the file URLs under `albedo`, `normal`, `roughness`, `height`, `ao`; `metallic` only when `material_props.metallic_map` is true; `emissive` on some materials, as a plain WebP under `wp-content/uploads/` instead of a signed URL. `files` also carries `resolution`, `normal_format`, `asset_type`, `material_props`. Download every key whose value starts with `http`.
- Tested Dec 2026: `charged_credits: 0` and `files.resolution: "2k"` in all 15 categories; checked maps were 2048×2048 PNGs even when `1k` or `4k` was requested. Trust `files.resolution`.
- `normal` is DirectX (`normal_format: "directx"`): flip its green channel for OpenGL engines (Godot, Unity, Blender); use as is in Unreal.
- Signed URLs expire in about 30 minutes and need no Authorization header; re-requesting them is free.
- Loose maps, no zip: save as `albedo.png`, `normal.png`, `roughness.png`, `height.png`, `ao.png`, `metallic.png`, `emissive.webp`, keeping the delivered format.
- License: CC0 1.0 (public domain), commercial use and modification allowed, no attribution required.
