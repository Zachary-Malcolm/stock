# stock – digital closet

A wardrobe inventory app with a clean, premium jewellery-store look (inspired
by silver-jewellery e-commerce sites): white page, huge uppercase Clash Grotesk
headings with a brushed-silver sheen, IBM Plex Mono labels, small Japanese
accent words, and spinning chrome 3D objects (three.js r128, built in code and
lit by a generated studio reflection map). Smooth transitions: staggered card
reveals, slide-in panels, and a View Transition that flies a piece's photo into
its detail page (Chrome/Edge/Safari 18).


Live: https://zachary-malcolm.github.io/stock/ (GitHub Pages, from `main`).

## Run
Single file, no build. Open `index.html` in a browser. Needs internet for
three.js (cdnjs) and the fonts (Fontshare + Google). Without internet it still
works, minus the 3D pieces and custom fonts.

## Features
- Kept deliberately small: seven types (Top, Outerwear, Bottom, Shoes,
  Headwear, Jewelry, Other). Older finer types are folded in on load.
- Closet: search (name, auto-detected colour, tag), sort (newest, A–Z,
  most/least worn), filters that only show when they have pieces, incl. ✦ Favourites.
- Add: photo → auto cutout shown in the chrome bezel → name + type → Add.
  The cutout editor (tap/erase/restore/undo) is tucked behind "Refine cutout"
  and opens by itself when the auto cutout is unsure. Saved as webp.
- Piece view: the garment itself becomes a softly puffed 3D layer set inside a
  spinning chrome spiked bezel (unique per item), whose reflections pick up a
  faint tint of the garment's colour. Opening a piece, the card photo flies in,
  then hands over to the 3D layer (which starts pixel-identical and flat, then
  puffs, lights and sways); closing reverses it. Same setting on the add screen; wear counter + last worn, favourite, edit name/type/tags.
- Fits: mannequin with head/top/bottom/shoes/jewelry slots, tap to pick,
  shuffle (leans toward pieces not worn lately), save fits, log a whole fit as
  worn.
- Menu: download or copy a JSON backup, import one, sign out.

Data lives in the browser's localStorage per handle (`stock2:*` keys; old
`stock:items:*` closets are migrated on sign-in).

## Dropped for now
Spinning 3D clothes and the sample 3D model library (removed 2026-12-20). The
3D now is decorative chrome only.

## Performance (60fps)

- Each chrome object is baked into one mesh (one draw call instead of ~40).
- One WebGL renderer per screen slot (auth, closet, fits, detail, add), kept for the
  session; reflection maps are cached per tint. No context churn when opening pieces.
- 3D stops rendering when off screen, when the tab is hidden, or when an overlay covers it.
- Resolution caps at 1.75x and drops in steps if frames run past ~19ms.
- The piece view's 3D is built while the open transition holds a frozen frame.
- No backdrop blur; the metal heading sheen plays once instead of looping.
- Note: frame timings from a hidden Browser pane are throttled and meaningless.

## Home-screen app (install on a phone)

The folder is a complete installable web app:

- `index.html` – the app
- `manifest.webmanifest` – name, icon, opens full-screen with no browser bars
- `sw.js` – offline cache (the page, three.js and fonts); the closet itself is never in it
- `icons/` – app icons rendered from the chrome star

It has to be served over https from one address (e.g. GitHub Pages). Then on iPhone:
Safari → Share → Add to Home Screen. **Install first, then add pieces from the
home-screen icon**: iOS gives the installed app its own storage, separate from Safari.

Where the closet lives: IndexedDB on the phone, read into memory at launch. The closet list
is saved without photos (a few KB, so every tap is instant at any size); each photo is its
own record, plus a 360px thumbnail used by the grid and lists. Photos of deleted pieces are
tidied up on the next launch (so Undo still works in-session); the app asks the browser to keep it permanently. Older closets in
localStorage are carried over on first launch. Nothing is uploaded anywhere; the hosted
copy is only the code. Keep a backup now and then (menu → Save backup: the iPhone share sheet → Save to Files;
elsewhere a download). The menu shows when the last backup was made. See PHONE_CHECKLIST.md.

## Feel and polish

- New closets start empty with a designed first-run screen (no demo pieces). Closets made
  earlier have the 7 demo pieces removed once (matched as the burst they were created in).
- Types: Top, Hoodie, Outerwear, Bottom, Shoes, Headwear, Jewelry, Other. Pieces under Top
  with "hoodie" in the name move to Hoodie once.
- Cutouts are 900px, cut from the full-resolution photo with a smoothly scaled mask.
- Everything tappable presses in slightly; no tap flash, no double-tap zoom delay.
- Swipe down from the top of a piece or a menu to close it; swipe left/right on the
  showcase to move between pieces (arrow keys and Esc on a keyboard).
