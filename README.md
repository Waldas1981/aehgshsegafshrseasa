# Gartic Draw Assistant

A browser-console drawing helper for Gartic Phone. It can generate a full-color image from a prompt, trace smooth vector contours from generated/imported images, find visible game color swatches and labelled tools, and try the game's fill/bucket tool to color closed regions. It also retains a local keyword sketcher and an optional browser-native AI vector mode.

## Use it

1. Join a Gartic Phone drawing round where assistance is welcome.
2. Open DevTools (`F12` or `Ctrl+Shift+I` / `Cmd+Option+I`) and choose **Console**.
3. Copy the entire current [`gartic-draw-assistant.js`](./gartic-draw-assistant.js) into the console. Running the updated script replaces an already-open assistant.
4. Enter a prompt and click **Generate full-color image online**, or import a local image. Use the **Smooth color illustration** mode and inspect the preview.
5. Click **Find drawing board**. The assistant reports visible palette swatches and labelled tools it could identify. Choose the correct canvas if multiple boards are listed, then click **Draw on board**. The default input mode sends both pointer and mouse events; if needed, stop and try Pointer-only or Mouse-only. Keep the game's palette/tool bar visible.
6. You can run **Draw on board** again without reloading the script. Press **Esc** to stop.

## Limits

- Online image generation sends the prompt text to Pollinations.ai. Do not enter private information. Local image files are processed in the browser and are not uploaded by this script.
- Images are traced into smooth color contours. The helper maps the screenshot's 3×6 color palette and 2×5 tool grid relative to the selected board, selects Pencil before drawing (rather than leaving Eraser active), and tries the Fill tool for closed regions. It also uses accessible labels when the game provides them. Gartic's live layout can change, so check the board/tool report before drawing.
- The script dispatches synthetic events. Browser-console JavaScript cannot create trusted hardware mouse input, and Gartic may ignore synthetic strokes or tool clicks. If the game ignores them, a console-only script cannot force the game to accept them; use the preview as a guide or use a permitted desktop automation tool.
- The optional browser-native AI vector mode depends on the experimental `LanguageModel` API. The keyword sketcher is not generative AI.
- Use drawing assistance only where allowed by the game's rules and your room.
