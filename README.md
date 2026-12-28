# Priya Sharma – Portfolio

My personal portfolio: a single-page React site with my experience, skills, projects, education and contact details.

**Live:** https://portfolio-lovat-delta-91.vercel.app/

## Tech stack

- React 19 and Vite 8
- Tailwind CSS 4, through the `@tailwindcss/vite` plugin
- Framer Motion for scroll and entrance animations
- Lucide React for icons
- ESLint

## Running locally

You need Node.js 20.19+ or 22.12+.

```bash
git clone https://github.com/Priya-2005-Sharma/portfolio.git
cd portfolio
npm install
npm run dev
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

There are no environment variables and no automated tests.

## Project structure

```
src/
  App.jsx              Page layout; sections are lazy-loaded behind skeletons
  components/
    hero/              Landing section
    layout/            Navbar and footer
    sections/          About, Skills, Projects, Experience, Education, ...
    ui/                Shared pieces: headings, skeletons, class strings
  data/portfolioData.js  Projects, education, achievements and contact links
  hooks/               Initial loading state
  utils/motion.js      Shared Framer Motion variants
public/                Images, resume PDF and other static files
```

## Updating content

Most text lives in `src/data/portfolioData.js`. To add a project, add an entry to `projects`; `image` and `liveUrl` are optional, and the card leaves out the "Live Demo" button when there is no `liveUrl`. Some section-specific text, such as job dates, is defined at the top of its component in `src/components/sections/`.
