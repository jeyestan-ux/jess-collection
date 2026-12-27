# Jess Collection

A photo collage maker that runs in the browser. It's a single file, `index.html`, with no build step.

## Features

- Canvas size presets (square, 4:5, story, 16:9, prints, Letter, A4 and more) or any custom size in pixels
- Grid layouts for 1 to 20 photos, with frames you can resize by dragging the lines between them
- Freestyle mode, where you move, resize and rotate photos freely
- Sliders for spacing and rounded corners, plus borders and shadows in freestyle mode
- Backgrounds: solid colors, patterns, a blurred photo, and an eyedropper
- Text with preset styles, fonts, colors and effects
- Undo and redo
- Export to JPEG (the default), PNG or WebP at 1×, 2× or 3× size

## Running it

Open `index.html` in a browser. Logging in needs `crypto.subtle`, so serve the file over https or from `localhost`, for example with `python3 -m http.server`.

## Login

The app opens behind a password screen. The page stores only a SHA-256 hash of the password, not the password itself. This is a simple lock that runs in the browser, not real security, because anyone with the file can get past it.