- Deleting a piece or a fit happens at once, with a 5-second Undo.
- A white launch screen with the chrome star covers start-up.

## Releasing an update

Bump `<meta name="stock-build" content="...">` in `index.html` with every release, then
push `main`. Installed copies check for a new build on launch and whenever they come back
to the front, and reload into it (postponed while the add screen or a menu is open).

## Fits board

A flat-lay "fit board" instead of a mannequin: five plates (headwear, top, bottom, shoes,
jewelry) laid out like a lookbook over a small, faint chrome knot. Empty plates are white
tiles with a hairline chrome edge, a numbered corner and a fine-line icon; filled plates
show the cutout on a soft contact shadow. The Current fit list shows all five slots with
thumbnails; tap a row or a plate to choose or change a piece.

## Dark mode

Menu → Appearance: Auto (follows the phone), Light or Dark; saved on the device and applied
before first paint. All colours are CSS variables on `:root`; the dark set lives in
`html[data-theme=dark]` (and the Auto media query). Light mode values are unchanged.
Panels that show clothing (cards, showcase, Fits board, add screen, thumbs) keep the light
variables in dark mode, so colours read true and cutout edges look as they do on white.

## 3D that doesn't vanish

iOS allows only a few WebGL contexts per page, silently evicts the oldest, and drops them under
memory pressure, which blanked the chrome after a few page changes. The app now has ONE shared
WebGL renderer (`gl3()`); each stage renders through it into a viewport and copies the frame
into its own 2D canvas, so only one context ever exists and a canvas keeps its last picture.
If the context is lost or restored, `rebuildGL()` makes a new one and every live stage rebuilds
into the same canvas at the same spin angle (no visible pop). Reflection maps are shared too.

## Apple cutouts

On iPhone: Photos → touch and hold the piece → Copy, then **Paste cutout** on the Add screen
(or save the sticker/PNG to Photos and choose it). Any image that already has a transparent
background is detected (transparent border + >4% clear pixels) and its own edge is used at
full resolution; the app's colour-based cutout is skipped. Refine still works on top of it.

## Layered fits

The torso has up to three layers: Top (base, always on the board), Mid layer (hoodie/knit)
and Outer layer (jacket/coat), both optional (`layer:true` in SLOTS). Empty layers are left
off the board and listed under it ("Add a hoodie or knit" / "Add a jacket or coat"); a filled
layer gets a × in the list. `boxOf()` lays the torso out like a flat-lay: the outer layer at
the back offset left, each layer above stepping right, Jewelry moving to the lower left.
Pickers list the matching type first; choosing a piece already in another torso layer moves it.
Shuffle picks a tee as the base and sometimes adds a hoodie (40%) and/or a jacket (50%).
Saved fits store whatever slots are filled, so older fits load as before (their top = base).

**Hide layers.** With two or more torso layers, a "Hide layers" pill sits in the board's
bottom-right corner. Hidden: the outermost layer alone in the normal top position, the layers
under it as two small windows on the right (the base layer smallest). Tapping a window or
"Show layers" brings them back. The plates morph between the two views with a View Transition
(names set only for the toggle). The choice is remembered (`stock:layersHidden`).

## Polish pass (2026-12-22)

- Saved fits are a two-column grid of mini boards (`miniBoard()` reuses `boxOf(s, slots)`,
  always the layered view); tap a board to load it, Wore it / × below.
- Layers are sized like real clothes: jacket > hoodie > tee (box heights in `boxOf`).
- Launch screen in dark mode uses `icons/splash-dark.png` (the star on transparent, cut from
  the white icon by colour-to-alpha on the edge band). SW cache bumped to stock-v3.
- A newly added piece flies from the add screen into slot 01 of the grid (View Transition
  `newpiece`), scrolling the grid into view if needed.
- Grid photos fade in once as they decode (`seenImg` stops re-render flicker).
- Empty search says what was searched with a Clear search button; unworn pieces read
  "Not worn yet" / "Not yet" instead of 0 / 00.

## Share a fit

The round share button beside Shuffle / Save fit (current fit) and on each saved fit opens a
preview sheet; **Share image** sends a 1080×1350 PNG to the iPhone share sheet (download
elsewhere). `fitImage()` draws it on a canvas: light board ground, the chrome star faint
behind (icon-512 with multiply), every piece at its `boxOf()` place with a soft shadow, the
STOCK mark and date on top, the fit name and a head-to-toe piece list below. The preview
step exists because iOS only opens the share sheet from a direct tap.

## Add several at once

