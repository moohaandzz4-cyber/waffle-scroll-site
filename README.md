# waffle-scroll-site

A scroll-driven landing page for waffles with sauces and packaging, in plain HTML and CSS.

- One file: `index.html`. All layout, colour and motion live in the stylesheet.
- The only script publishes the scroll position as `--p` (0 to 1) on `:root`, because Safari
  on iPhone has no CSS scroll-driven animations yet. Every visual transform reads it.
- Mobile first: the waffle is four CSS slabs in 3D, the road is a perspective waffle grid
  that travels with the scroll, and the packaging is drawn in CSS.

Open `index.html` directly, or serve the folder with any static server.
