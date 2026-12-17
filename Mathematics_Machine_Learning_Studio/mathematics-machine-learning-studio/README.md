# Mathematics & Machine Learning Studio

An independent, responsive learning website connecting mathematical foundations with machine learning concepts, interactive 2D and 3D visualizations, algorithms, and a practical machine-learning project.

**Created by:** Mantasha  
**Focus:** Mathematics, Data Science and Artificial Intelligence

## Website features

- Eight mathematics learning pathways: algebra and functions, calculus, linear algebra, probability, statistics, optimization, discrete mathematics and information theory, and numerical methods.
- Lesson panels covering definitions, intuition, mathematical expressions, when to use a concept, practical workflows, Python examples and applications.
- An algorithm explorer covering 20 methods across supervised, unsupervised, ensemble, deep learning, graph learning and reinforcement learning.
- An interactive gradient-descent experiment with adjustable learning rate and starting point.
- **2D function explorer:** quadratic, sine, cosine, linear and exponential curves, with adjustable parameters and interactive zoom/pan.
- **3D surface explorer:** paraboloid, saddle, wave and Gaussian surfaces, with interactive rotation and zoom.
- A knowledge-check quiz, searchable glossary and browser-local lesson progress.
- A featured FMCG Inventory Intelligence project section explaining demand forecasting, model evaluation, inventory optimization and the decision dashboard.
- Responsive layouts for mobile and desktop. No theme toggle is included.

## Featured project: FMCG Inventory Intelligence

The website links to the project repository:

https://github.com/BS-prime/Retail-Demand-Forecasting-and-Inventory-Optimization-System

The repository describes a retail demand forecasting and inventory optimization system. It documents a 76,000-record dataset, an XGBoost model with recorded evaluation metrics of R² = 0.9671, MAE = 5.5242 and MSE = 63.9249, time-aware validation, SHAP explainability, a FastAPI inference service and a Streamlit dashboard. Predicted demand is translated into inventory measures such as daily demand, Economic Order Quantity (EOQ), reorder point and safety stock. The dashboard supports single-scenario and batch CSV workflows, configurable logistics assumptions and CSV export.

The dashboard's documented local run command is:

```bash
streamlit run src/ui/main.py
```

A public live dashboard URL was not available when this website package was prepared. Add the live URL to the project section once it is provided; do not treat the GitHub repository or source-code link as a live dashboard.

## Run locally

This is a static website. Open `public/index.html` in a browser, or run a local server from the project root:

```bash
python -m http.server 8000 -d public
```

Then visit `http://localhost:8000`.

## Deploy to GitHub

1. Create a GitHub repository (or open the existing website repository).
2. Extract this ZIP file.
3. Upload the files and folders inside the extracted `mathematics-machine-learning-studio` folder to the repository root. Do not upload the ZIP itself.
4. Commit the changes.

## Deploy to Vercel

1. Sign in to Vercel and import the GitHub repository.
2. Select **Other** as the framework preset.
3. Leave the Build Command blank.
4. Set Output Directory to `public`.
5. Leave Install Command blank.
6. Deploy. If the project is already connected to Vercel, a new GitHub commit should trigger a redeployment automatically.

The included `vercel.json` configures the static output directory.

## Technical notes and limitations

- The website is a static front end; its learning interactions run in the browser using JavaScript.
- The 2D and 3D graph panels use Plotly.js from its public CDN. An internet connection is required for those plots to load.
- Python examples in lesson pages are educational snippets; this website does not execute Python in the browser.
- The algorithm library explains methods and their mathematical connections; it is not a hosted model-training backend.
- Lesson completion is stored in the visitor's browser using localStorage. It is not an account-based or cross-device learning record.
- Google Fonts and Plotly.js are loaded from external CDNs; fallback fonts and explanatory plot messages are provided.
- The FMCG project metrics are transcribed from the linked repository's README and should be understood in the context of that repository's reported evaluation.
