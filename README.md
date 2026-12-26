# macOS Dock-Style Navigation
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/mac-OS-nav)

https://laaouatni.github.io/mac-OS-nav/

A small HTML, CSS and JavaScript experiment inspired by the magnification animation in the macOS Dock. The goal was to reproduce the way the icon under the pointer grows while nearby icons grow by smaller amounts—not to recreate macOS or build a functional application launcher.

The page places a row of app-style icons in a translucent, fixed navigation bar over a desktop background. Moving the pointer across an icon scales and raises that icon, scales its immediate neighbors slightly less, and resets the row when the pointer leaves.

## How the animation works

`script.js` attaches `mouseover` and `mouseout` listeners to each icon. On hover, it calculates the hovered icon's position in the list and applies different CSS transforms:

- hovered icon: `scale(1.4)` and translate upward;
- adjacent icons: `scale(1.2)` and a smaller upward shift;
- icons two places away: `scale(1.1)` and a still smaller shift;
- all other icons: normal size.

The first and last icons have special cases so the code does not try to access neighbors beyond those ends. The `transform` and container-gap transitions are styled in `style.css`, which makes the JavaScript-set values animate.

The same general behavior is attempted for touch with `touchmove` and `touchend` listeners. The commit history shows this was explored after the desktop hover effect, with several attempts to resolve mobile touch behavior.

## What is included

- Fourteen icon images displayed in one horizontal dock.
- A fixed, translucent navigation container and a background image.
- Pointer-based magnification, neighbor scaling and reset behavior.
- An experimental touch equivalent.

The icons are visual only: they do not launch applications or navigate to pages. A fifteenth icon appears in commented-out HTML and is not part of the active dock.

## Known limitations

- The neighbor logic explicitly handles only the first and last icons. Hovering the second or second-to-last icon can still attempt to style a missing neighbor (`icons[-1]` or `icons[icons.length]`), causing a JavaScript error.
- Touch interactions use `touchmove` rather than a unified pointer-event implementation and may behave differently across mobile browsers.
- The project has no labels, app-launch behavior, keyboard interaction, reduced-motion handling or automated tests.
- This is a visual approximation of one Dock effect, not an operating-system interface.

## Project files

- `index.html` defines the navigation row and references the icon images.
- `style.css` provides the background, translucent dock and transform transitions.
- `script.js` applies and resets transforms for mouse and touch events.
- `images/` contains the background and icon assets.

There are no dependencies, build tools or package scripts. To run it locally, open `index.html` in a browser or use a static server:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Project history

The repository has fifteen commits, concentrated between January 10 and January 16, 2022:

1. **Initial layout and icons (January 10–14):** Started the page structure and styling, then added the icon imagery and first mouse-over/mouse-out animation.
2. **Desktop magnification effect (January 14–15):** Refined the scaling of the focused icon and its neighbors, including special cases for icons at the ends of the row.
3. **Touch experiments (January 16):** Added touch-event handling and iterated through `touchstart`, `touchmove`, `preventDefault()` and compatibility issues. The final implementation keeps separate mouse and touch handlers; the interaction remains experimental.
4. **Final documentation and polish (January 16):** Saved a near-final version and updated the README. The code history ends with this small prototype rather than a larger app launcher.

The original repository linked to a [GitHub Pages demo](https://laaouatni.github.io/mac-OS-nav/); its current availability has not been verified.

## License and assets

The repository includes an MIT License. See [`LICENSE`](LICENSE). The license does not establish ownership of third-party wallpaper or app-icon imagery; macOS and Apple-related names and visual assets belong to their respective owners.

![](https://visitor-badge.glitch.me/badge?page_id=mac-OS-nav)
