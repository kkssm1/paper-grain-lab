# Paper Grain Lab

**Paper grain & vignette compositor by Sungmin Shin Studio.**

A single-file, browser-local web app that adds editorial paper grain and a soft vignette to any image, with a draggable before/after divider so you can see exactly how the texture lands. Export a clean PNG at full resolution.

`index.html` is the entire app — one self-contained file, zero build step, ready for any static host.

**Full kit (Gumroad, $5):** https://kkssm.gumroad.com/l/fldblf

## What it does

- **Load an image or a built-in sample** — upload / drop your own photo, or start from two built-in sample cards (Sample 01 · Clay Editorial Note, Sample 02 · Nocturne Poster).
- **Before / After comparison** — drag the divider to compare the original with the grained result.
- **Texture presets** — Clay (warm paper) and Nocturne (cool paper) are free; Heavy Grain, Fine Overlay, and Transparent are shown as kit previews.
- **Adjustments** — Grain intensity and Vignette sliders, with a one-tap Reset.
- **Palettes** — Clay Ledger and Ledger Nocturne swatches; click a swatch to copy its hex value.
- **Export** — download a clean PNG at full resolution.

## 100% browser-local privacy

- Everything runs in your browser with the Canvas API. **Images never leave your device.**
- No servers, no uploads, no network calls, no analytics, no cookies, no accounts.
- No external fonts, scripts, or libraries — the whole app is one self-contained `index.html`.

## Repository contents

```
index.html   # the complete Paper Grain Lab v2 app (single file, zero dependencies)
README.md
```

## Local preview

Just open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy to Cloudflare Pages (zero build)

1. In the Cloudflare dashboard, go to **Workers & Pages → Create → Pages → Connect to Git** and select this repository (`kkssm1/paper-grain-lab`), branch `main`.
2. Set the build options:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
3. Click **Save and Deploy**. No environment variables or build step are needed.

## Full kit

**Editorial Paper Grain Kit ($5 on Gumroad):** https://kkssm.gumroad.com/l/fldblf

- 5 textures — Clay, Nocturne, Heavy Grain, Fine Overlay, Transparent
- 2048 × 2560 px PNGs · 2 palettes · application guide
- Ready for Figma, Canva, Photoshop & Procreate
- Personal & commercial use · instant download

---

© Sungmin Shin Studio. Runs 100% in your browser. Images never leave your device.
