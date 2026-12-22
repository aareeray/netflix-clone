# Netflix India Landing Page Clone

A static front-end clone of the **Netflix India** landing page built with vanilla **HTML5**, **CSS3**, and **JavaScript**. It recreates Netflix's dark cinematic hero banner, interactive three-tab feature showcase, infinite-scrolling trending shows carousel, email call-to-action sections, and multi-column footer.

---

## Screenshots

### 1. Hero Section
Full-viewport background collage with dark vignette overlay, centered Netflix logo, language selector dropdown (`English`, `French`, `German`, `Russian`, `Hindi`), Sign In button, main tagline, and email **Get Started** form.

![Hero Section](screenshots/01-hero-section.png)

### 2. Watch on TV (Tab 1)
Interactive tab showcase featuring a TV frame overlaid with an animated Netflix UI preview GIF (`image/netflix ui.gif`).

![Watch on TV](screenshots/02-watch-on-tv.png)

### 3. Watch Anywhere (Tab 2)
Multi-device streaming preview displaying phone, tablet, and desktop mockups alongside **Google Play** and **App Store** download badges.

![Watch Anywhere](screenshots/03-watch-anywhere.png)

### 4. Download Offline (Tab 3)
Offline viewing section highlighting an iPhone mockup paired with a stylized *Heart of Stone* downloading status card.

![Download Offline](screenshots/04-download-offline.png)

### 5. Trending Shows Carousel & Footer
Continuous CSS-animated horizontal poster slider (*Dark*, *Squid Game*, *Stranger Things*, *Lost in Space*, *Élite*, *Wednesday*) that pauses on hover and zooms each poster in 3D perspective, followed by a secondary email signup prompt and a 3-column footer.

![Trending Shows and Footer](screenshots/05-trending-and-footer.png)

---

## Features

- **Hero Showcase** — Edge-to-edge poster collage background (`image/Backgorund.jpg`) with inset box-shadow darkening, Netflix logo, Sign In button, and a blurred translucent language `<select>` menu.
- **Interactive Tab Navigation** — Vanilla JS tab switcher (`js/index.js`) toggling the active red bottom border (`.tab-border`) and displaying the matching content panel (`.show`) across:
  1. **Watch on TV** (`#tab-1`)
  2. **Watch anywhere** (`#tab-2`)
  3. **Download offline** (`#tab-3`)
- **Infinite Trending Slider** — Duplicated 12-item `.slide-track` powered by a 40-second linear `@keyframes scroll` loop, hover-to-pause behavior, and `translateZ` hover zoom effect.
- **Typography & Icons** — Styled using Google Fonts (`Inter`, `Mulish`, `Paytone One`, `Secular One`) and Font Awesome icons.
- **Secondary CTA & Footer** — Bottom membership email prompt and a structured 3-column footer containing standard Netflix navigation links.

---

## Tech Stack

- **HTML5** — Semantic structure for header, tabbed sections, poster slider, and footer
- **CSS3** — Grid layouts, keyframe animations, backdrop blur effects, perspective hover transitions, and custom styling (`css/style.css`)
- **JavaScript (ES6)** — DOM manipulation for interactive tab switching (`js/index.js`)
- **Assets** — Local poster artwork, device mockups, badges, icons, and animated GIF/WebP previews inside `image/`

---

## Project Structure

```text
netflix-clone/
├── css/
│   ├── style.css          # Main stylesheet (layout, theme, tabs, slider, footer)
│   └── style-res.css      # Placeholder for responsive media queries
├── image/
│   ├── poster/            # Trending show posters (dark, squidgame, stranger-things, etc.)
│   ├── Backgorund.jpg     # Hero background collage
│   ├── Logo.png           # Netflix wordmark logo
│   ├── tv.png             # TV frame overlay
│   ├── netflix ui.gif     # Animated UI preview inside the TV frame
│   ├── devices.png        # Multi-device frame overlay
│   ├── show-content.webp  # Animated preview inside the devices frame
│   ├── Iphone.png         # iPhone mockup for offline downloads
│   ├── small show icon.jpg# Thumbnail for the download status card
│   ├── download icon.png  # Download icon graphic
│   ├── playstore.png      # Google Play badge
│   └── appstore.png       # Apple App Store badge
├── js/
│   └── index.js           # Tab switching logic
├── screenshots/           # 5 preview screenshots used in this README
│   ├── 01-hero-section.png
│   ├── 02-watch-on-tv.png
│   ├── 03-watch-anywhere.png
│   ├── 04-download-offline.png
│   └── 05-trending-and-footer.png
├── index.html             # Entry point
└── README.md              # Project documentation
```

---

## Running Locally

No build step or package installation is required.

### Option 1: Open directly
Open `index.html` in any modern web browser.

### Option 2: Run with a local HTTP server (recommended)

Using **Python 3**:
```bash
python -m http.server 8080
```
Then visit [http://localhost:8080](http://localhost:8080).

Using **VS Code**:
Install the **Live Server** extension, right-click `index.html`, and select **Open with Live Server**.

---

## How the Tab Switcher Works

In `js/index.js`, clicking any `.tab-item` executes `selectItem()`:
1. Strips `.tab-border` from all tabs (`removeBorder()`).
2. Hides all `.tab-content-item` panels by removing `.show` (`removeShow()`).
3. Adds `.tab-border` to the clicked tab and displays the corresponding `#<tab-id>-contain` panel.

```js
const tabItems = document.querySelectorAll('.tab-item');
const tabContentItems = document.querySelectorAll('.tab-content-item');

function selectItem(e) {
    removeBorder();
    removeShow();
    this.classList.add('tab-border');
    const tabContentItems = document.querySelector(`#${this.id}-contain`);
    tabContentItems.classList.add('show');
}
```

---

## Notes & Known Limitations

- **Static UI Clone** — The Sign In link, language selector, email inputs, Get Started buttons, store badges, and footer links are purely presentational (no backend or authentication).
- **Missing Optional Stylesheet** — `index.html` includes a `<link>` to `css/download-style.css`, which is not present in the repository (all download card styles live in `css/style.css`).
- **Desktop-First Layout** — The responsive rules in `css/style-res.css` are currently commented out, so the layout is best viewed on desktop viewports (1280px+).
- **Third-Party Assets** — All movie/show posters, logos, and trademarks belong to Netflix and their respective owners. This project is created strictly for educational and portfolio purposes.
