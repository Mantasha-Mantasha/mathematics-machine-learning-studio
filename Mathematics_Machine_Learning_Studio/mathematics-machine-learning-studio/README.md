# Mathematics & Machine Learning Studio

An independent, responsive educational website connecting mathematical foundations with machine learning concepts, algorithms and interactive learning.

## Included

- Eight mathematics learning pathways:
  1. Algebra and functions
  2. Calculus
  3. Linear algebra
  4. Probability theory
  5. Statistics and data analysis
  6. Optimization theory
  7. Discrete mathematics and information theory
  8. Numerical methods
- Lesson panels with definitions, why/when explanations, topic outlines, mathematical expressions, practical workflows, Python snippets and applications.
- Algorithm explorer with 20 algorithms across supervised, unsupervised, ensemble, deep, graph and reinforcement learning.
- Interactive gradient-descent experiment with adjustable learning rate and starting point.
- Knowledge-check quiz, searchable glossary and browser-local lesson progress.
- Responsive navigation and mobile-friendly layouts.

## Run locally

This is a static website. You can open `public/index.html` directly in a browser, or run a local server from the project root:

```bash
python -m http.server 8000 -d public
```

Then open `http://localhost:8000`.

## Deploy to GitHub

1. Create a new GitHub repository.
2. Extract this ZIP file.
3. Upload the files and folders inside the extracted project (not the ZIP itself).
4. Commit the files to the repository.

## Deploy to Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import your GitHub repository.
3. Framework preset: **Other**.
4. Build command: leave blank.
5. Output directory: `public`.
6. Install command: leave blank.
7. Deploy.

The included `vercel.json` also configures the static output directory.

## Important notes

- The gradient-descent lab and other interface interactions run in the browser using JavaScript.
- Python examples in lesson pages are educational code snippets; this package does not execute Python in the browser.
- The algorithm library introduces each method and its mathematical connection. It is not a hosted model-training backend.
- Lesson completion is stored in the visitor's browser using localStorage. It is not an account-based or cross-device learning record.
- Google Fonts are loaded from Google Fonts when internet access is available; system fonts remain as fallback.
- Review and expand lesson depth, worked numerical examples and assessment questions as you continue developing the platform.
