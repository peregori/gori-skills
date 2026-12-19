# Anti-slop check

Slop is UI that looks generated: made from defaults and templates rather than decided for this product and this screen. Run this check on every rendered screen a UI task changes, at desktop and narrow widths and in each theme the product ships. A finding names the element, what is wrong and the fix. Products may keep a pattern they have deliberately accepted; record it once instead of re-arguing it in every review.

## Generic AI look

- Purple-to-blue gradients, gradient text, glows, glass, blurred blobs and floating 3D shapes used as decoration.
- Sparkles, magic wands, robot heads or "AI-powered" badges standing in for saying what the product does.
- Emoji used as icons, or icons from mixed sets and sizes.
- Every section centred, every item in an identical card with an icon in a tinted square.

## Template structure

- Sections that exist because a template had them: a logo wall with no real customers, invented testimonials or numbers, a stats band, three feature cards that repeat the hero.
- An eyebrow label above every heading, a subtitle under every title, and a pill or badge on every item.
- Boxes inside boxes, shadows on resting surfaces, and a border plus a shadow on one edge.
- Layout that ignores its neighbours: edges that do not line up, a spacing rhythm that changes between sections, and heights that jump when a tab changes.

## Product pictures

Pictures of the product are the proof. Sloppy ones undo it.

- Show the real product only. No drawn mock-ups, invented screens or fake browser chrome.
- Frame each picture for its slot. It is cut to the slot's shape and size, never squeezed, letterboxed or cut mid-line by CSS. The same slot keeps one shape, so tabs and carousels do not jump.
- Focus on what the section says. Crop to the part of the screen the copy is about. Leave out the navigation, sidebars, empty space and unrelated panels.
- Make text readable at the size shown, on a phone too. When it is not, crop tighter instead of shrinking the whole screen.
- Use believable, consistent sample data: one fictional business across the set, no lorem ipsum, no test strings, no real customer's data.
- Leave no capture artefacts: dev overlays, cookie banners, cursors, text carets, loading skeletons, half-loaded images or scrollbars.
- Match the theme. In dark mode the page shows the dark capture.
- Never repeat a picture on one page. Every section earns its own.

## Copy

- Vague superlatives instead of facts: supercharge, seamless, effortless, unlock, elevate, revolutionise, game-changing, "all-in-one".
- Words that describe a feature the product does not have, or claims nobody can check.
- Filler sentences that restate the heading, and em-dash chains.

## Colour and type

- More than one accent competing on a screen, and colour used as decoration rather than meaning.
- Too many sizes and weights. Bold where medium would do.
- Low-contrast grey text on tinted backgrounds.

## How to run it

1. Look at the rendered screen, not the code. Take a full-page screenshot at each width and theme.
2. Walk the sections in order and note every hit with the element and a fix.
3. Fix the hits that are in the task's scope. Report the others as recommendations for the user.
4. When a rule can be checked by a machine (picture sizes, repeated pictures, banned words), prefer a test in the product repo over this list.
