# 🥗 Foody — Healthy Food Website

A professional, fully responsive healthy-food restaurant website built with
**HTML5, CSS3 and Vanilla JavaScript** — featuring buttery smooth scrolling,
3D animations and a working shopping cart.

> **Healthy Eating is an Important Part of Lifestyle** — We prepare delicious
> food for you, delivered fresh within 30 minutes.

## ✨ Features

- 🎨 **Reference-matched design** — cream background, red/orange headline,
  green 20% Off badge and pink / orange / green / purple dish cards
- 🌊 **Buttery smooth scrolling** with [Lenis](https://github.com/darkroomengineering/lenis)
- 🎬 **3D animations** with [GSAP](https://gsap.com) + ScrollTrigger —
  headline reveal, floating salad bowl, parallax leaves, scroll reveals
- 🖱️ **3D tilt cards** — dish, menu, service and restaurant cards tilt in
  real 3D following your mouse
- 🛒 **Working cart** — add dishes, change quantities, free delivery over $20,
  checkout confirmation
- 🔍 **Live search** — find a dish and add it to the cart instantly
- 🍽️ **Menu filters** — Salads / Bowls / Desserts with animated transitions
- 🎁 **Offer section** — copyable `FOODY20` code with a live countdown
- ⭐ **Auto-rotating testimonials**, newsletter form, sign-in modal
- 📱 **Fully responsive** — mobile menu, touch-friendly carousel (drag + arrows)
- ♿ **Accessible** — semantic HTML, ARIA labels, `prefers-reduced-motion` support

## 🗂️ Project Structure

```
foody-healthy-food-website/
├── index.html              # Main page (Home, Menu, Offers, Foods, Services, Restaurants)
├── README.md               # This file
├── .gitignore
└── assets/
    ├── css/
    │   └── style.css       # All styles, colours, animations, responsive rules
    ├── js/
    │   ├── main.js         # Smooth scroll, GSAP animations, cart, search, filters
│   └── vendor/         # GSAP, ScrollTrigger & Lenis (local — works offline)
    └── images/             # Local food & restaurant photos
        ├── hero-salad.jpg
        ├── salad-1.jpg … salad-4.jpg
        ├── bowl-1.jpg, bowl-2.jpg
        ├── dessert-1.jpg, dessert-2.jpg
        ├── food-1.jpg, food-2.jpg
        └── restaurant-1.jpg … restaurant-3.jpg
```

## 🚀 How to Run

No build step needed — it's a static website.

**Option 1 — just open it**
Double-click `index.html` in your browser.

**Option 2 — local server (recommended)**
```bash
# Python
python -m http.server 8000
# then open http://localhost:8000
```

**Option 3 — VS Code**
Install the *Live Server* extension, right-click `index.html` →
**Open with Live Server**.

## 🌐 Deploy Free (GitHub Pages)

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch** →
   branch `main`, folder `/ (root)` → **Save**.
4. Your live website link will appear in a minute:
   `https://your-username.github.io/your-repo-name/`

It also works on Netlify, Vercel and Cloudflare Pages — just drag & drop
the folder.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Layout, colours, 3D transforms, responsive design |
| Vanilla JavaScript | Cart, search, filters, modals, countdown |
| GSAP + ScrollTrigger | Scroll & entrance animations |
| Lenis | Smooth scrolling |
| Google Fonts | Poppins + Plus Jakarta Sans |

## 🎨 Colour Palette

| Colour | Hex | Used for |
|---|---|---|
| Cream | `#FFF7EA` | Page background |
| Red | `#E93B2B` | Logo, buttons, headline accent |
| Orange | `#F59A3D` | Headline accent, highlights |
| Badge Green | `#A9C256` | 20% Off badge |
| Pink | `#F07D8C` | Dish card 1 |
| Orange Card | `#F68B2E` | Dish card 2 |
| Green Card | `#63C74D` | Dish card 3 |
| Purple | `#6C63E8` | Dish card 4 |

## 📸 Image Credits

Food and restaurant photos from [Unsplash](https://unsplash.com) (free to use).

---

Made with 💚 for a healthy lifestyle.
