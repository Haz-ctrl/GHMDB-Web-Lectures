> **THE BEST WAY TO VIEW THIS DOCUMENT: IN VSCODE, RIGHT-CLICK NOTES.MD AND SELECT OPEN PREVIEW (SHIFT-COMMAND-V)**

# 📘 Lecture 1: Markdown & The Foundations of Web Development

Welcome! This lecture is intended to give some rough notes on starter knowledge about markdown and html. We'll go over setup instructions for software, but first, here's an overview of the project we have, the files and how to use them.

## Part 0: What We'll Build & How to Open It

**Project Overview**

We have a tiny website with four example pages and one hub page:

```
lecture-1/
├─ home.html        ← master index (navigation hub)
├─ index.html       ← headings, links, lists, images
├─ second.html      ← formatting tags, quotes, code
├─ third.html       ← tables, forms, audio/video
├─ extras.html      ← semantic tags, interactive, iframe
└─ pictures/
   └─ kurt_russell.webp (or your own image)
```

This is similar to how the first ever website [CERN](https://info.cern.ch/) was made! The HTML files represent *webpages* which come together and form a hierarchy/tree to form the full *website*

### How to View It (3 Options)

**The easy way (recommended)**: VS Code + Live Server

Open the folder in VS Code → Right‑click home.html → Open with Live Server.

A browser tab opens at http://127.0.0.1:5500/home.html (port number may vary).

Any time you save a file, the page auto‑reloads.

**OR: Double‑click home.html**

Works, but relative paths to other files still need to be correct. No auto‑reload.

*Tip*: Always start at home.html. It links to the other pages so you can quickly test styles and tags.

## Part 1: Install the Tools (VS Code + Live Server)

### Step‑by‑Step

Install VS Code by downloading the macOS version from this link: https://code.visualstudio.com/

#### Open your project folder:

VS Code → File → Open Folder… → choose the lecture-1 folder.

#### Install Live Server extension:

Sidebar Extensions (⇧⌘X / Command+Shift+X) → search “Live Server” by Ritwick Dey → Install.

#### Run the site:

In the Explorer, right‑click home.html → Open with Live Server.

#### Stop/restart:

Use the Status Bar “Port : 5500” button or the Command Palette (⇧⌘P / Command+Shift+P) → Stop Live Server.

### Keyboard Shortcuts

Open Command Palette: ⇧⌘P / Command+Shift+P

Toggle Terminal: ⌃⇧` / Ctrl+Shift+`

Quick Open a file: ⌘P / Command+P

## Part 2: Markdown – Writing Developer‑Friendly Notes

Markdown is like a universal notebook for developers. Instead of clicking toolbar buttons, you use symbols that are easy to read in plain text.

Headings

# H1  
## H2  
### H3  
#### H4  
##### H5  
###### H6

####### (7 hashes) doesn’t create a heading—just normal text.

Text Styles

*Italics*   → *Italics*
**Bold**    → **Bold**
***Both***  → ***Both***

Code

Inline: `alert('Hi')` → alert('Hi')

Block:
```html
<h1>Hello</h1>
```

### Links & Images
[VS Code](https://code.visualstudio.com/)

![Cat](https://placekitten.com/200/200)

**Why Markdown?** Small files, portable, easy to version control, great with code.

**Mini‑task:** Create `notes.md` with: a heading, a short intro in italics, a numbered list of your favorite foods, and a link to your favorite site. Refer to the Markdown cheat sheet if you want to add elements not covered here, like tables etc.

---

## Part 3: HTML – The Structure of the Web

### The Web Trifecta
- **HTML** → structure  
- **CSS** → presentation  
- **JavaScript** → interactivity

### Pages (What Each Demonstrates)
- **`index.html`**: headings, paragraphs, links, images, ordered/unordered lists.  
- **`second.html`**: text formatting (`<mark>`, `<del>`, `<ins>`), `<blockquote>`, `<pre><code>…</code></pre>`.  
- **`third.html`**: `<table>`, `<form>`, `<audio>`, `<video>`.  
- **`extras.html`**: semantic layout (`<header> <nav> <main> <section> <article> <aside> <footer>`), inline semantics (`<abbr> <dfn> <cite> <time> <small> <sup> <sub>`), interactive (`<details> <summary> <progress> <meter>`), embedded content (`<iframe>`).  
- **`home.html`**: the **master index** linking to all of the above.

### Minimal HTML Document
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Page Title</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <h1>Hello</h1>
  <script src="script.js" defer></script>
</body>
</html>
```
> `defer` tells the browser to load the script without blocking the HTML and run it after parsing.

### Paths & Linking (Very Important!)
- **Relative paths** (most common in small projects):
  - `./file.txt` → current folder  
  - `../file.txt` → parent folder  
  - `images/pic.jpg` → a child folder named `images`
- **Absolute paths** (start with `/` or a full URL): for linking to external sites.

**Examples**
```html
<a href="second.html">Go to Page 2</a>
<a href="https://example.com" target="_blank" rel="noopener">External site</a>
<img src="./pictures/kurt_russell.webp" alt="Kurt Russell" width="50" height="50" />
```

### Accessibility Basics
- Always include **`alt`** on images: describes the image for screen readers.
- Use **headings in order** (`h1` → `h2` → `h3` …).
- Prefer **semantic tags** (`<nav>`, `<main>`, `<footer>`) over generic `<div>` when possible.

### Metadata You’ll See Soon
```html
<meta name="description" content="Short summary for search engines." />
<link rel="icon" href="/favicon.ico" />
```

---

## Part 4: Open & Navigate the Site (Hands‑On)

1. Start **Live Server** on `home.html`.
2. Click through each link: `index.html`, `second.html`, `third.html`, `extras.html`.
3. Make a small edit on each page (e.g., change a heading). Save and watch the browser reload.
4. Add a new list item on `index.html`. Add a new table row on `third.html`. Save and verify your change appears.

**Bonus:** Open **DevTools** (Right‑click → *Inspect* or **F12**). In the *Elements* panel, hover elements to see their boxes.

---

## Part 5: Common Pitfalls & Fixes

- **Broken image/link** → check the **path**. Is the filename exact (case‑sensitive on many servers)? Is the file really in that folder? Try giving the absolute path of the file instead.
- **Changes not showing** → refresh, or confirm Live Server is running on the right folder. Verify you edited the same file the browser opened.  
- **Strange characters** → ensure `<meta charset="UTF-8">` exists in `<head>`.  
---

## Part 6: Troubleshooting Checklist

- [ ] Live Server opened the right folder (you should see your files in the browser’s 5500 directory listing if you open `/`).
- [ ] Your file tree matches the paths you used.
- [ ] Filenames have the correct **case** and **extension** (e.g., `.html`, `.css`).
- [ ] You saved the file (look for the small dot in the editor tab name).
- [ ] Clear the browser cache/hard reload if assets seem stuck (Shift + Reload).

---

## Part 7: What’s Next (Lecture 2 Teaser)

- Create a `styles.css` that integrates a proper design: colors, spacing, fonts.  
- Learn the CSS box model, selectors, pseudo‑classes, and layout with Flexbox/Grid.  
- Add a responsive nav to `home.html` and consistent typography across all pages.
- Get started on your first website: a birthday card!
---

### Appendix A: Tag Glossary (Used in This Project)

- **Structure:** `html`, `head`, `meta`, `title`, `link`, `body`, `header`, `main`, `section`, `article`, `aside`, `footer`, `nav`  
- **Text:** `h1`–`h6`, `p`, `strong`, `em`, `small`, `sup`, `sub`, `abbr`, `dfn`, `cite`, `time`, `mark`, `del`, `ins`, `a`, `blockquote`, `code`, `pre`  
- **Lists:** `ul`, `ol`, `li`  
- **Media:** `img`, `audio`, `video`, `source`, `iframe`  
- **Interactive:** `details`, `summary`, `progress`, `meter`, `button`  
- **Data/Input:** `table`, `thead`, `tbody`, `tr`, `th`, `td`, `form`, `label`, `input`, `select`, `option`, `textarea`

---

### Appendix B: Copy‑Paste Snippets

**Starter `home.html` nav**
```html
<nav aria-label="Main">
  <ul>
    <li><a href="index.html">Index</a></li>
    <li><a href="second.html">Second</a></li>
    <li><a href="third.html">Third</a></li>
    <li><a href="extras.html">Extras</a></li>
  </ul>
</nav>
```

**Viewport & Charset (place in `<head>` of each page)**
```html
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

**Open external links safely**
```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Example</a>
```

**Image with alt and size**
```html
<img src="pictures/kurt_russell.webp" alt="Portrait of actor Kurt Russell" width="50" height="50" />
```

---

### Helpful links and resources
[Beginner Frontend Roadmap](https://roadmap.sh/frontend?r=frontend-beginner) - contains resources for learning HTML and CSS
\
[W3Schools](https://www.w3schools.com/) - extensive documentation on many web technologies; you can learn HTML, CSS etc. from here as well, with interactive examples!
