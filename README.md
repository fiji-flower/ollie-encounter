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

All three reader pages have a sticky header. The header stays at the top of the panel when you scroll.

- **Part I (`philosophy.html`):** The header holds the *part II: Long version* gem button. The button stays visible while you read.
- **Part II (`philosophy-long.html`):** The header holds the *← part I* back link. The link stays visible while you read.
- **Profile (`profile.html`):** The header shows the archive name and *PROFILE · OLLIE · SC–003*.

### Part II: Long version

`philosophy-long.html` is the long edition of *The Architecture of Possibility* (AC-PH02). It uses the same green CRT look as Part I. The essay plates use soft circuit art and animations, retinted to the green CRT palette. The *← part I* link opens Part I again in the same panel.

## Profile reader

The translucent "profile" icon sits in the bottom-left corner. Hover over it to see the word. Click it to open Ollie's profile in a second scrollable panel on the left side of the page. Ollie's ghost sits on the right edge of this panel, a mirror of the side it takes in the philosophy panel. The panel loads `profile.html`, which shows the character profile in the same green CRT style: the cover, the creator archive, the spectral taxonomy, the six GPS notes, four expression studies with animated Ollie stages, the bench inventory, possible scenes, the shop blockout and the archive connections.

The profile panel and the philosophy panel sit on different sides of the screen. You can keep both open at the same time. On screens 700 pixels wide or more, the two panels share the width side by side. Each panel has its own close button, and the Escape key closes both.

## Files

- `index.html`: The scene page. GitHub Pages serves this page.
- `Ollie-First-Meeting.html`: An identical copy of `index.html`.
- `philosophy.html`: The Part I reader page.
- `philosophy-long.html`: The Part II long version reader page.
- `profile.html`: The Ollie profile reader page.
