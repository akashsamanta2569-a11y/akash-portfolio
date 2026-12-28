# Akash Samanta — Developer Portfolio

A lightweight, recruiter-focused portfolio built with HTML, CSS and JavaScript. It presents selected engineering projects, a downloadable résumé, and a documented browser-local MemoryVault prototype.

[Portfolio deployment](https://akash-portfolio-one-rho.vercel.app/) · [GitHub profile](https://github.com/akashsamanta2569-a11y) · [LinkedIn](https://www.linkedin.com/in/akash-samanta-a3331b371/)

## What this repository contains

- Portfolio homepage and project summaries.
- [Downloadable résumé](public/Akash_Samanta_Resume.pdf).
- [MemoryVault browser prototype](public/memoryvault/index.html), with local notes and versioned backup.
- [MemoryVault engineering case study](public/memoryvault/case-study.html) and [source documentation](public/memoryvault/README.md).
- Deployment configuration for Vercel and browser security headers.

The browser-local demonstration is distinct from the [original full-stack MemoryVault AI team project](https://github.com/akashsamanta2569-a11y/memoryvault-ai).

## Technology

HTML · CSS · JavaScript · Node.js · Vercel

The site has no package dependencies.

## Build and preview locally

```bash
git clone https://github.com/akashsamanta2569-a11y/akash-portfolio.git
cd akash-portfolio
npm run check
npm run build
python -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Open [http://127.0.0.1:4173/](http://127.0.0.1:4173/). Node.js and Python 3 are sufficient.

## Deployment

Vercel runs `npm run build` and serves `dist/`. The deployment configuration sets browser security headers and a content security policy for MemoryVault.

## Related work

- [Kolkata Real Estate AI](https://github.com/akashsamanta2569-a11y/kolkata-real-estate-ai)
- [CropDoc AI](https://github.com/akashsamanta2569-a11y/cropdoc-ai)
- [LandGuard AI](https://github.com/akashsamanta2569-a11y/SIH26017-LandGuard-AI)
- [Interactive 3D portfolio implementation](https://github.com/akashsamanta2569-a11y/akash-portfolio-2.0)
