# Non-Parametric Statistics site

Static site, no build step. Open `index.html` (or use VS Code Live Server). Files: `index.html` plus `js/` (calculator engines `calc-extra*.js`; case studies `cases2.js`, `cases.js`).

Contents: 19 chapters, 19 calculators (α selector, Load example, Copy results, Reset), 19 case studies, test hub linking each test's chapter/calculator/case/worked example/template, 19 reporting templates, test wizard and library. All example data are simulated.

Validation: engine outputs for the example datasets were compared with SciPy, statsmodels, lifelines, scikit-posthocs, pymannkendall and an independent numpy PERMANOVA. Every Python and R snippet in the case studies was executed (R 4.x with survival, vegan, coin, dunn.test) and its p-value or statistic compared with the on-page engine.

Deployment: see `.github/workflows/pages.yml` (GitHub Pages, push to `main`). Browser support: designed for current Chrome, Edge, Firefox and Safari on Android, iOS/iPadOS, Windows, macOS, Linux and ChromeOS. Internet Explorer and obsolete browsers are not supported. The site runs client-side; Google Fonts need internet access, and copy buttons include a manual-copy fallback.
