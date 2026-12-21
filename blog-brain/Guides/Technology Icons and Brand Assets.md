---
tags:
  - editorial/visuals
  - research/visuals
---

# Technology Icons and Brand Assets

Use real, recognizable visual assets when an article names a technology, product, platform, database or protocol. The user specifically flagged the generated Redis and database symbols in [[Guides/Examples/Redis Cache-Aside Cover Example]] as unconvincing.

## Source hierarchy

1. Identify the actual technology in the article. Look for its official artwork, media kit, brand guide, documentation diagram or verified product screenshot. Inspect the exact version and correct mark.
2. Check the applicable asset license, trademark policy and permitted context. Record the original asset URL, source, modification restrictions and attribution in [[Templates/Visual Brief]] using [[Research/Visual Provenance and Attribution]].
3. When a mark can be used, use the original authorized SVG or high-resolution PNG as a controlled composition layer. Preserve its geometry, proportions, intended colors and clear space. Never ask an image generator to redraw, stylize, extrude, turn into 3D material, or approximate a recognizable mark. Do not invent a symbol for a named technology.
4. For unnamed abstract entities such as a generic database, API, queue or server, choose an established licensed diagram icon set with a semantically correct symbol and use the actual source asset consistently. If an article names a database, use that specific product asset where appropriate and permitted. Do not introduce PostgreSQL, MySQL or another product if the article does not identify it.
5. If official artwork is unsuitable or rights are unclear, use the exact product name in a clean label, an authorized actual screenshot, or a standard semantic icon with suitable attribution. Keep the composition truthful and legible. Do not fabricate a near-logo.

## Composition and quality

- Keep icon/brand artwork in a separate controllable layer. Place it after generating photographic or illustrative backgrounds. Use controlled typography and connectors so no generator can distort exact logos or technical relationships.
- Use a cohesive set of icons for comparable entities and consistent optical sizing, line weight and alignment. Preserve official brand-specific differences. Avoid repeated glossy tiles, abstract cubes, plastic stacks and fictional hardware in place of known software components.
- Compare each icon with its source asset at full resolution. Verify recognizable proportions, labels, correct product, correct semantics, and attribution. Reject approximations and generated lookalikes.
- A meaningful real UI crop, code excerpt, actual deployment diagram or product screenshot can be more useful than a logo-heavy cover. Select only the symbols that help explain the article.

## Example source entry points

Checked on 2026-12-21 via web retrieval. These are research entry points, not blanket permissions.

| Material | Source |
| --- | --- |
| Redis official visual identity | [Redis brand guidelines](https://redis.io/wp-content/uploads/2024/09/Redis_BrandGuidelines_Partners_Vol01_20240903_SM.pdf) and [trademark policy](https://redis.io/legal/trademark-policy/) |
| PostgreSQL official artwork | [PostgreSQL logo](https://wiki.postgresql.org/wiki/Logo) and [trademark policy](https://www.postgresql.org/about/policies/trademarks/) |
| Generic database icon | [Lucide database icon](https://lucide.dev/icons/database) and [license](https://lucide.dev/license/) |

Use [[Guides/Article Visual Research]] to find article-specific material before selecting any asset.
