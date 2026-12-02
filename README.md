better alternative: [Hitbench](https://github.com/Hokichi/Hitbench)

mine is still here if you need a web based one (why would you)

# Hitsound Studio

hitsounding for osu! in the browser, lanes instead of the mania diff trick

live at https://hitsound.vivlos.dev

everything runs in your browser, your .osz never leaves your pc

## what it does

- lanes, each one is a sample set + addition + custom index + volume. add, rename, reorder, mute, solo
- uses the custom samples in your .osz if they're there
- waveform at the top, with the louder hits marked
- snaps to the map's timing (1/1 up to 1/16)
- ghost notes: shows the circles and sliders from any diff so you can hitsound against them
- importing a diff that already has hitsounds turns them into lanes
- exports a hitsound diff, one circle per timestamp in the middle of the screen, plus green lines for volume and sample set
- copier: puts the hitsounds onto your other diffs (heads, repeats, tails, spinners, volumes) without touching their sv
- download as .osu or a new .osz

## running it yourself

```bash
git clone https://github.com/Afterlight0338/hitsound-studio.git
cd hitsound-studio
npm install
npm run dev
```

then open http://localhost:5173

`npm test` runs the tests, `npm run build` puts the site in `dist/`

## keys

| key | what |
| --- | --- |
| Space | play / pause |
| Home | back to start |
| Left / Right | move by one snap |
| 1 to 6 | snap 1/1, 1/2, 1/4, 1/3, 1/6, 1/8 |
| G | ghost notes on / off |
| click | place a note / select |
| drag | box select |
| Ctrl + drag | paint notes |
| right click (drag) | delete / erase |
| Ctrl + Z | undo |
| Ctrl + Y, Ctrl + Shift + Z | redo |
| Ctrl + C or C | copy |
| Ctrl + X | cut |
| Ctrl + V or V | paste at the playhead |
| Delete, Backspace, X | delete selected |
| Ctrl + A | select all |
| Escape | deselect |
| Ctrl + wheel | zoom |
| Shift + wheel | scroll |
| middle drag, Alt + drag | pan |

## license

MIT
