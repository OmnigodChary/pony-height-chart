# Pony Height Chart

A static, no-dependency height comparison page for GitHub Pages.

## Files

- `index.html`: the complete page, styles, chart, controls, and interaction code.
- `silhouettes/`: add the seven transparent PNG files listed below.

## Required PNG files

Place these exact filenames inside `silhouettes/`:

- `changeling.png`
- `mare.png`
- `stallion.png`
- `foal.png`
- `twilight.png`
- `luna.png`
- `celestia.png`

Use transparent PNGs. Crop each image closely so the highest point of the silhouette reaches the top edge and the bottom of its hooves reaches the bottom edge. Do not leave transparent padding above the head or below the hooves. Keep the original proportions; the page sets image height and calculates width automatically.

A consistent standing pose and silhouette style make comparisons easier. A canvas around 512 pixels tall or larger is suitable. The file dimensions do not need to match each other.

## Heights built into the page

| Figure | Height |
|---|---:|
| Twilight | 1.5197985 m |
| Stallion | 1.6856396 m |
| Luna | 1.97072773 m |
| Celestia | 2.27134721314 m |
| Foal | 0.800146787 m |
| Mare | 1.31400252 m |

The selected Changeling starts at 1.50 m only as an editable starting value. It is not treated as a fixed changeling height.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `pony-height-chart`.
2. Upload `index.html` to the repository's root.
3. Create a `silhouettes` folder and upload all seven PNGs into it.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select the `main` branch and the `/ (root)` folder, then save.
7. After GitHub publishes the site, its address will be `https://YOUR-USERNAME.github.io/pony-height-chart/`.

The site does not need Node.js, a framework, a package manager, or a build step.
