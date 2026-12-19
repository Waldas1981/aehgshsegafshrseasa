# Gartic Draw Assistant

A self-contained browser-console drawing helper for Gartic Phone. It can generate a full-color illustration from a prompt through Pollinations.ai, convert local or generated images into color pixel-art strokes, preview them, and attempt to select matching colors from the game's visible palette. A local keyword sketcher and optional browser-native AI vector generator are also included.

## Use it

1. Open Gartic Phone and join a round where drawing assistance is welcome.
2. Open DevTools (`F12` or `Ctrl+Shift+I` / `Cmd+Option+I`) and choose **Console**.
3. Open [`gartic-draw-assistant.js`](./gartic-draw-assistant.js), copy the whole file, and paste it into the console. Review code before running it. Some browsers require typing `allow pasting` first; only do that for code you have inspected and trust.
4. Enter a description and select **Generate full-color image online**. This sends the prompt to Pollinations.ai and can take a while or be rate limited. Or import a local image. Choose **Color pixel-art** or **Monochrome outline**, then inspect the preview.
5. Choose **Find drawing board**, select the game canvas if needed, and click **Draw on board**. If it doesn't respond, stop and try another **Input compatibility** mode (Pointer, Mouse, or both). The assistant attempts to find matching visible palette swatches. If it reports missed colors, keep the palette visible or choose colors manually. Press **Esc** to stop.

## Important limits

- Online image generation sends the text prompt to Pollinations.ai. Do not enter private information. Imported local images are processed in the browser and are not sent to the generator.
- The full-color conversion is pixel-art style, not an exact photo reproduction. It uses a limited palette and detects/attempts to click nearby palette swatches; it cannot guarantee the game exposes its palette in a detectable way.
- Console scripts can dispatch synthetic pointer/mouse events, but cannot create trusted physical hardware clicks. Gartic Phone or browser security may reject these events, and the site's canvas/event handling can change. Input modes are best-effort compatibility options, not a guarantee.
- The optional browser-native AI vector button only works where the experimental `LanguageModel` API is available. The local prompt sketcher is not generative AI.
- Use drawing automation only where it is acceptable to the people in the room and consistent with the game's rules.
