# Assignment 5 - Web Accessibility (INFT1206)

Name: Adonay Girma Kebede
Date: 15 December 2026
Exercise: MDN "Accessibility troubleshooting" (bear article)
Page: `index.html` (with `style.css` and `main.js`)

## 1. Colour contrast test

I checked the text/background pairs with the WCAG contrast formula (the same one WebAIM's Contrast Checker uses). AA needs 4.5:1 for normal text.

| Pair | Before | After |
|---|---|---|
| Article text `#2a2a2a` on green `#008000` | 2.79:1 (fail) | `#2a2a2a` on `#e8f5e9`: 12.76:1 (pass AAA) |
| Header title, white on page background `#ddddee` | 1.34:1 (fail) | white on `#1b5e20`: 7.87:1 (pass AAA) |
| Menu links, black on green | 4.09:1 (fail) | white on `#1b5e20`: 7.87:1 (pass AAA) |
| Footer text on green | 2.79:1 (fail) | white on `#1b5e20`: 7.87:1 (pass AAA) |

The nav background `ff80ff` was also missing its `#`, so browsers ignored it. I replaced it with a valid colour.

## 2. Screen reader report (before the fixes)

The original page had no headings (just `<font>` elements), no paragraphs (text separated by `<br>` tags) and a `<div>` for the menu. A screen reader therefore cannot list headings or jump between them, cannot tell where one paragraph ends and the next begins, and reads the whole article as one long block. The images had no alt text, the search box and comment fields had no proper labels, the "Show comments" control was a `<div>` that could not be reached with Tab, and the table cells were not tied to their headers.

## 3. What I changed

- Replaced all `<br>` tags and `<font>` elements with `<p>` and `<h1>`/`<h2>`/`<h3>`, and updated the CSS selectors to match.
- Changed the menu `<div class="nav">` to a `<nav>` (named "Main navigation") and the title area to a `<header>`.
- Added alt text to both images.
- Audio: added a visible transcript (`<details>`) and download links inside the `<audio>` element for browsers without HTML5 audio.
- Search input: added `aria-label` (screen readers only, no visible label).
- Comment form: wrapped the label text in `<label for="...">` linked to each input's `id`.
- Show/hide comments: now a real `<button>` (Tab to focus, Enter/Space to activate) with `aria-expanded`.
- Table: added a `<caption>`, `<th scope="col">` for the top row and `<th scope="row">` for the first column.

## 4. Two more ideas (also added)

1. Client-side validation: both comment fields are now `required`.
2. Mobile layout: a media query removes the 1024px minimum width and stacks the layout on small screens. I also added a screen-reader announcement of how many comments are available, and visible focus outlines.
