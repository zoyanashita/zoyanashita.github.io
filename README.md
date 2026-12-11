# Zoya Rahman · Professional Website

**Live site:** [zoyanashita.github.io](https://zoyanashita.github.io)

My professional website, covering research, interactive and immersive media, design, leadership, and art.
I'm a senior at the University of Maryland studying Computer Science (Data Science concentration) and
Immersive Media Design.

I design and build the site myself, and it doubles as a UI/UX project: each piece of work is presented as a case study showing my role, the decisions I made, and what came out of them.

> My academic research page (publications, research, and teaching):
> [zoyanashita.github.io/portfolio](https://zoyanashita.github.io/portfolio/).

## What's on the site

- **Hero and About:** who I am, my current activities, and my research interests.
- **Selected Work:** two tabbed carousels.
  - *Research & CS:* research positions and technical projects.
  - *Design & Immersive:* interactive installations and interface design, including
    [VGGT Photobooth](https://zoyanashita.github.io/vggt_photobooth/), Memento of Self, Into the Veins,
    and Telekinesis.
- **Leadership & Initiatives:** student organizations and roles I've taken on.
- **Papers, Exhibitions & Honors:** a three-column summary.
- **Art:** a filterable gallery of drawings, TouchDesigner pieces, and graphic design.
- **Contact**

## Built with

- HTML, CSS, and vanilla JavaScript. No frameworks or build step.
- [Splide](https://splidejs.com/) (v4.1.4, via CDN) for the carousels.
- Responsive layout with a collapsible mobile menu, an accessible tab interface, and a lightbox for
  images and video.
- Fonts: [Gloock](https://fonts.google.com/specimen/Gloock) and
  [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) via Google Fonts.
- Hosted on GitHub Pages.

## File structure

```
zoyanashita.github.io/
├── index.html          # the whole website (single page)
└── assets/
    ├── css/style.css   # all styles (colors are CSS variables at the top)
    ├── js/script.js    # navigation, tabs, carousels, gallery filters, lightbox
    ├── images/         # photos, figures, and artwork
    └── touchdesigner/  # video clips
```

## Running it locally

Open `index.html` in a browser, or use a local server (for example, the VS Code Live Server extension).
The carousels load Splide from a CDN, so you'll need an internet connection.

## Updating content

- **Projects:** each project is one `<li class="splide__slide">` inside the Research & CS or Design &
  Immersive carousel. Copy an existing slide and edit it.
- **Art:** each artwork is a slide with a `data-category` (`misc`, `touchdesigner`, or `graphics`)
  that the filter buttons use.

## License

The code is free to reference. All written content, images, videos, and artwork are © Zoya Rahman and may not be reused without permission.