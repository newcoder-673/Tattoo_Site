# Cade Bennett Tattoo — Personal Website

Portfolio and booking site for Cade Bennett, tattoo artist at AK Tattoo, Anchorage Alaska.

**Live site:** https://cadebennett.com  
**Instagram:** [@cade_tattooing_alaska](https://instagram.com/cade_tattooing_alaska)  
**Shop:** AK Tattoo · 409 W Northern Lights Blvd · Anchorage, AK 99503  
**Hours:** Mon–Sat 12–6pm · (907) 748-5922

---

## Stack

Single-file HTML/CSS/JS — zero dependencies, zero frameworks.  
Images optimized and served from `/images/`.

## Deployment

### GitHub Pages (free)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your site will be live at `https://yourusername.github.io/cade-bennett-tattoo`
5. To use a custom domain, add it in **Settings → Pages → Custom domain** and point your DNS

### Netlify (free, recommended — includes form handling)
1. Drag the entire folder into [netlify.com/drop](https://netlify.com/drop)
2. Or connect your GitHub repo for auto-deploys on every push
3. To activate the contact form: add `netlify` attribute to the `<form>` tag in `index.html` and remove `e.preventDefault()` from the script

### Formspree (alternative form backend)
1. Sign up at [formspree.io](https://formspree.io) (free tier available)
2. Create a form and copy your endpoint code
3. Add `action="https://formspree.io/f/YOURCODE" method="POST"` to the `<form>` tag
4. Remove `e.preventDefault()` from the script at the bottom of `index.html`

---

## File Structure

```
cade-bennett-tattoo/
├── index.html          ← entire site (HTML + CSS + JS)
├── images/             ← all optimized images
│   ├── DSC07056.jpeg   ← hero (shop exterior night)
│   ├── IMG_0924.jpeg   ← nav portrait + about main
│   ├── IMG_9658.jpeg   ← about secondary (painting)
│   ├── IMG_2854.jpeg   ← portfolio: Alaska scene
│   ├── IMG_2532.jpeg   ← portfolio: pumpkin & moon
│   ├── IMG_7676.jpeg   ← portfolio: blue fox
│   ├── IMG_2338.jpeg   ← portfolio: Hello Kitty
│   ├── IMG_1662.jpeg   ← portfolio: botanical sprig
│   ├── IMG_8243.jpeg   ← portfolio: flash sheet
│   ├── DSC08212.jpeg   ← shop: full interior
│   ├── DSC07097.jpeg   ← shop: exterior day
│   ├── DSC08691.jpeg   ← shop: Cade's station
│   ├── DSC08722.jpeg   ← shop: artist working
│   ├── DSC07120.jpeg   ← shop: exterior night
│   └── DSC08058.jpeg   ← shop: entrance
├── .gitignore
└── README.md
```

---

## To update content

- **Add tattoo photos:** drop new images into `/images/` and add `<div class="gi">` blocks in the portfolio grid in `index.html`
- **Update hours/address:** search for `12:00 pm` or `Northern Lights` in `index.html`
- **Update email:** search for `cade@example.com` and replace throughout

---

*Built for maximum SEO, fast load, zero bloat.*