The photo picker allows multiple photos, and Paste cutout / a paste takes every image on the
clipboard. `startBatch()` queues them: each is reviewed in turn ("2 of 3" on the preview,
**Add & next**, **Skip this one**); the last one gets **Add to closet** and flies into the
grid as usual, with a toast counting the pieces actually added.

## Rarely worn

A "Rarely worn" filter chip appears once any piece has gone 60+ days without a logged wear,
counted from its last wear or, if never worn, from when it was added (`idleDays()`), so new
pieces are never flagged. Sorted longest-idle first; cards show "Last worn 3mo ago" /
"Never worn".


## In the wash, fit history, colour search
- **In the wash**: hold a piece in the closet (or use the button on its page) to mark it as in the wash. It fades in the grid, shuffle skips it, and the picker lists it last. An "In the wash" filter appears while anything is in the wash, with an **All clean** button.
- **Last two weeks**: on Fits, one mini board per day you logged "Wore it" (a whole saved fit, or single pieces). Tap a day to load that fit. Repeats are called out ("Brown jacket · 4 of the last 14 days"). Kept in `stock2:log:<user>` and included in backups.
- **Colour**: detected when a piece is added. It can be changed on the piece's page, and search matches every word ("olive hoodie", "gray" → grey).

## Shuffle moment + Today
- **Shuffle**: each slot flicks through the other pieces that could go there (skipping the wash), then they land one by one from the top while the chrome halo spins up and winds down. `flick(imgs, stage, baseSpin)`; stages have `spin(v)`. Off with reduced motion.
- **Today**: the first open each day (if nothing is logged yet) shows a suggested fit over the spiky ball. **Wear this** logs it and opens Fits, **Shuffle** re-picks with the same flick. × or swipe down dismisses; the menu has **Today’s pick** to bring it back. Shown-once flag: localStorage `stock:today:<user>`.

## 3D watchdog (2026-12-22)
The chrome objects could still vanish on iPhone. Two fixes:
- **Canvas memory**: iOS caps total canvas memory and frees canvases lazily. Cutout refining made several full-size canvases every 160 ms, which could push the app over the cap; past it, canvases come up blank. Every temporary canvas is now zeroed as soon as it's used (`freeCv`).
- **Watchdog**: every 1.5 s each on-screen stage reports `health()`: idle, ok, stalled (should draw but hasn't for 1.5 s) or blank (reads back no pixels through a 16×16 probe). Two bad checks in a row rebuild the whole renderer (at most every 4 s), reusing each canvas and angle. It also checks right after the app returns from the background. A failed frame no longer kills a stage.

## Swipe between pages; objects vanishing on page switch (2026-12-23)
- Closet and Fits are two `.page` scrollers side by side in `main` (native scroll-snap). Neither is ever `display:none`, and a page switch no longer uses a View Transition. `page` / `onFits()` hold the state, `tab()` slides, `prep()` updates a page (if `dirty`) before it slides in.
- Why: the old switch hid a page and its chrome canvas, then put it back. The watchdog reads canvas pixels, so it can't see a canvas that is drawn but not shown. Not reproduced on a desktop browser; this removes the hide/show altogether.
- A stage that was away for over 250 ms returns on a brand-new canvas (`freshCanvas`). Visibility is measured each frame (`onScreen`), not taken from an IntersectionObserver.
- The bottom of the menu shows the version and how many times the watchdog restarted the 3D.

## The ball reacts (2026-12-23)
- **Flick**: `stage(..., {grab:true})` adds a round `.ballhit` over the ball (or pass an element, as Today does with `#tBall`, which sits above the clothes). Drags in any direction turn it and it keeps the speed it was let go with. A finger that lands on the ball never moves the page; anywhere else scrolls, swipes and closes as usual.
- **Burst**: `stage.burst(n)` stretches the spikes from their roots on a loose spring (vertex attribute `push`, uniform `burst`, in `chromeMat`). Fired by tapping the ball, adding a piece, "Wear this" and "Wore it today". Off with reduced motion.

## Liquid chrome (2026-12-23)
The **In the wash** filter has its own chrome object: a rippling blob with three droplets that pull free and sink back (`buildLiquid`, `liquidMat`; shape and normals are computed on the GPU). `syncBlob()` makes it when the filter opens and disposes it when it closes. Flick or tap it to stir it up; putting a piece in or taking one out does too.

## Later
- **Closet poster**: share the whole closet, or one type such as jackets, as a magazine-style grid image.
- **Monthly recap**: "December in fits" with a flickable chrome month number, most-worn piece, most repeated outfit, days logged, untouched pieces, share as image. Daily history starts 2026-12-21.
