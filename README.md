<h1 align="center">FERRO-88</h1>

<p align="center">
  A portfolio template with a live ferrofluid droplet, a CRT screen and synthesized sound.<br>
  Plain HTML, CSS and JavaScript: no framework, no dependencies, no build step.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/dependencies-none-2ea44f.svg" alt="Dependencies: none">
  <img src="https://img.shields.io/badge/build%20step-none-2ea44f.svg" alt="Build step: none">
  <img src="https://img.shields.io/badge/built%20with-Claude%20Code-d97757.svg" alt="Built with Claude Code">
</p>

<p align="center">
  <a href="https://otomop.github.io/ferro88-portfolio-template/"><strong>Live demo</strong></a> ·
  <a href="https://github.com/otomop/ferro88-portfolio-template/generate"><strong>Use this template</strong></a> ·
  <a href="#built-with-ferro-88">Example site</a> ·
  <a href="#make-it-yours">Customize</a> ·
  <a href="#deploy">Deploy</a>
</p>

<p align="center">
  <a href="https://otomop.github.io/ferro88-portfolio-template/"><img src="docs/demo.webp" alt="The home screen in motion: a glossy black droplet grows spikes toward each menu item as it is pointed at, and the screen changes colour with it" width="100%"></a>
</p>

<p align="center">
  <img src="docs/about.jpg" alt="The About section: a heading, a two-sentence statement and a row of facts, with the droplet resting at the right" width="49%">
  <img src="docs/works.jpg" alt="The Works section: six project rows beside a round cover-art window" width="49%">
</p>
<p align="center">
  <img src="docs/philosophy.jpg" alt="The Philosophy section: one long paragraph set large across the screen" width="49%">
  <img src="docs/contact.jpg" alt="The Contact section: a large email address, a reply time and three social links" width="49%">
</p>

## Features

- **A live ferrofluid droplet.** Drawn in WebGL2 on every frame. It grows spikes toward the cursor or a finger, leans toward the menu item in focus and reacts when pressed.
- **A CRT screen.** Curved glass, scan lines and a bezel, with a switch-on sequence that doubles as the loading screen.
- **Synthesized sound.** Each menu item plays its own chord, each project row plays a short motif, and an optional self-playing track runs underneath. Every voice, chime and hum is generated live in the browser. The repository contains no audio files.
- **Four sections.** About, Philosophy, Works and Contact, each on its own colour channel, with shareable addresses (`#about`, `#works`) and working Back and Forward buttons.
- **Self-contained.** Fonts and graphics ship with the template. The page makes no third-party requests: no CDN, no analytics, no cookies.
- **Small.** About 170 KB over the wire on first load, in nine requests: 112 KB of HTML, CSS and JavaScript after compression, and 55 KB of fonts.
- **Adapts to the device.** The engine measures the display's refresh rate and its own GPU time, and lowers the droplet's render scale before it lets the frame rate drop.
- **Fails soft.** Without WebGL2 the droplet becomes a still picture with plain cross-fades. The reduced-motion setting is honoured. Without JavaScript, visitors still get your name and email address.
- **Keyboard support.** Every control is a real link or button with a label, and <kbd>Esc</kbd> returns to the menu.
- **Runs on any static host.** At a domain root, a subdomain or a path such as `/portfolio/`.

## Built with FERRO-88

<p align="center">
  <a href="https://tomopolski.dev"><img src="docs/showcase-home.jpg" alt="tomopolski.dev home screen: the same droplet and menu, with Experience in place of Works and social links along the bottom" width="49%"></a>
  <a href="https://tomopolski.dev/#experience"><img src="docs/showcase-experience.jpg" alt="tomopolski.dev Experience page: a timeline drawn as a dotted spiral with the droplet at its centre, beside a list of roles" width="49%"></a>
</p>

