<p align="center">
  <img src="favicon.svg" width="110" alt="Lino, the yellow paint drop mascot of Linework">
</p>

<h1 align="center">Linework</h1>

<p align="center"><b>A character showcase for lines that refuse to sit still.</b></p>

<p align="center">
  <a href="https://lineworkart.vercel.app/">Live site</a> ·
  <a href="https://www.linkedin.com/in/bedirhanelcik/">LinkedIn</a>
</p>

![Linework opening screen](docs/hero.png)

## What is this?

Linework is an interactive single-page site that showcases cartoon characters. I wanted to make something different from the usual portfolio layout, so the page behaves less like a template and more like a risograph poster that came to life.

Ultramarine blue, sunny yellow and pink, with thick black outlines, oversized type and lines that never stop wobbling. As you scroll, characters get drawn, paint runs, and sections pour into each other.

**The site design and all the character designs in it are my own work, by Bedirhan Elçik.**

## What's inside?

- **Lino:** The yellow paint drop that greets you. Its eyes follow your pointer, and it jumps when you click it.
- **This week's picks:** Characters are sketched in blue pencil, then inked and coloured as you scroll.
- **Tricks:** A sideways section that turns animation principles into small games: a bouncing ball, a character with stretchy arms, a flower to colour in.
- **Draw:** Whatever you draw wobbles like hand-drawn animation.
- **Reel:** Black ink floods the screen and the whole cast rolls by on a film strip.
- **Submit:** Visitors can send in their own character, artwork included.

![Linework footer](docs/footer.png)

## How it's built

No framework and no build step. The page lives in a single `index.html`.

| Technology | Used for |
| --- | --- |
| HTML, CSS, JavaScript | Structure, design, games and the drawing pad |
| SVG | Characters, icons and the wobbly line filter |
| three.js and GLSL | WebGL image distortion |
| GSAP and ScrollTrigger | Scroll-driven animation |
| Lenis | Smooth scrolling |
| FormSubmit | Delivering form submissions by email |

Fonts: Dela Gothic One and Familjen Grotesk. The site respects the `prefers-reduced-motion` setting.

## Run it locally

Open `index.html` in a browser. To try the submission form, serve the page instead:

```
npx serve
```

Libraries and fonts load from CDNs, so you need an internet connection.

## Rights

© 2026 Bedirhan Elçik. All rights reserved. The designs and characters may not be used without permission.
