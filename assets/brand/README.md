# Everyday Kit — Brand assets

The toolbox mark is vector-traced from the selected design: outward-facing wrench and hammer, with a rounded case, handle and latch. All SVGs use a 128 × 128 viewBox and transparent cutouts. No text or fonts.

[Preview](index.html)

| Asset | Purpose |
| --- | --- |
| [logo.svg](logo.svg) | Primary monochrome mark, #171717 |
| [logo-white.svg](logo-white.svg) | Dark backgrounds |
| [logo-blue.svg](logo-blue.svg) | Accent mark, #4A80A6 |
| [favicon.svg](favicon.svg) | Light/dark adaptive vector favicon |
| [favicon/favicon.ico](favicon/favicon.ico) | 16/32/48 px multi-image ICO (PNG frames) |
| [png/](png/) | Transparent PNG exports: black 16/32/48/64/128/256/512 px; white and blue 128/512 px |
| [app/](app/) | Blue background with white mark: 180, 192, 512 px; maskable 192/512 px |
| [manifest-icons.json](manifest-icons.json) | Copyable PWA manifest icons array |

## Website integration

```html
<link rel="icon" href="/favicon.ico" sizes="16x16 32x32 48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml" sizes="any">
<link rel="apple-touch-icon" href="/apple-touch-icon.png" sizes="180x180">
```

Use the SVG master for new exports. Preserve its aspect ratio. The Nordic Blue brand color is #4A80A6. Standard app icons use a 108% centered mark scale (roughly 5–7% canvas padding per edge). Maskable icons use 78% scale to stay within the central 40%-radius safe circle. App backgrounds are opaque. Use the white PNG on dark surfaces. Individual project Pages sites can use absolute URLs pointing to the organization site or copy assets locally for offline use. The manifest snippet is not a complete app manifest.
