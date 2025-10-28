# MPP Pandeglang Service Finder (mppai)

React + Vite + Tailwind project to explore and find services. Uses TypeScript and modern React 19.

## Stack
- React 19, React Router
- Vite 6
- Tailwind CSS 4
- TypeScript 5

## Requirements
- Node.js 20+
- npm

## Getting Started
```bash
npm ci
npm run dev
```
- Dev server: Vite

## Build
```bash
npm run build
```
- Preview build locally:
```bash
npm run preview
```

## Scripts
- dev: start dev server
- build: production build
- preview: preview production build

## Environment Variables
Create a `.env` file if needed (see `.gitignore` for env patterns). Do not commit secrets.

## CI
GitHub Actions builds on push/PR to `main` using Node 20 with npm cache.
