# ollie-encounter

Shopkeeper at Soft Circuit. A shop for translucent electronics and fun jewelry.

**Live page:** [Soft Circuit ✧ Ollie](https://fiji-flower.github.io/ollie-encounter/) — use the buttons or the ← → keys to step through the scene.

## Ollie: First Meeting

The interactive scene on the page:

- **Fiji:** Oh my god, wait. You have the pink ones.
- **Ollie:** The screws?
- **Fiji:** Yeah! Why does nobody make cute screws anymore?
- **Ollie:** Exactly! Hold on. I have something you’re going to like.
- **At the counter:** Ollie clears a space beside her. Fiji reaches for the tiny rose-colored screws before the lid is all the way open.
- **Ollie:** I thought you might pick those.
- **Fiji:** Really?
- **Ollie:** Yeah. Huh.
- **Fiji:** Wait, what?
- **Ollie:** I don’t know. I just felt like I already knew that.
- **Fiji:** Maybe I just look like someone who likes pink screws.
- **Ollie:** You absolutely do.
- **Next visit:** There’s a little compartment of pink screws waiting on the counter. This time Ollie knows exactly how she knew.

## Expression studies

- At work
- Discovery
- Concentration
- Amusement
- Recognition

## Philosophy reader

The page uses a green translucent CRT palette: deep greens, neon green accents, circuit traces and right-angle corners. The translucent "philosophy" icon sits in the bottom-right corner. Hover over it to see the word. Click it to open a scrollable reading panel on the same page. Ollie's ghost stays on the sidebar while the panel is open. The panel loads `philosophy.html`, which shows *The Architecture of Possibility* (AC-PH02) with its animated specimens.

The top of the Part I article has a second icon, "part II: Long version". It opens the longer edition of the essay in the same panel. The long edition is a separate page and is only linked from Part I.

### Pastel color drift

On the scene page (`index.html`), the green background drifts slowly through four colors: green, light blue, light purple and light pink. One full cycle takes about 64 seconds. The change is slow and subtle. The colors of the circuits are complementary to the background color. The glass look and the reflections on the reader panel and the sidebar stay the same. Text, icons, and the rest of the page keep the green CRT look. The drift stops when the browser is set to reduce motion.

### Sticky headers

Both reader pages have a sticky header. The header stays at the top of the panel when you scroll.

- **Part I (`philosophy.html`):** The header holds the *part II: Long version* gem button. The button stays visible while you read.
- **Part II (`philosophy-long.html`):** The header holds the *← part I* back link. The link stays visible while you read.

### Part II: Long version

`philosophy-long.html` is the long edition of *The Architecture of Possibility* (AC-PH02). It uses the same green CRT look as Part I. The essay plates use soft circuit art and animations, retinted to the green CRT palette. The *← part I* link opens Part I again in the same panel.

## Files

- `index.html`: The scene page. GitHub Pages serves this page.
- `Ollie-First-Meeting.html`: An identical copy of `index.html`.
- `philosophy.html`: The Part I reader page.
- `philosophy-long.html`: The Part II long version reader page.
