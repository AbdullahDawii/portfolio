# Portfolio — Abdullah Dawii

Personal portfolio site: **https://abdullahdawii.github.io/portfolio/**

Static HTML/CSS site, hosted on GitHub Pages, with a CI quality gate before every deploy.

## Pipeline

`.github/workflows/static.yml` runs on every push:

1. **Validate HTML** — `html-validate`
2. **Check links** — `lychee` (fails on broken links)
3. **Lighthouse** — `@lhci/cli`; accessibility and SEO must be ≥ 90 (`lighthouserc.json`)
4. **Deploy** (only `main`) — writes the Lighthouse scores and commit into the page footer, then publishes to GitHub Pages

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Contact

- LinkedIn: https://www.linkedin.com/in/abdullah-dawy-2159661b1/
- Email: thabetabdullah73@gmail.com
- CV: [Abdullah_Ahmed_DevOps_Engineer_CV.pdf](Abdullah_Ahmed_DevOps_Engineer_CV.pdf)
