# Rishabh Saini – Portfolio Website

A fast, responsive portfolio for a Salesforce Developer, built with plain HTML, CSS and JavaScript. It has no frameworks and no build step.

## Features

- Responsive layout that works on phones, tablets and desktops
- Light and dark theme: follows the device setting, with a toggle button that remembers the choice
- Sticky navigation that highlights the section you are viewing
- Scroll progress bar, scroll-reveal cards and a parallax mountain hero (modern browsers; other browsers see the page without the animations)
- Animated gradient border on the project card, hover focus effects on skills and certifications
- Respects `prefers-reduced-motion`, and includes a print style
- Sections: Hero, Stats, Experience, Project, Skills, Certifications, Education, Contact

## Project structure

```
portfolio/
├── index.html   # page content
├── style.css    # all styling (layers, nesting, container queries, scroll animations)
├── script.js    # theme toggle and active nav link
├── photo.jpg    # your profile photo (add this yourself, optional)
└── README.md
```

## Run locally

1. Download the folder and keep all files together.
2. Open `index.html` in a browser.

Optional: serve it with a local server instead.

```bash
# Python
python3 -m http.server 8000
# then open http://localhost:8000
```

The fonts (Bricolage Grotesque and IBM Plex Sans) load from Google Fonts, so you need an internet connection to see them. Without it, the page falls back to system fonts.

## Customise

| What | Where |
| --- | --- |
| Name, intro, role | `<header class="hero">` in `index.html` |
| Experience, project, skills, certifications, education | the matching `<section>` in `index.html` |
| Email and phone | the `mailto:` and `tel:` links in the hero and footer |
| Colours | the variables at the top of `style.css` (`--glacier`, `--pine`, `--sun`, `--night`) |
| Dark theme colours | the two dark blocks in the `tokens` layer of `style.css` |

### Add a profile photo

1. Save a square or head-and-shoulders photo as `photo.jpg` in the same folder (under about 300 KB).
2. Add this at the top of the `<div class="wrap">` inside the hero:

   ```html
   <div class="avatar-box">
     <img src="photo.jpg" alt="Photo of Rishabh Saini">
   </div>
   ```

3. Add this to the end of `style.css`:

   ```css
   .hero .wrap{text-align:center}
   .avatar-box{
     inline-size:clamp(130px,32vw,220px);
     aspect-ratio:1 / 1;
     margin:0 auto 24px;
     border-radius:50%;
     overflow:hidden;
     border:4px solid var(--sun);
     box-shadow:0 0 0 10px rgb(255 255 255 / .08), 0 20px 50px rgb(0 0 0 / .4);
   }
   .avatar-box img{inline-size:100%;block-size:100%;object-fit:cover;object-position:center top}
   .hero .lead{margin-inline:auto}
   .hero .cta{justify-content:center}
   ```

### Add profile links

Add links to LinkedIn, GitHub, LeetCode and your Trailhead profile in the footer, for example:

```html
<a class="btn" href="https://www.linkedin.com/in/your-profile">LinkedIn</a>
```

## Deploy for free

**GitHub Pages**
1. Create a repository and upload these files.
2. Go to Settings, then Pages, and choose the main branch as the source.
3. Your site will be live at `https://<username>.github.io/<repository>/`.

**Netlify**
1. Go to app.netlify.com/drop.
2. Drag the folder onto the page.

## Browser support

Works in current Chrome, Edge, Safari and Firefox. Scroll-driven animations need a recent Chrome, Edge or Safari. Elsewhere the page shows normally without them.

## Contact

Rishabh Saini · rishabhsaini768@gmail.com · +91-7565856527 · Greater Noida, Uttar Pradesh
