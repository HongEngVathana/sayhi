# Toeurng Sreyna — Portfolio

A cute, grid-based, multi-page portfolio site with Home, About, Work, and
Contact pages. Built with HTML, CSS, vanilla JS, Tailwind CSS (via CDN),
and Remix Icon for all icons.

## Folder structure

```
portfolio/
├── index.html            Home page
├── about/
│   └── index.html         About page
├── work/
│   └── index.html         Work page
├── contact/
│   └── index.html         Contact page
├── css/
│   └── style.css          Shared styles (colors, cards, buttons, animations)
├── js/
│   └── script.js          Shared JS: mobile menu, scroll reveal, form
├── assets/
│   └── images/            Put your photos / project screenshots here
└── README.md
```

Each page is a real, separate `.html` file (so URLs look like
`yoursite.com/about/`, `yoursite.com/work/`, etc.), and all four pages
share the same `css/style.css` and `js/script.js`.

## How to view it

Just double-click `index.html` — no build step, no server required.
The other pages link to each other through the nav bar. For live-reload
while editing, open the folder in VS Code and use the "Live Server"
extension.

## How to customize

- **Your info**: search each `index.html` file for "Toeurng Sreyna" —
  replace the name, bio, email, and social links.
- **Icons**: every icon is a Remix Icon, e.g. `<i class="ri-mail-line"></i>`.
  Browse more icons and their class names at https://remixicon.com and
  swap any `ri-*` class to change one.
- **Projects**: each project lives in `work/index.html` as a
  `<div class="card">` — duplicate or edit these blocks.
- **Colors**: all colors are CSS variables at the top of `css/style.css`
  (`--pink`, `--lavender`, `--mint`, `--cream`, `--ink`) — change them once
  and they update across all four pages.
- **Images**: drop photos into `assets/images/` and reference them like
  `<img src="../assets/images/your-photo.jpg">` (from a subpage) or
  `<img src="assets/images/your-photo.jpg">` (from the home page).
- **Contact form**: it currently just shows a confirmation message on
  submit. Connect it to a service like Formspree or EmailJS to actually
  receive messages — see the `contactForm` handler in `js/script.js`.

## Deploying

Since it's plain HTML/CSS/JS, you can drag this whole folder into
Netlify, Vercel, or GitHub Pages and it'll go live as-is — each
subfolder becomes its own clean URL automatically.
