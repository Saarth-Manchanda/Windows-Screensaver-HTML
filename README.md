# Windows-Screensaver-HTML

A collection of small HTML screensavers. Each one is a single HTML file that runs in the browser. Open a file, go fullscreen, and let it run.

## How to use

1. Download or clone this repo.
2. Open any `.html` file in Chrome, Edge, or Firefox.
3. Press `F11` (or use the in-page fullscreen key or button) to go fullscreen.
4. To exit fullscreen, press `F11` or `Esc`.

Some files load Tailwind CSS from a CDN (`developer_excuses_screensaver.html`, `improved maze.html`, `maze_clock_screensaver.html`). These need an internet connection for the layout styles. All other files work offline.

---

## Screensavers

### Interactive Vertical Rods — `rods_fullscreen.html`

[![Vertical Rods](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/rods_fullscreen.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/rods_fullscreen.png)

A grid of flat vertical rods on a dark background. Rods light up in amber and yellow at random, like a filament heating up. Rods near the cursor glow brighter. A click or tap sends an expanding ring burst that lights the rods it touches. No gradients and no blur, so it stays smooth at high frame rates.

- **Move the cursor:** nearby rods glow
- **Click or tap:** send a glow burst
- **Hint:** the small status pill hides when you stop moving

### Word Stream — `Word stream clean.html`

[![Word Stream](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/word-stream.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/word-stream.png)

A terminal-style canvas full of rows of random grey letters. Words from a tech word list appear on the grid and light up in bright green, then fade back to rest. New words never repeat until the whole list has been used.

- **Click or `F`:** toggle fullscreen
- **`Space`:** pause or resume

### Developer Excuses — `developer_excuses_screensaver.html`

[![Developer Excuses](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/developer-excuses.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/developer-excuses.png)

A minimalist screen that types out classic developer excuses in a monospace typewriter style. It types like a person: it makes random typos, pauses, backspaces, and fixes them. When an excuse is done, it waits so you can read it, then backspaces it away and types the next one.

- **Click or `Space`:** skip to the next excuse
- **`D`:** switch between light and dark mode

### Icon Grid — `icons.html`

[![Icons](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/icons.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/icons.png)

A grid of white line icons on a soft pastel background. A few icons glow bright at random, and icons near the cursor get a small brightness and size bump. In the center, the word "Hello" cycles through other languages (Hola, Bonjour, नमस्ते, こんにちは, and more).

- **Double-click or `F`:** toggle fullscreen
- **`C` or `→`:** next color palette
- **`←`:** previous palette
- **URL option:** add `?palette=lavender` to set the palette. Options: `green`, `pink`, `lavender`, `sky`, `mint`, `peach`, `butter`, `lilac`, `drift`. The last palette you chose is remembered.

### Maze Clock — `maze_clock_screensaver.html`

[![Maze Clock](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/maze-clock.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/maze-clock.png)

A maze generator and solver with a digital clock in the top-right corner. It carves a new maze one step at a time with a bright head, then solves it and lights the winning path. After a short pause, it starts again. The clock shows the time in a blocky bitmap font.

- **`Space`:** pause or resume
- **`N`:** generate a new maze
- **`F`:** toggle fullscreen
- **On-screen buttons:** Pause, New Maze, Fullscreen

### Improved Maze Clock — `improved maze.html`

[![Improved Maze Clock](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/improved-maze.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/improved-maze.png)

A faster, smoother version of the maze clock. It uses fixed steps per second instead of steps per frame, adds a glow trail where the maze is carved, adds a colored search trail for the solver, and reveals the winning path cell by cell. The color shifts from blue to pink as a maze is built. The clock sits in a framed box in the top-right.

- **`Space`:** pause or resume
- **`N`:** generate a new maze
- **`F`:** toggle fullscreen
- **On-screen buttons:** Pause, New Maze, Fullscreen

### Word Clock (Circle) — `word-clock-circle.html`

[![Word Clock Circle](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/word-clock-circle.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/word-clock-circle.png)

A clock made of three rings of words. The inner ring holds the 12 hour words, the middle ring holds 60 minute words, and the outer ring holds 60 second words. The current hour, minute, and second words light up and sit at the right edge of each ring as the time moves. A sentence on the right reads the time in words, for example: "Eleven fifty-eight and twenty-one seconds". Words near the mouse glow.

- **Double-click or `F`:** toggle fullscreen

### Word Clock (Grid) — `word-clock.html`

[![Word Clock](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/word-clock.png)](https://raw.githubusercontent.com/Saarth-Manchanda/Windows-Screensaver-HTML/main/screenshots/word-clock.png)

A 15 × 16 grid of letters that spells the time in words. The active words light up in warm white, for example "TWO MINUTES TO TWELVE". When the time changes, the old letters break apart, drift, spin, and fade, and the new letters gather back in. Dim letters near the hidden cursor get a soft grey glow.

- **Fullscreen:** use `F11` in your browser (the page has no fullscreen key)

---

## License

MIT. See [LICENSE](LICENSE).
