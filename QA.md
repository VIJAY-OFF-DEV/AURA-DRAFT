# Visual quality report (vs. braintechArea.mp4, 1892×1080)

Method: reference frames extracted with ffmpeg; the production build was screenshotted with headless Chromium (software GL) at the same viewport at six scroll positions and compared by eye.

## Matches
- Header, dock swap, footer, section order, all copy and labels taken from the video (hero, captions, statement, "Three parts. One mind.", 0.3 ms / 9H / 12 TB), live Zurich clock, 02/03 counter.
- Exploded composition: circuit ring top-left, glass slab centre, matte washer bottom-right, leader lines to each part.
- Blue glow behind the lift-off.

## Not matched
- **Head:** a sculpted but generated mesh (nose, brow, cheeks, chin), not the photoreal skin render in the video. Reads as a smooth stylised mannequin, with stronger blue sheen than the reference; the jaw and neck proportions are still crude.
- **Hand shot:** the video's hand holding the chip is omitted; the chip floats alone.
- **Glass:** still renders as flat translucent grey even with the generated studio HDRI; the reference has bright refraction and a white highlight gradient. Needs a photographic HDRI and a proper transmission setup.
- **Chip scale/angles, camera path and scroll timing:** approximated from frames, not measured. Hero type size and positions are approximate (~±1–2%).
- Not tested: real GPU performance (only software GL), tablet/mobile layouts beyond basic breakpoints, keyboard flow beyond the menu.
