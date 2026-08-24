# Marko Janković — Product Portfolio

A static one-page portfolio covering six AI-native products built end-to-end: product strategy, specs, AI architecture, and the code itself.

**Products:** DevQuest · EduGen · Astera · DialogueLab · InfluenceGen · Nabavkoni

## Structure

```
index.html      the entire site (no build step, no dependencies)
img/            product screenshots and profile photo
```

Fonts load from Google Fonts; everything else is local.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploying

The site is static, so any host works.

**Vercel**

```bash
npx vercel --prod
```

**GitHub Pages** — enable Pages in repository settings, source: `main` branch, `/ (root)`.

## Editing

Content lives directly in `index.html`. Each product is one `<article class="case">` block containing: problem, role, key product decisions, AI usage, biggest challenge, and impact. Colors and typography are defined once as CSS custom properties in `:root`.

---

Contact: [jankovicmarko0509@gmail.com](mailto:jankovicmarko0509@gmail.com) · [linkedin.com/in/markojankovicc](https://linkedin.com/in/markojankovicc)
