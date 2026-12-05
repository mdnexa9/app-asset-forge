# Google Play icon sizes, in one table

Every image Play Console asks for before it lets you publish, in the order you need them, with the format rules that decide whether a file is accepted or quietly refused. Written down after uploading our own apps and getting three of them wrong.

This repo is the reference. The tool that generates all of it from a single image is a free, single-file web page: **[mdnexa.online/tools/app-assets](https://mdnexa.online/tools/app-assets/)** — nothing is uploaded, everything is drawn in your browser, and the ZIP comes down with the folders already named.

## The three required images

| Asset | Size | Format | Notes |
|---|---|---|---|
| App icon | **512 × 512** | 32-bit PNG, alpha allowed, sRGB, **≤ 1024 KB** | Upload a full square. Play applies its own ~30% corner mask and shadow, so do not round or shade it yourself. |
| Feature graphic | **1024 × 500** | JPEG or 24-bit PNG, **no alpha** | 2.05:1, not 16:9. A transparent export becomes a black rectangle. Also used as the video cover, so keep the outer edges boring. |
| Phone screenshots | 2 minimum, 8 maximum | JPEG or 24-bit PNG, **no alpha**, ≤ 8 MB each | Every side between **320 and 3840 px**. |

Google revises these; the upload field is the authority, not any blog. These are what Play Console accepted for our listings in December 2026.

## Launcher icons: the five mipmap folders

| Folder | Size | Density |
|---|---|---|
| `mipmap-mdpi` | 48 × 48 | 1× |
| `mipmap-hdpi` | 72 × 72 | 1.5× |
| `mipmap-xhdpi` | 96 × 96 | 2× |
| `mipmap-xxhdpi` | 144 × 144 | 3× |
| `mipmap-xxxhdpi` | 192 × 192 | 4× |

Adaptive icons are a different shape of problem: a **108 × 108 dp** canvas where only the middle **72 × 72 dp** is guaranteed visible, because launchers mask and animate the rest. At the densities above that is a 162–432 px foreground with a 108–288 px safe zone. Put nothing you need at the edge.

## Web and PWA icons

`favicon.ico` (16, 32, 48), `apple-touch-icon.png` (**180 × 180**, no transparency), `icon-192.png` and `icon-512.png`, plus a maskable 512 with the art inside the middle 80%. The maskable one is the icon that survives Android's circle, squircle and teardrop masks — without it, Android shrinks your icon into a white badge.

## What actually gets rejected

- **Alpha where it is not allowed.** The feature graphic and screenshots must be flattened. A PNG exported with an alpha channel is refused even when it looks opaque.
- **A 1024 × 1024 store icon.** The store icon is 512. The 1024 file is only for the artwork you scale down from.
- **Rounded corners drawn into the 512.** Play masks it again; the corners chip.
- **A screenshot ratio Play crops.** It does not letterbox for you on every surface. Keep the important element in the middle third.

## Machine-readable

[`sizes.json`](sizes.json) has the same numbers as data, if you would rather generate a script than read a table.

## License

MIT, for the reference and for the generator on the site. The tool is one HTML file with no dependencies, no build step and no network calls: view source on the page and it runs offline once saved.

---

Built by [MD Nexa](https://mdnexa.online). If you are wrapping a web game for Play, that is what we sell — and the checklist we use is free: [Launch Audit](https://mdnexa.online/products/launch-audit/).
