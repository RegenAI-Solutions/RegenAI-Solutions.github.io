# RegenAI Solutions (RAS) Website

Official website and DayCent API Portal for **RegenAI Solutions (RAS)**.

**Live:** https://regenaisolutions.com

## Structure

```text
/
├── src/                  # Main React + Vite + Tailwind website (EN / VI)
├── public/               # Static assets, CNAME (regenaisolutions.com), interactive maps
│   └── app/              # Pre-built DayCent API Portal bundle (served at /app/)
├── portal/               # DayCent API Portal React + TypeScript source
└── .github/workflows/    # GitHub Actions CI/CD deploying dist/ to landing_page
```

## Development

### Main Website
```bash
npm install
npm run dev
npm run build
```

### DayCent API Portal (`/app/`)
```bash
cd portal
npm install
npm run build   # outputs to ../public/app/
```

## Deployment

Pushing to `main` triggers GitHub Actions to build `dist/` and publish to the `landing_page` branch served by GitHub Pages at `https://regenaisolutions.com`.

## Key URLs

- Website (EN): https://regenaisolutions.com/#/en
- Website (VI): https://regenaisolutions.com/#/vn
- API Portal: https://regenaisolutions.com/app/
