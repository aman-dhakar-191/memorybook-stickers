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