**[tomopolski.dev](https://tomopolski.dev)** is the author's own portfolio, built from this template. It keeps the droplet, the screen and the sound, and shows how far the sections can be taken:

- Works became **Experience**, a timeline drawn as a spiral that the droplet travels along.
- Philosophy became a set of floating topics that each open into a passage.
- It adds a welcome screen, social links on the home screen and a fourth typeface for body text.

Made something with FERRO-88? [Open an issue](https://github.com/otomop/ferro88-portfolio-template/issues) with the link and it can be listed here.

## Quick start

1. Create your copy. Choose **[Use this template](https://github.com/otomop/ferro88-portfolio-template/generate)** on GitHub, or download the ZIP and extract it.
2. Serve the folder. Python 3 is enough:

   ```sh
   git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   cd YOUR-REPOSITORY
   python -m http.server 8000 --bind 127.0.0.1
   ```

3. Open <http://127.0.0.1:8000/>, then edit [`index.html`](index.html) and reload. <kbd>Ctrl</kbd>+<kbd>C</kbd> in the terminal stops the server.

Any static file server works in place of Python, for example `npx serve`.

## Make it yours

All of your content is in [`index.html`](index.html), written as bracketed placeholders. Search for the text in the last column and replace it.

| What | File | Look for |
|---|---|---|
| Name | `index.html` | `[Your Name]` (five places, including the header, the footer and the `<noscript>` block) |
| About | `index.html` | `[Two sentences about you…]`, `[Your discipline]`, `[City]`, `[Skill]` |
| Philosophy | `index.html` | `[Your philosophy goes here…]` |
| Projects | `index.html`, `site.min.js` | See [Works rows](#works-rows) below |
| Email | `index.html` | `mailto:hello@example.com` and `[your@email.com]`, in Contact and in the `<noscript>` block |
| Reply time | `index.html` | `Replies within [N] days.` |
| Social links | `index.html` | The three `<a href="#contact">[Social link]</a>`: set each address and label |
| Footer | `index.html` | `© [Year] [Your Name]` |
| Site name in the header | `index.html` | `FERRO-88` and `system v1.0` |
| Tab title | `index.html` | `<title>FERRO-88</title>`. Add a `<meta name="description">` beside it for search results |
| Tab icon | `index.html` | `<link rel="icon" href="data:,">`: point it at your own icon file |
| Menu labels and captions | `site.min.js` | `label:'ABOUT',cap:'About me'` and the three entries after it |
| Colours | `site.min.js`, `index.html` | `this.channels=` holds one palette per colour channel. `THEME=` in `index.html` is the loading screen's matching copy |

### Works rows

The six project rows are drawn from one row pattern, so they all show the same placeholder until each row is given its own text.

1. In [`site.min.js`](site.min.js), search for `const motifs=` and add your projects just before it:

   ```js
   const WORK=[
     ['Project one','Client · Role','2026'],
     ['Project two','Client · Role','2025'],
     ['Project three','Client · Role','2025'],
     ['Project four','Client · Role','2024'],
     ['Project five','Client · Role','2023'],
     ['Project six','Client · Role','2022']
   ];
   ```

2. A little further along the same line, replace

   ```js
   aria:'Project '+(i+1)+': [Project title], [Client], [Role], [Year]',
   ```

   with

   ```js
   title:WORK[i][0],meta:WORK[i][1],year:WORK[i][2],aria:'Project '+(i+1)+': '+WORK[i].join(', '),
   ```

3. In [`index.html`](index.html), inside the Works row, replace `[Project title]` with `{{ p.title }}`, `[Client] · [Role]` with `{{ p.meta }}` and the row's `[Year]` with `{{ p.year }}`.

`motifs` holds one four-note chord per row, as MIDI note numbers. It is played when the row is clicked. Add or remove a chord to change the number of rows, and keep `WORK` the same length.

### After you edit

- The scripts and the stylesheet are loaded with a cache key, such as `site.min.js?v=0bea0040`. When you change one of those files, change its `?v=` value in `index.html` to anything new, so returning visitors are not served the old copy.
- The `.min.js` files are the source. There is no unminified copy and nothing to rebuild.
- The `docs/` folder only holds the pictures for this README. Delete it, and replace this README with your own, once the copy is yours.

## Controls

| Input | What happens |
|---|---|
| Move the cursor, or drag a finger | The droplet grows spikes toward it |
| Point at or focus a menu item | Its chord plays, the screen changes colour and the droplet leans toward it |
| Click a menu item | Opens that section |
| **MENU**, or <kbd>Esc</kbd> | Back to the menu |
| The numbered buttons along the bottom | Switch between sections |
| Click a project row | Selects it and plays its motif |
| The note button | Turns the self-playing music on or off. The choice is remembered on that device |
| The speaker button | Turns all sound on or off. The volume bars sit beside it |

Browsers only allow sound after a first click or key press, so the page is silent until then.

## Performance

The droplet is drawn live in WebGL2. The engine measures the display's refresh rate and its own GPU time. When a frame cannot fit one refresh, it lowers the droplet's render scale first, on phones and on any device that reports GPU timing, and then locks drawing to a steady cadence if the frame still does not fit. A press on the droplet makes it more expensive for a second or two. The engine rides that out: the render scale is left alone, and the frame rate only steps down if the presses go on for more than eight seconds.

On touch screens, buttons and links answer when the finger lifts instead of waiting for the browser's click. iOS Safari drops that click whenever hidden content appears during the tap, which this page does constantly.

Serve the site with compression enabled, as GitHub Pages and most hosts do: the scripts shrink from about 250 KB to 90 KB.

### Diagnostics

Add a query parameter to the address:

| Parameter | Effect |
|---|---|
| `?f88bench` | Shows a benchmark panel |
| `?ferroq=0.7` | Pins the droplet's render scale, from 0.45 to 1 |
| `?ferrogov=0` | Turns the cadence lock off |
| `?f88noboot` | Skips the loading screen |

To measure a device, open the page with `?f88bench`, tap **RUN TOUR** and leave the screen alone for about 35 seconds. **COPY** then puts the report on the clipboard: frame intervals, GPU time, render scale and cadence for each state, including presses on the droplet.

## Browser support

The live droplet needs WebGL2, which every current desktop and mobile browser has (Safari from version 15). A browser without it gets a still picture of the droplet with plain cross-fades. With JavaScript turned off, visitors get a plain page with your name and email address.

## Deploy

The template is a folder of static files. Upload it as it is, keep `index.html` at the top of the published folder and keep `fonts/` and the other files beside it.

| Host | Build command | Publish directory |
|---|---|---|
| GitHub Pages | None | `/ (root)` of `main` |
| Cloudflare Pages | Leave empty | `/` |
| Netlify | Leave empty | `.` |
| Vercel | Leave empty, with the **Other** preset | `.` |
| Any web server | None | The folder that holds `index.html` |

<details>
<summary><strong>GitHub Pages, step by step</strong></summary>

1. Commit your changes to `main`. Keep `index.html` and the empty `.nojekyll` file at the repository root. The latter tells Pages to serve the files as they are.
2. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, then save.
3. When the deployment finishes, open the address shown under **Settings → Pages**. A repository named `USERNAME.github.io` publishes at your account's root address. Any other name publishes at `https://USERNAME.github.io/REPOSITORY/`.

See GitHub's guides on [creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) and [configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

</details>

## Project structure

```
ferro88-portfolio-template/
├── index.html                   the page: your content, the loading screen and its styles
├── portfolio.css                section layout and type
├── site.min.js                  page logic: menu, sections, sound controls and a small template runtime
├── ferro88-kit.min.js           the engine: WebGL2 droplet, CRT glass and synthesizer
├── ferro88-entry-dive.min.js    the move between the menu and a section
├── bench.js                     the benchmark panel, loaded only with ?f88bench
├── droplet.webp, droplet.png    the still picture for browsers without WebGL2
├── fonts/                       Doto, JetBrains Mono and Michroma as WOFF2, with their licenses
├── docs/                        pictures for this README
├── .nojekyll                    tells GitHub Pages to serve the files as they are
└── LICENSE
```

## Staying up to date

A repository created from this template is an independent snapshot, not a fork. To adopt a later fix, read the change in this repository's [commit history](https://github.com/otomop/ferro88-portfolio-template/commits/main) and apply it to your copy.

## Credits

- **Fonts.** [Doto](fonts/LICENSE-doto.txt), [JetBrains Mono](fonts/LICENSE-jetbrainsmono.txt) and [Michroma](fonts/LICENSE-michroma.txt), each under the SIL Open Font License 1.1. Keep the license files with the fonts.

> [!NOTE]
> **This project is AI-generated.** The code and documentation were written by Claude (Anthropic) using [Claude Code](https://claude.com/claude-code), under human direction. The code has not been independently reviewed.

## License

[MIT](LICENSE). Use it for your own site, commercial or not. A link back is welcome and not required.
