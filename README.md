# Abdelrahman Wael Ahmed — Portfolio

A responsive, bilingual multi-page portfolio built with Vite, React, Three.js / React Three Fiber, Framer Motion, and Lucide icons. It includes Home, About, Work, Journal, and Contact pages; a cursor-reactive wireframe eye and orbital ring; a filterable photo-led project gallery; and animated Arabic/English layouts.

## GitHub Pages

The repository includes a GitHub Actions workflow that builds the site and deploys it to GitHub Pages on every push to `main`. The public site URL is `https://abdostack383.github.io/abdelrahman-wael-portfolio/` after the first workflow run completes.

## Run locally

Requires Node.js 20.19+ or 22.12+ and npm.

```sh
npm install
npm run dev
```

Create a production build with `npm run build`, then preview it with `npm run preview`.

## Personalize

- Update English and Arabic copy in the `copy` object in `src/App.jsx`.
- Replace the portfolio intro, six project concept cards, journal entries and skill list in the same file.
- Replace Unsplash photo IDs with your own image files or hosted image URLs.
- Update the sample email (`hello@example.com`) and social links in the Contact page.
- Adjust the page title and description in `index.html`.

Project and journal cards are design concepts with placeholder descriptions; stock Unsplash photos are used to demonstrate the visual direction. The 3D canvas uses a modest pixel ratio and reduced-motion preferences reduce page transitions. The contact form is a front-end prototype and needs an email service or backend to deliver messages. Google Fonts and Unsplash images load from their hosted services.

## Structure

```text
index.html
src/
  App.jsx
  main.jsx
  styles.css
```

