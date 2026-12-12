# Akash Samanta — Portfolio

Static portfolio with project documentation, a text-based résumé, and the MemoryVault browser prototype.

## Run locally

```sh
npm run check
npm run build
python -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Open `http://127.0.0.1:4173/`. Node.js and Python 3 are sufficient. The site has no package dependencies.

## Review the project

- [MemoryVault source, architecture, and setup](public/memoryvault/README.md)
- [MemoryVault case study](public/memoryvault/case-study.html)
- [CropDoc AI team repository](https://github.com/akashsamanta2569-a11y/cropdoc-ai)
- [Akash Samanta résumé](public/Akash_Samanta_Resume.pdf)

Vercel runs `npm run build` and serves `dist/`. The deployment configuration defines browser security headers for the static pages and a content security policy for MemoryVault.
