# HTML & CSS Beginner Activities

A set of **10 beginner-friendly website projects** for Grade 9–12 students learning HTML and CSS. Each activity is a complete, ready-to-open webpage that students can study, customize, and make their own.

> **No JavaScript. No frameworks. No inline CSS.** Just clean HTML5 and an external CSS file.

---

## What's Inside

Each folder contains exactly two files:

```
01_School_Website/
├── index.html    ← the page structure (content)
└── style.css     ← the design (colors, layout, fonts)
```

| # | Project | Difficulty | Main Skills Practiced |
|---|---------|:----------:|-----------------------|
| 01 | **School Website** | ★☆☆ | Semantic HTML, navigation bar, sections, Flexbox, CSS Grid cards |
| 02 | **Personal Profile Card** | ★☆☆ | Centering with Flexbox, circular images, `box-shadow`, `:hover` |
| 03 | **Restaurant Menu** | ★★☆ | Grid layout, `object-fit`, alternating section colors, price rows |
| 04 | **Online Shop** | ★★☆ | Product cards, `position: absolute` badges, strikethrough prices, disabled buttons |
| 05 | **Gaming Website** | ★★☆ | Dark theme, neon `text-shadow` glow, styled tables, genre tags |
| 06 | **Personal Portfolio** | ★★★ | Multi-section page, progress bars, two-column hero, project gallery |
| 07 | **Hotel Resort** | ★★★ | Elegant typography, featured cards, styled form inputs, multi-column footer |
| 08 | **News Blog** | ★★★ | Two-column layout (`2fr / 1fr`), sidebar, CSS counters, category tags |
| 09 | **Movie Streaming** | ★★★ | Horizontal scrolling rows, `transform: scale()`, gradient overlays |
| 10 | **Fitness Gym** | ★★★ | Pricing table, `:nth-child` table rows, highlighted plan, full landing page |

The activities get harder as the numbers go up, so students can work through them in order.

---

## How to Use

1. **Download** or clone this repository.
2. Open any project folder, for example `01_School_Website`.
3. **Double-click `index.html`** to open it in your browser (Chrome, Edge, Firefox, or Safari).
4. Open `index.html` and `style.css` in a code editor such as [VS Code](https://code.visualstudio.com/) to read and edit them.
5. Save your changes and **refresh the browser** to see the result.

> Images come from [placehold.co](https://placehold.co/), so an internet connection is needed for them to appear.

### View the projects online (GitHub Pages)

1. Go to **Settings → Pages**.
2. Under *Source*, choose **Deploy from a branch → `main` → `/ (root)`** and save.
3. After a minute or two, each project is live at:
   `https://<your-username>.github.io/<repo-name>/01_School_Website/`

---

## Instructions for Students

Every `index.html` begins with a header comment like this:

```html
<!--
  Activity 01 — School Website
  Student Name: ______________
  Section:      ______________
  Date:         ______________
-->
```

**Fill in your name, section, and date first.** Then complete the tasks below.

### Customization Challenges

Try these in order, from easy to hard:

1. **Change the colors.** Every stylesheet starts with CSS variables in `:root { ... }`. Edit those values and the whole page changes.
2. **Change the text.** Replace the school, restaurant, or person with your own. Use real names, prices, and descriptions.
3. **Change the images.** Replace the placehold.co links with your own photos. Put them in an `images/` folder and update the `src`.
4. **Change the fonts.** Edit the `--font-main` (or similar) variable.
5. **Add a new section.** Copy an existing `<section>` in the HTML and add matching CSS.
6. **Resize the browser window** and watch the media queries adapt the layout.
7. **Make it yours.** Redesign a project completely with a different theme.

---

## Concepts Covered

**HTML5**
- Document structure: `<!DOCTYPE>`, `<head>`, `<body>`
- Semantic elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<time>`
- Links, images, lists, tables, and forms
- Linking an external stylesheet

**CSS3**
- CSS variables (custom properties) with `:root`
- The box model: margin, padding, border, `box-sizing`
- Flexbox and CSS Grid layouts
- `position`: relative, absolute, sticky
- Pseudo-classes and pseudo-elements: `:hover`, `:nth-child`, `::before`
- Transitions, transforms, gradients, and shadows
- Responsive design with media queries (tablet and mobile breakpoints)

---

## Repository Rules (for teachers)

These activities follow these rules so that students focus on the fundamentals:

- Only `index.html` and `style.css` in each project
- No JavaScript
- No CSS frameworks such as Bootstrap or Tailwind
- No inline CSS and no `<style>` blocks
- Educational comments in the CSS explain what each part does

### Suggested Grading Rubric (100 points)

| Criteria | Points |
|----------|:------:|
| Student information filled in | 10 |
| Content customized (text and images changed) | 20 |
| Color theme customized using CSS variables | 20 |
| Code is clean, indented, and organized | 15 |
| Page looks good on desktop **and** mobile | 15 |
| Creativity and extra features added | 20 |

---

## Project Structure

```
HTML_CSS_Activities/
├── 01_School_Website/
├── 02_Personal_Profile_Card/
├── 03_Restaurant_Menu/
├── 04_Online_Shop/
├── 05_Gaming_Website/
├── 06_Personal_Portfolio/
├── 07_Hotel_Resort/
├── 08_News_Blog/
├── 09_Movie_Streaming/
├── 10_Fitness_Gym/
└── README.md
```

---

## Notes

- The forms, buttons, and search icons in these projects are **visual only**. They do not submit or do anything, since there is no JavaScript.
- All names, prices, and brands in the sample pages are made up for practice.
- The sample pages are free to use, copy, and modify for classroom learning.

Happy coding!
