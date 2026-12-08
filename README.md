# Glass Letter Maker

Smoked-glass 3D lettering in the style of the Frontier "solana" opener: thin dark glass
slabs, soft rounded rims, grime, and a light behind the glass that shows crisp through the
gaps and frosted where the glass covers it.

## Open it

**On the web:** https://standrew0x.github.io/glass-letter-maker/ (Chrome or Edge).

**On your computer:** double-click `glass-letter-maker.html`. Keep `font-data.js` next to it.
It loads three.js from the jsdelivr CDN, so it needs an internet connection the first time.

It is one HTML page with no build step: edit `glass-letter-maker.html` and reload.

## Use it

1. **Word**: type anything. Any case. Load your own `.otf`/`.ttf` with *Font file*.
2. **Word in 3D**: shape the word itself.
   - *Tip back*, *Turn*, *Lean* rotate the whole word.
   - *Bend* wraps it round a curve (positive bends the ends toward you).
   - *Twist* fans the letters' angles along the word.
   - *Stagger* pushes alternate letters forward and back.
   - *Depth ramp* sends one end of the word away from you.
   - *Scatter* tumbles each letter a little; *New scatter* re-rolls it.
   - *Reset shape* puts everything back flat.
3. **Camera**: the letter-pair buttons (`ra`, `ae`, …) jump to a reference-style close-up
   with the light on the edge. *Whole word* fits the word in frame; *Straight on* clears
   orbit, tilt and roll.
   - Sliders: *Distance*, *Orbit* (round the side), *Tilt* (over the top), *Roll*,
     *Lens* (wide to telephoto), *Pan X/Y/Z*.
   - Mouse on the picture:
     - drag pans
     - **right-drag** (or Alt + drag) orbits
     - scroll zooms
     - **Ctrl + scroll** changes the lens
     - **Shift + drag** moves the light
4. **Glass**: *Smoke tint* (how dark), *Grime* (smudges, and how much they scatter light),
   *Edge light* (rim highlights). *Light turn* / *Light height* swing the studio lights round,
   which moves where the rims catch. *New grime pattern* re-rolls the smudges.
5. **Light behind the glass**: a coin ($ € £ ₦), a coin stack ($ £ € at different depths, so
   they shift as you orbit), card, swap arrows, lightning bolt, globe, shield + check, send
   (paper plane), check, disc, ring, arrow tile, or **your own image** (PNG with transparency
   works; the Raenest mark is at `../assets/brand/raenest-icon-white.png`). *Colour* tints the
   light (White, Lime #E6FF00, Blue #4F3FD7 or any colour); white keeps the whole picture black
   and white. *Behind by* sets how far behind the letters it sits, *Spin* rotates it. Untick it
   for plain letters. Making your own: one bold filled shape, thick strokes, white on
   transparent, about 1024px square — the smoked glass blurs away anything thin.
6. **Export**: aspect (16:9, 9:16, 1:1, 4:5), 1080p or 4K, black or **transparent** background.
   Transparent PNGs are straight alpha: letters solid, glow soft, so they sit over anything.
7. **Settings**: *Copy settings* puts the whole look on your clipboard; paste it into a note.
   *Load settings…* brings it back, so you can rebuild a shot exactly or keep one per shot.

## Tips for cutting it into a video

- The reference cuts every 3–4 frames between close-ups of different letter pairs. Export one
  PNG per pair (the buttons make each one a click), and cut them on a fast beat.
- For motion inside a shot, export the same framing twice with the light (or pan) moved a
  little, and slide/scale between them in your editor, or just push in on one 4K frame.
- Keep the light off if you plan to put your own logo behind the letters in the edit;
  note the glass only glows for lights that are in the maker, not ones added later.

## Credits

- Default font: Inter Display Medium by The Inter Project Authors, SIL Open Font License 1.1
  (`FONT-LICENSE.txt`). It is embedded in `font-data.js`.
- 3D: [three.js](https://threejs.org) (MIT), loaded from the jsdelivr CDN.
