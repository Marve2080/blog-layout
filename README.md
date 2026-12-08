# News & Articles: Blog Layout

A static, image-driven blog landing section built with plain HTML and CSS. It features a large page heading, a category navigation list, and a five-card grid where each card pairs an image with an overlaid caption.

## Preview

The grid is arranged in two rows:

```
+---------------------+---------------------+
|      Card 1         |      Card 2         |
|     (3 columns)     |     (3 columns)     |
+----------+----------+----------+----------+
|  Card 3  |  Card 4  |  Card 5  |
| (2 cols) | (2 cols) | (2 cols) |
+----------+----------+----------+
```

Top row: two wide cards. Bottom row: three narrower cards.

## Features

- CSS Grid layout using named `grid-area` placement (6-column, 2-row grid)
- Image cards with overlaid captions
- Semi-transparent caption blocks with a `backdrop-filter` blur effect
- Horizontal category navigation (All, Latest, Politics, Workspace)
- No JavaScript, frameworks, or build tools required

## Project Structure

```
.
├── index.html
├── index.css
└── assets/
    └── src/
        ├── IMG-20260522-WA0015.jpg
        ├── IMG-20260522-WA0016.jpg
        ├── IMG-20260522-WA0017.jpg
        ├── IMG-20260522-WA0018.jpg
        └── IMG-20260522-WA0019.jpg
```

## Getting Started

1. Clone or download the project.
2. Make sure the five images are in `assets/src/` with the filenames used in `index.html` (or update the `src` paths).
3. Open `index.html` in any modern browser.

No installation or server is needed.

## Customization

### Change the headline or categories
Edit the `<h1>` inside `.head` and the `<li>` items inside `.align` in `index.html`.

### Swap images and captions
Each card follows this structure:

```html
<div class="first item">
  <img src="./assets/src/your-image.jpg" />
  <p>Your caption here</p>
</div>
```

### Adjust the grid
The grid is defined in `.pic`:

```css
.pic {
  display: grid;
  grid-template-columns: repeat(6, 210px);
  grid-template-rows: 400px 400px;
  gap: 9px;
}
```

Card positions are set with `grid-area: row-start / col-start / row-end / col-end`. For example, `.first` spans columns 1 to 3 on row 1:

```css
.first { grid-area: 1 / 1 / 2 / 4; }
```

### Move the caption
Caption position is controlled by `top` and `right` on the `p` selector. Change these values to reposition the label over each image.

## Browser Support

Works in all current versions of Chrome, Edge, Firefox, and Safari. The `backdrop-filter` blur is progressive enhancement; older browsers will simply show a solid caption background.

## Known Limitations and Ideas for Improvement

- **Fixed widths:** the grid uses `210px` columns (about 1,280px total), so it will overflow on tablets and phones. Consider `repeat(6, 1fr)` plus a media query that collapses to one or two columns on small screens.
- **Images may distort:** `img` uses `width: 100%; height: 100%` without `object-fit`. Adding `object-fit: cover;` keeps photos from stretching.
- **Accessibility:** add meaningful `alt` text to every `<img>`.
- **Category navigation:** the list items are not links or buttons yet. Convert them to `<a>` or `<button>` elements and add filtering behavior.
- **Page title:** update the `<title>` from "Document" to something descriptive.
- **Caption styling:** the `p` selector is global. Scope it (e.g. `.item p`) so it doesn't affect other paragraphs added later.
- **Heading size:** `5rem` is very large on small screens; consider `clamp()` for fluid sizing.

## License

Free to use and modify for personal and learning projects.
