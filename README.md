# Babouches Boutaramt | أحدية بترعمت

Multilingual (Arabic, French, English) e-commerce showcase and catalogue website for **Babouches Boutaramt**, a traditional handmade Moroccan babouche workshop in **Tafraout, Morocco** (over 30 years of craftsmanship).

🌐 **Live Demo:** [https://bout-m.github.io/babouches-site/](https://bout-m.github.io/babouches-site/)

## ✨ Features

- **Multilingual UI (`AR` / `FR` / `EN`)** with automatic RTL/LTR layout switching and saved language preference (`localStorage`).
- **Category Filtering:** Browse by `All`, `Men`, `Women`, and `Kids`.
- **Live Google Sheets Catalogue Sync:** Dynamically loads product data (codes, categories, stock status, multilingual names, sizes, colours) from Google Sheets CSV with a built-in fallback catalogue.
- **Interactive Product Lightbox:** Click any model to view multiple product photos in a modal gallery.
- **Direct WhatsApp Ordering:** One-click WhatsApp order buttons pre-filled with the selected model in the active language.
- **Responsive Design:** Mobile-friendly layout with quick access to workshop location (Google Maps), opening hours, and delivery info.

## 🛠️ Tech Stack

- **HTML5**
- **CSS3** (Custom properties, CSS Grid, Flexbox, responsive design)
- **Vanilla JavaScript** (i18n, CSV parser, dynamic DOM rendering, `<dialog>` lightbox)

## 📁 Project Structure

```text
babouches-site/
├── index.html      # Main application (markup, styling, i18n, and catalogue logic)
├── images/         # Brand logo and product photography
└── README.md
```
