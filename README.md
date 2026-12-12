# Ambient Mode

A one-file rebuild of the glow YouTube puts around the video player in Ambient Mode, made with plain JavaScript and canvas. No framework and no build step.

**Live demo:** https://dimaac.com/projects/ambient-glow

## How it works

- **Two tiny canvases:** each is 110 by 75 pixels, stacked behind the player and scaled up by CSS. The small size is what keeps the glow cheap.
- **One snapshot:** every 5 seconds the video is drawn into the front canvas with a 5px blur at 40% opacity, on top of a fresh coat of the page's dark colour.
- **The cross fade:** before each new snapshot, the old one is copied to the back canvas. The front canvas then fades in over 5 seconds in 75 steps, so the colours drift slowly instead of jumping.
- **Six films:** click one in the list and the player switches, the title changes and the glow restarts when the first frame has loaded.

Open `index.html` in any modern browser. Everything is in that one file, next to the `posters` folder and `avatar.jpg`.

## Credits

- The six films are streamed from [Pexels](https://www.pexels.com) by URL and are not stored in this repo. They belong to their creators and are used under the Pexels license.
- Font: [Roboto](https://fonts.google.com/specimen/Roboto) (Apache License 2.0), loaded from Google Fonts.
- Ambient Mode is a YouTube feature. This demo is an independent rebuild and is not affiliated with YouTube.
