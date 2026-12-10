# Light Saver tube design previewer

A web tool that shows what a design looks like printed on a 1000 mm tube (Ø32 mm outside, Ø30 mm bore).

## Features

- Upload, drag and drop, or paste (Ctrl+V / ⌘V) a design, or use the Light Saver logo
- Repeat the design all the way up the tube, as one ring, or as a single copy
- Set one copy to wrap all the way round, two side by side, or up to 12 across
- Run the design horizontally or vertically
- Use it as a single label or stretch it over the whole tube
- Draw your own design in draw mode
- Change the tube colour and finish (metal, gloss, matte, cardboard)
- Download a snapshot of the 3D view
- Download a print sheet: a 300 dpi PNG at the exact wrap size of 100.5 × 1000 mm

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub, for example `light-saver-tube-previewer`.
2. Click **Add file → Upload files** and drag in everything from this folder: `index.html`, `README.md`, `.nojekyll` and the `assets` folder. Then click **Commit changes**.
   - `.nojekyll` is a hidden file. If your computer hides it, you can leave it out because the site works without it.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, then click **Save**.
5. Wait a minute or two and refresh the page. Your link appears at the top, for example:
   `https://YOUR-USERNAME.github.io/light-saver-tube-previewer/`

## Run it on your own computer

You can also double-click `index.html` to open it in a browser. It needs an internet connection, because it loads the 3D library (three.js) and the font from the web.

## Printing the wrap

The print sheet is 100.5 mm wide (the tube's outside circumference, π × 32 mm) and 1000 mm tall. Its top edge is the top of the tube. The sheet's left and right edges meet at the back of the tube.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `assets/light-saver-logo.svg` | Logo, sharp at any size, transparent background |
| `assets/light-saver-logo.png` | Logo, 4000 px wide, transparent background |
| `assets/light-saver-icon.svg` | Browser tab icon |
