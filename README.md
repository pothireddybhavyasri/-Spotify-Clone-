<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Spotify Web Clone — Responsive HTML5 and CSS3 Music Player UI. Dark player theme. Flexbox layout. Sticky controls." width="100%">
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-Semantic-007BA7?style=flat-square&labelColor=050505&logo=html5&logoColor=F8FAFC">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-Flexbox-00A6D6?style=flat-square&labelColor=050505&logo=css3&logoColor=F8FAFC">
  <img alt="Responsive" src="https://img.shields.io/badge/Layout-Responsive%20UI-8B5CF6?style=flat-square&labelColor=050505">
  <img alt="Font Awesome" src="https://img.shields.io/badge/Icons-Font%20Awesome-FF2D75?style=flat-square&labelColor=050505&logo=fontawesome&logoColor=F8FAFC">
</p>

<h3 align="center">A responsive Spotify Web Player UI clone crafted with semantic HTML5, CSS3, Flexbox, and custom media assets.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-responsive-layout-system">Responsive Layout System</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Modern streaming web apps combine persistent sidebars, scrollable card grids, sticky headers, and a fixed bottom playback bar—which easily collide or overflow on smaller screens.

Recreating that multi-region layout cleanly using pure HTML and CSS tests real mastery of layout architecture:

**How do three independent panels align, scroll, and collapse gracefully without a CSS framework?**

---

## ◆ The solution

Spotify Web Clone implements the signature three-zone streaming interface using pure HTML5 and CSS3 Flexbox (`index.html`, `style.css`):

- Fixed-width dark sidebar housing Home/Search navigation and Your Library playlist/podcast callout cards
- Scrollable main content pane with a sticky navigation bar (`Explore Premium`, `Install App`, user actions)
- Multi-row album and playlist card containers (`Recently Played`, `Trending now near you`, featured charts)
- Persistent bottom music player bar with playback control icons and progress styling
- Montserrat typography and Font Awesome icon integration with responsive hiding rules (`.hide`)

```text
Root Flex Container (.main)
       ↓
Sidebar Navigation & Library (.sidebar)
       ↓
Sticky Header & Card Feed (.main-content)
       ↓
Persistent Bottom Player (.music-player)
       ↓
Responsive Viewport Adaptation
```

Zero JavaScript frameworks or external build steps—just clean semantic markup and modular CSS rules.

---

## ◆ How it works

<p align="center">
  <b>Structure → Flex Align → Sticky Nav → Render Cards → Dock Player → Adapt</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Sidebar & Library**

Organizes primary `Home` / `Search` links and interactive library callouts inside a dark vertical rail.

</td>
<td width="33%" valign="top">

**Sticky Top Bar**

Keeps forward/back controls and action badges pinned while scrolling the music catalog.

</td>
<td width="33%" valign="top">

**Playlist Card Grid**

Displays cover art (`card1img.jpeg`–`card6img.jpeg`), titles, and descriptions in wrapping Flexbox rows.

</td>
</tr>
<tr>
<td valign="top">

**Docked Player Controls**

Positions playback icons (`player_icon1.png`–`player_icon5.png`) and progress bar in a fixed bottom footer.

</td>
<td valign="top">

**Montserrat & Icons**

Pairs Google Fonts Montserrat weights with Font Awesome icons for crisp visual hierarchy.

</td>
<td valign="top">

**Zero-Build Static App**

Runs directly in any browser by opening `index.html` with local asset files.

</td>
</tr>
</table>

---

## ◆ Responsive Layout System

Built around three coordinated regions inside `index.html` and `style.css`:

- `.sidebar`: Navigation options and scrollable `.lib-box` promotional cards.
- `.main-content`: Sticky header (`.sticky-nav`) above wrapping `.card-container` rows.
- `.music-player`: Bottom playback controls with custom icon assets (`logo.png`, `play_musicbar.png`, `library_icon.png`).

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/flexbox-regions.svg" alt="Three-Region Flex Layout" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/media-assets.svg" alt="Typography & Media Cards" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Spotify Web Clone Workflow" width="100%">
</p>

Clean HTML structure and CSS Flexbox rules deliver an authentic streaming-app layout without heavy dependencies.

---

## ◆ Why Spotify Web Clone

Reaching for CSS frameworks too early hides how real multi-pane layouts actually work.

This Spotify Web Clone builds a familiar, high-density dark media interface directly with native Flexbox, sticky positioning, and custom styling.

**One HTML document. Pure CSS3 Flexbox. Clean responsive craft.**

---

## ◆ Product

### Navigation Sidebar & Library (`index.html`)

Houses Home/Search controls and playlist/podcast library cards.

### Catalog Feed & Sticky Header

Renders `Recently Played`, `Trending now near you`, and album artwork cards.

### Playback Footer & Assets

Includes 17 image assets (`card1img.jpeg`–`card6img.jpeg`, `player_icon1.png`–`player_icon5.png`, `logo.png`, `library_icon.png`, `play_musicbar.png`).

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Markup | HTML5 (Semantic Sections) |
| Styling | CSS3, Flexbox, Sticky Positioning, Media Queries |
| Typography | Google Fonts (`Montserrat`) |
| Icons | Font Awesome + Custom PNG Player Icons |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Spotify Web Clone System Architecture" width="100%">
</p>

- 100% static frontend: `index.html` + `style.css` + image assets.
- Note: Image paths in `index.html` expect an `./assets/` prefix if served directly; keep assets aligned when deploying.

---

## ◆ Local Setup & Usage

```bash
git clone https://github.com/pothireddybhavyasri/-Spotify-Clone-.git
cd -Spotify-Clone-
# Open index.html in your browser or run a static preview server
python -m http.server 8080
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/-Spotify-Clone-**](https://github.com/pothireddybhavyasri/-Spotify-Clone-)

---

## ◆ Built with purpose

> **Mastering layout, spacing, and visual hierarchy in pure HTML and CSS is the foundation of every great frontend interface.**

**Semantic HTML. Pure Flexbox. Responsive dark UI.**
