# TextileLoop

Frontend-only site for the PDSS project. Plain HTML/CSS/JS, no build step.

## Run in VS Code
1. Unzip, then File > Open Folder > `textileloop`.
2. Install the **Live Server** extension, right-click `index.html` > **Open with Live Server**.
   (Or just double-click `index.html`.)

## Edit
- All code is in `index.html` (CSS in `<style>`, JS at the bottom).
- Colors: the `:root` block at the top of the CSS (`--coral`, `--bg`, ...).
- Pictures: replace files in `images/` keeping the same names, or change the paths in `:root`.
  The current images are generated fabric textures; swap in your own photos any time.
- The About image changes with its selected tab. Update each tab's `data-image`, `data-image-alt`, and `data-caption` values in `index.html` to change the image and its label.
- Explore cards are sample data in the HTML. Add surplus from the dashboard's Supplier view; listings are saved in this browser. Buyer view automatically matches the requested material and quantity against saved listings, then ranks offers by quantity fit on the same device.

## Deploy (free)
- **Netlify:** drag the `textileloop` folder onto app.netlify.com/drop.
- **GitHub Pages:** push the folder to a repo > Settings > Pages > deploy from `main` / root.
- **Vercel:** `npx vercel` inside the folder.
