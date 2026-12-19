# Gartic Draw Assistant

A self-contained browser-console sketch helper for Gartic Phone. It creates a small movable panel with a prompt-to-outline sketch builder, a local image-to-edge-outline converter, a preview, drawing-board picker, and start/stop controls.

## Use it

1. Open Gartic Phone and join a drawing round where using drawing assistance is welcome.
2. Open browser DevTools (`F12` or `Ctrl+Shift+I` / `Cmd+Option+I`) and choose **Console**.
3. Open [`gartic-draw-assistant.js`](./gartic-draw-assistant.js), copy the entire file, and paste it into the console. Review code before running it. Some browsers require typing `allow pasting` first; only do that for code you have inspected and trust.
4. Enter a short drawing idea and choose **Make sketch**, or import a high-contrast image. Review the preview.
5. Choose **Find drawing board**, select the game canvas if there is more than one, then press **Draw on board**. Press **Esc** or the button again to stop. Run the script again to close/remove the panel.

## What it does (and does not do)

- Prompt sketches are generated locally from a small set of recognizable subject keywords and simple vector shapes. This is a lightweight prompt interpreter, not a connected or generative AI model; unsupported ideas get a simple fallback sketch.
- Imported images are processed in the browser into a monochrome edge outline. The image is not uploaded or sent to an API.
- It sends synthetic pointer events to the selected canvas. Gartic Phone or the browser may ignore synthetic events, and the page's canvas structure can change. If the game does not accept the strokes, use the preview as a manual tracing reference. The helper cannot guarantee compatibility with the live site.
- Use the tool only when automation is acceptable to the people in the room and consistent with the game's rules.
