# Gartic Draw Assistant

A browser-console drawing helper for Gartic Phone. It can inspect the current round and board, read visible game prompts, offer several remote image-model and art-direction choices, map the screenshot's palette/tool layout, and draw images in contour/fill/ink stages with a proximity-based stroke route. It also retains a local keyword sketcher and optional browser-native AI vector mode.

## Use it

1. Join a Gartic Phone drawing round where assistance is welcome.
2. Open DevTools (`F12` or `Ctrl+Shift+I` / `Cmd+Option+I`) and choose **Console**.
3. Copy the entire current [`gartic-draw-assistant.js`](./gartic-draw-assistant.js) into the console. Running the updated script replaces an already-open assistant.
4. Click **Read prompt from Gartic** to extract visible game text (or use **Read prompt + generate image**), then inspect/edit the prompt. If the game paints text only as an image and browser OCR is unavailable, type it manually. Or import a local image. Review the preview.
5. Click **Find drawing board**, then **Inspect game state** if you want to refresh the detected round, canvas input handlers, active tool, palette, and toolbar map. If multiple boards are listed, choose the drawing surface.
6. **Gartic server draw (experimental)** is selected by default. After loading the assistant, make one ordinary brush stroke on the game board so the script can capture the current connection; click **Inspect game state** and confirm the socket and turn are captured, then click **Test stroke** before drawing. You can switch to simulated input under **Input compatibility** if desired. The other modes send synthetic button-down/drag/button-up events. To try the supplied anime reference, click **Load & draw the provided test image**; it uses an embedded reduced copy, traces it into color regions, and starts drawing. Or choose **Draw on board** after generating/importing another image.
7. The **Gartic tool selector** can select Pencil, Eraser, shape tools, Fill, Undo/Redo, brush sizes, or Done. **Visible game/page buttons** lists accessible buttons so you can explicitly activate one. **Draw on board** selects Pencil and medium size automatically and can be run repeatedly. Press **Esc** to stop.

## Limits

- Image generation forwards the detected/typed prompt to Pollinations.ai with a visual style brief. Do not include private information. Local image files are processed in the browser and are not uploaded by this script. The third-party service applies its own content rules; this tool does not bypass them and cannot force a rejected prompt to generate.
- Choose a remote image model (Flux, Z-Image, Klein, or GPT Image) and an art direction; **Realistic concept art** is now the default. The generation prompt requests smooth tonal transitions, natural textures, and curved edges rather than pixel/mosaic blocks. Availability varies; a failed non-default model falls back to Flux. These are provider models, not models bundled in the pasted script.
- Image paths are ordered by color layer and nearby endpoints rather than simple top-to-bottom scan order. The image path traces at 256×256 working resolution with up to 16 colors, smooths and simplifies curves without coarse pixel scanlines, then draws colored contours and a dark silhouette outline. This is a vector illustration approximation—not a literal human hand or unmodified full-resolution copy.
- In the experimental socket mode, the helper observes the current Gartic WebSocket after an ordinary user stroke, captures the visible turn ID, then submits drawing packets through that authenticated connection. This uses an undocumented, changing game protocol; it may fail, and may not be allowed in every room. The approach was inspected from [a public community userscript](https://github.com/notlun1x/Gartic-Phone-Auto-Draw/blob/main/GarticPhoneDrawBot.user.js); use it only when everyone permits automation. It sends drawing data to Gartic's server; it is not physical mouse input.
- Pointer and Mouse modes still dispatch synthetic events. Browser-console JavaScript cannot create trusted hardware mouse input or move the physical cursor, and Gartic may ignore those modes. Socket mode is a separate experimental protocol path and is not guaranteed to work with current Gartic servers.
- The optional browser-native AI vector mode depends on the experimental `LanguageModel` API. The keyword sketcher is not generative AI.
- Use drawing assistance only where allowed by the game's rules and your room.
