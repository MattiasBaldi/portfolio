# Portfolio

My personal portfolio site, with a small CMS for managing project media.

**Live:** https://portfolio-64h.pages.dev/

## Features

- Project showcase with video and image marquees, animated with GSAP
- 3D elements built with React Three Fiber
- Admin panel (`/admin`) for uploading and managing images, protected by Cloudflare Access
- Media served from Cloudflare R2 with on-the-fly image transformations

## Tech

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, GSAP, React Three Fiber, Zustand, TanStack Query
- **Backend:** Cloudflare Pages Functions, D1 (SQLite), R2 object storage
- **Testing:** Vitest

## Development

```bash
npm install
npm run dev       # start the dev server
npm run build     # production build
npm run lint
```
