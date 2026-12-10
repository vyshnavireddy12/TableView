# TableView WebAR menu

A static, mobile-first menu that tracks a printed image in the phone browser and places one GLB dish model at a time over its printed photo. It uses MindAR image tracking 1.2.5 and Three.js 0.160.0 from jsDelivr; there is no build step.

## Files

- `index.html` — AR experience and the editable `dishes` configuration array.
- `compile.html` — in-browser MindAR target compiler.
- `menu/sample-menu.svg` — self-contained sample menu artwork. Print it at a consistent size for the sample target.
- `targets.mind` — compiled image target used by the AR page.
- `models/` and `thumbs/` — sample GLB models and dish thumbnails.

## Replace the menu and compile a target

1. Make your menu image. Use the same image, crop, and orientation for printing and scanning; keep it sharp, high contrast, and rich in unique visual detail. PNG, JPEG, and WebP are recommended; the self-contained sample SVG can also be compiled directly.
2. Replace `menu/sample-menu.svg` with your own artwork if you want it shown on the start screen. Update the image path in `index.html` if you use another location. Update `menuImageAspect` in `index.html` to `image height / image width` for your target.
3. Open `compile.html` on a local web server or on the deployed HTTPS site, choose the exact menu image, and press **Compile target**. PNG/JPEG/WebP are recommended; the provided self-contained sample SVG is also supported. The image is processed in your browser.
4. Save the downloaded file as `targets.mind` beside `index.html`, replacing the existing target. Deploy the new target and the matching printed menu together.

You can run a local static server from this folder, for example `python3 -m http.server 8000`, and visit `http://localhost:8000/`. Camera access generally requires HTTPS; localhost is treated as a secure context by modern browsers.

## Measure dish positions

Edit the single `dishes` array in `index.html`. Each `spot` is measured on the full menu image, from its top-left corner:

- `x`: dish photo centre divided by image width.
- `y`: dish photo centre divided by image height.
- `radius`: approximate photo radius divided by image width.

Both `x` and `y` are fractions from 0 to 1. For example, a photo centre 290 pixels from the left and 368 pixels from the top of a 1000 × 1400 image is `{ x: 0.29, y: 0.263, radius: 0.081 }`. The page converts these to MindAR image coordinates (width 1, origin at the image centre; image y is flipped) using `menuImageAspect` for the target height. Re-measure spots and update the aspect ratio after changing the menu artwork or its crop.

## Add your own 3D dishes

1. Export each dish as a `.glb` file. A phone scan made with Polycam or another GLB-capable scanner is a good starting point; clean up the mesh and textures and keep the file size suitable for mobile data.
2. Copy the file to `models/<id>.glb`. Prefer a model whose vertical axis is Y and whose base rests near its origin. The page scales the model to the configured photo spot and places it on the menu.
3. Add or edit the corresponding entry in the `dishes` array: `id`, `name`, `price`, one-line `description`, `model`, `thumb`, and `spot`. Add a square thumbnail at `thumbs/<id>.png`.
4. Confirm the model, thumbnail, and dish id all match. Keep the menu image and `targets.mind` in sync.

## Deploy and make a QR code

1. Deploy this folder as a static site on Netlify (for example, drag the folder into Netlify Drop or connect the folder's Git repository). No build command or publish directory is needed; `index.html` is at the site root.
2. Open the deployed HTTPS URL on a phone in Chrome or Safari. The customer taps **Start camera** to grant camera access, then points at the matching printed menu. Avoid opening the link inside Instagram, WhatsApp, or another in-app browser.
3. Create a QR code that points to the deployed URL, print it on your table card, and test the complete scan flow on a real phone. The existing `table-card.html` can also generate printable table QR cards.

The sample `.glb` files and menu artwork are examples; replace the models and target with your own before using this for a real restaurant.
