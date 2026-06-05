# Academic Portfolio (IT Student)

This is a single-file academic portfolio site for an IT student. The site is self-contained at `index.html` and includes project cards, screenshots, and a capstone highlight.

How to publish

- Option A — GitHub Pages (recommended for static sites):
  1. Create a new repository on GitHub (e.g. `portfolio`).
  2. Add the remote and push:

```bash
git remote add origin https://github.com/<your-username>/<repo>.git
git branch -M main
git push -u origin main
```

  3. In the repository settings, enable GitHub Pages from the `main` branch (root) and visit the provided URL.

- Option B — Vercel / Netlify:
  - Sign in to Vercel or Netlify and import the GitHub repository. Both services automatically detect static sites and provide a deploy URL.

Local development

Open `index.html` in a browser to preview locally. You can use a simple static server, for example with Python 3:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

Contact

Author: IT Student
Email: coc646096@gmail.com
GitHub: kurtpacia-bit
