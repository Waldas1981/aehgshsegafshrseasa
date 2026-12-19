# Gartic Draw Assistant

A browser-console drawing helper for Gartic Phone. It can inspect the current round and board, read visible game prompts, offer several remote image-model and art-direction choices, map the screenshot's palette/tool layout, and draw images in contour/fill/ink stages with a proximity-based stroke route. It also retains a local keyword sketcher and optional browser-native AI vector mode.

## Use it

1. Join a Gartic Phone drawing round where assistance is welcome.
2. Open DevTools (`F12` or `Ctrl+Shift+I` / `Cmd+Option+I`) and choose **Console**.
3. Copy the entire current [`gartic-draw-assistant.js`](./gartic-draw-assistant.js) into the console. Running the updated script replaces an already-open assistant.
4. Click **Read prompt from Gartic** to extract visible game text (or use **Read prompt + generate image**), then inspect/edit the prompt. If the game paints text only as an image and browser OCR is unavailable, type it manually. Or import a local image. Review the preview.
5. Click **Find drawing board**, then **Inspect game state** if you want to refresh the detected round, canvas input handlers, active tool, palette, and toolbar map. If multiple boards are listed, choose the drawing surface.
6. Click **Test stroke** first to check input. To try the supplied anime reference, click **Load & draw the provided test image**; it uses an embedded reduced copy, traces it into color regions, and starts drawing. Or choose **Draw on board** after generating/importing another image.
7. The **Gartic tool selector** can select Pencil, Eraser, shape tools, Fill, Undo/Redo, brush sizes, or Done. **Visible game/page buttons** lists accessible buttons so you can explicitly activate one. **Draw on board** selects Pencil and medium size automatically and can be run repeatedly. Press **Esc** to stop.

## Limits

- Image generation forwards the detected/typed prompt to Pollinations.ai with a visual style brief. Do not include private information. Local image files are processed in the browser and are not uploaded by this script. The third-party service applies its own content rules; this tool does not bypass them and cannot force a rejected prompt to generate.
- Choose a remote image model (Flux, Z-Image, Klein, or GPT Image) and an art direction. Availability varies; a failed non-default model falls back to Flux. These are provider models, not models bundled in the pasted script.
- Image paths are ordered by color layer and nearby endpoints rather than simple top-to-bottom scan order. The drawing sequence is color-region contours, attempted bucket fills, then a dark silhouette outline, with small timing variation. This is a vectorized approximation of the generated picture, not a literal human hand or full-resolution copy.
- The helper reads the visible round/canvas and exposed event handlers, watches tool state changes, hit-tests the actual topmost element under each stroke point, and maps the screenshot's 3×6 palette and 2×5 tool grid. It selects Pencil and a medium brush before drawing. Gartic's live layout can change, so use **Inspect game state** and **Test stroke** first.
- The script dispatches synthetic events. Browser-console JavaScript cannot create trusted hardware mouse input, and Gartic may ignore synthetic strokes or tool clicks. If the game ignores them, a console-only script cannot force the game to accept them; use the preview as a guide or use a permitted desktop automation tool.
- The optional browser-native AI vector mode depends on the experimental `LanguageModel` API. The keyword sketcher is not generative AI.
- Use drawing assistance only where allowed by the game's rules and your room.
