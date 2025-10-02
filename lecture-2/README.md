# Lecture 2: HTML + CSS – Build a Birthday Card Website 🎂

---

## 1. Review of HTML
- HTML = content (text, images, structure).
- Basic structure:
```html
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Hello!</h1>
    <p>This is a paragraph.</p>
  </body>
</html>
```

## 2. Introduction to CSS
- CSS = style (colours, fonts, layout).

### Syntax:

```
selector {
  property: value;
}
```

**Example**:
```
h1 {
  color: red;
  font-size: 3em;
}
```
*All h1 tags will be coloured red and have a size of 3em*

**em** is a unit of measurement that indicates size relative to the size of the font. i.e. **3em** sets the new font-size to 3 times the standard font-size for `h1` tags 

### Ways to use CSS:

Inline: <h1 style="color: red;">Heading</h1>

Internal: <style> h1 { color: red; } </style>

External: <link rel="stylesheet" href="style.css"> ✅ Best practice

## 3. Build a Birthday Card 🎉
**index.html**

```
<!DOCTYPE html>
<html>
<head>
  <title>Happy Birthday!</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Happy Birthday, [Name]! 🎂</h1>
  <p>Wishing you an amazing day!</p>
  <nav>
    <a href="gallery.html">Memories</a>
  </nav>
</body>
</html>
```

**style.css**
```
body {
  font-family: 'Dancing Script', cursive;
  background: linear-gradient(pink, purple);
  text-align: center;
  color: white;
  padding: 20px;
}

nav a {
  color: yellow;
  text-decoration: none;
  font-size: 20px;
}
```

**gallery.html**

```
<!DOCTYPE html>
<html>
<head>
  <title>Gallery</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Photo Memories 📸</h1>
  <img src="path/to/image.png" alt="First picture"/>
  <a href="index.html">Back</a>
</body>
</html>
```

## 4. Responsive CSS
Use %, vw, vh instead of fixed px.

Add a media query:

```
@media (max-width: 600px) {
  body {
    font-size: 18px;
  }
}
```

Media queries like this apply on smaller screens that are 600 pixels wide or less.

## 5. Publish with GitHub Pages
1. Create GitHub account.
2. Make repo birthday-card.
3. Add files (via GitHub site or Git).
4. Go to Settings → Pages → Branch: main → /root.
5. Wait a minute, then open link!

## 🎯 Stretch Goals
Add CSS animation:

```
h1 {
  animation: bounce 1s infinite;
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
```

- Add custom fonts from Google Fonts.
- Add images or a gallery grid.
- Host on Netlify or Vercel for extra features.
