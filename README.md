# memorybook-stickers

Extra sticker packs for MemoryBook. The site reads `manifest.json` from this repo and shows each pack in the sticker picker, under the built-in stickers.

## Add a sticker

1. Draw it as one SVG file in the MemoryBook style. [STYLE.md](STYLE.md) has the rules, the palette and a prompt you can paste into any AI chat.
2. Put the file in its pack's folder, for example `packs/starter/dog.svg`.
3. Add a line for it to that pack in `manifest.json`:

   ```json
   { "id": "dog", "label": "Dog", "w": 100, "h": 92, "file": "packs/starter/dog.svg" }
   ```

4. Commit to `main`. The sticker shows in the picker within about 15 minutes.

## Add a pack

Add a new folder under `packs/` and a new entry in the `packs` list in `manifest.json`, with an `id` and the `name` shown in the picker.

## Rules the site checks

- **`id`:** lowercase letters, numbers and dashes, unique within its pack. Don't rename or remove a sticker that's already on a page, or it will disappear from that page.
- **`w` and `h`:** the sticker's size on the page in pixels, 32 to 240, in the same ratio as the SVG's `viewBox`.
- **`file`:** a path to an `.svg` file in this repo, 200 KB at most.
- **SVG content:** shapes, text, patterns and gradients only. The site removes scripts, `<style>`, `<image>`, `<foreignObject>`, event handlers and links to other files before drawing a sticker, so anything that relies on them won't show.

## Layouts and frames

The site also reads page layouts from `layouts/manifest.json` and photo frames from `frames/manifest.json`. They show in the editor under the built-in ones, as **More layouts** and **More frames**.

### Add a frame

1. Draw the frame as one SVG. It's stretched over the photo's whole box, so draw it for a 3:4 box (`viewBox="0 0 300 400"`), or 1:1 for a round one, and add `preserveAspectRatio="none"`.
2. Leave a hole where the photo shows: draw the border as one path with the outer edge and the window, with `fill-rule="evenodd"`.
3. Add it to `frames/manifest.json`:

   ```json
   { "id": "scalloped", "label": "Scalloped", "file": "frames/scalloped.svg",
     "window": { "x": 11.33, "y": 8.5, "w": 77.33, "h": 83 } }
   ```

   `window` is where the photo shows, in percent of the frame's box. Add `"shape": "ellipse"` for a round window.

### Add a layout

Add an entry to `layouts/manifest.json` with an `id`, a `label` and its `slots`. Slots are in page pixels, on a page 460 wide and 640 tall. Keep photos above 590 so the page number stays clear.

- **Photo slot:** `{ "x": 10, "y": 10, "w": 290, "h": 380, "r": -4, "frame": "gilded" }`. `r` (tilt in degrees, -45 to 45) and `frame` are optional. A frame is a built-in one (`polaroid`, `tape`, `circle` and so on) or the `id` of a frame in `frames/manifest.json`.
- **Text slot:** `{ "kind": "text", "x": 30, "y": 500, "w": 400, "h": 60, "font": "Caveat", "size": 28, "align": "center" }`. The fonts are Inter, Playfair Display, Lora, Georgia, Caveat, Dancing Script, Pacifico, Amatic SC, Special Elite and Courier New.

A layout has at most 12 slots and needs at least one photo slot. Don't rename or remove a frame that's on a page, or that photo loses its frame.
