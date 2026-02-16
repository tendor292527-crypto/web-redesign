# web redesign

This repository contains a front‑end redesign of the Wayfair website built with static HTML, CSS and JavaScript.  The project is organized as a collection of pages that mimic a simple e‑commerce site, including a homepage, product pages, sign-in/up forms, and checkout flows.  

> ⚠️ This is a static prototype. There is no backend or build tooling; simply open the HTML files in a browser to view the pages.

## 📁 Repository Structure

```
/ (root)
├─ index.html                # landing page
├─ checkout.html             # checkout step
├─ sign-in.html / sign-up.html # authentication pages
├─ ...                       # other standalone HTML pages
├─ styles.css                # main stylesheet
├─ assets/                   # third‑party assets (CSS, JS, fonts, images)
├─ Images/                   # project images used by the pages
├─ ProductPgAssets/          # additional resources for product pages
├─ FooterAssets/             # footer‑specific assets
└─ ...                       # many other HTML/CSS/JS files matching page content
```

The `scss` folders contain source Sass partials used to generate the CSS, but no preprocessing is configured in this repo.

## 🛠️ Dependencies

The project relies on the following libraries (included locally under `assets`/`FooterAssets`/`ProductPgAssets`):

- [Bootstrap 5](https://getbootstrap.com/) for responsive layout and components
- tiny-slider for carousels
- GLightbox for lightbox functionality
- WOW.js / animate.css for animations
- jQuery (implicitly via some scripts)
- Custom CSS and JavaScript in `styles.css` and `js/main.js`

## 🚀 Getting Started

1. Clone or download the repository to your local machine.
2. Navigate to the project folder.
3. Open `index.html` (or any other `.html` file) in your web browser.  Alternatively, you can serve the directory with a simple HTTP server:

   ```bash
   # Python 3
   python -m http.server 8000
   # or using Node.js
   npx serve .
   ```

4. Browse through the pages using the links in the navbar.  Forms and search inputs are for demonstration only and do not submit to a backend.

## 📝 Notes

- Many pages are prototypes and contain placeholder links/images.
- The SCSS files are pre‑organized by component but not compiled automatically.
- Copying assets into multiple folders (`assets`, `FooterAssets`, etc.) is redundant and could be cleaned up.

## 🤝 Contributing

Feel free to fork the project and make improvements.  Since this is a static prototype, contributions may include:

- Cleaning up unused files and assets
- Adding a build step for Sass
- Implementing responsive enhancements or accessibility fixes
- Integrating with a real backend

Just open a pull request with your changes.

## 📄 License

This project does not include a license file.  Add one as needed.
