# fashion-rack

Polilla (Spanish for moth): a single-file wardrobe app made from photos of real clothes. Painted doors swing open on a lit wardrobe where pieces hang sideways on a rail, turn to face you when you point at them and swing when you brush past. Caps sit on the shelf and shoes on the floor.

- **Closet:** tap a piece to pull it out, log a wear, try it on or edit it. Sort by kind, colour or most worn, or search.
- **Mirror:** swipe a cap, top, jacket, bottoms and shoes. Tap a piece to pin it, shuffle the rest, keep a look, wear it. The arrows dress another day.
- **Diary:** a washing line with every outfit pegged to its day, the looks you kept, and the numbers.
- **The moth** sits on whatever you haven't worn for the longest time. Tap it for the next one.
- **The cord** turns the light off. Your finger is the torch.

Open `index.html` in a browser. No install, no account, works offline. Everything you add stays in that browser, so use **⋯ > save backup** now and then.

- Add pieces with **+**: choose or paste a photo and the background is cut away on the device. Erase and bring back fix the edge.
- Settings are in the `KNOBS` block at the top of the script, wardrobe colours in `PAINTS` right under it, then the list of photographed pieces.
- **⋯** has the paint colours, the movement slider, the moth, backups and an empty closet to start your own.

The page about the app is `about/index.html`, live at heycristobal.com/fashion-rack/about/. Its words are plain HTML, and the easy things to change (`KNOBS`, `PAINTS`, `RAIL`, `WEEK`) are at the top of its script.

The app inside the phone on that page is `about/app/index.html`, a copy of this app filled with the page's own clothes. It saves under its own name in the browser, so it never touches a real closet.
