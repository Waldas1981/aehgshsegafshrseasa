# Gartic Draw Assistant

A self-contained browser-console drawing helper for Gartic Phone. It provides a local prompt-to-outline sketcher, image-to-edge conversion, preview, drawing-board picker, three input-event modes, and an optional connection to a browser's built-in language model.

## Use it

1. Open Gartic Phone and join a round where drawing assistance is welcome.
2. Open DevTools (`F12` or `Ctrl+Shift+I` / `Cmd+Option+I`) and choose **Console**.
3. Open [`gartic-draw-assistant.js`](./gartic-draw-assistant.js), copy the whole file, and paste it into the console. Review code before running it. Some browsers require typing `allow pasting` first; only do that for code you have inspected and trust.
4. Enter an idea. Choose **Generate with built-in AI** if your browser exposes its experimental `LanguageModel` API, or **Make sketch** for the offline keyword-based sketcher. Imported images are processed locally. Review the preview.
5. Choose **Find drawing board**, then press **Draw on board**. If strokes do not appear, stop and try another **Input compatibility** mode (Pointer, Mouse, or both). Press **Esc** to stop. Run the script again to remove the panel.

## Important limits

- The optional AI button uses a browser-provided model only when that experimental API is available and enabled. The script does not bundle a large AI model or send prompts to a cloud service. If the API is unavailable, use the local sketcher or image conversion; these are not generative AI and have limited subject recognition.
- Console scripts can dispatch synthetic pointer/mouse events, but cannot create trusted physical hardware clicks. Gartic Phone or browser security may reject these events, and the site's canvas/event handling can change. The input modes are compatibility attempts, not a guarantee. If the game rejects them, use the preview as a tracing reference.
- Imported images stay in the browser; no API key is requested and no image upload is performed.
- Use drawing automation only where it is acceptable to the people in the room and consistent with the game's rules.
