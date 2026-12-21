# Portfolio Context

Quick reference for where everything lives and how to keep the site, CV, and project repositories in sync.

## Repositories

All local folders live under `~/Desktop/github/`:

| Local folder | GitHub repo | Visibility | Purpose |
|---|---|---|---|
| `my-portfolio` | `seanwhite674/seanwhite674.github.io` | public | Astro personal website & hosted PDFs (`https://seanwhite674.github.io/`) |
| `cv` | `seanwhite674/cv` | private | 1-page LaTeX CV (`cv.tex` + `Makefile`) |
| `MMSC_THESIS_Chemical_Safety` | `seanwhite674/Optimal-Chemical-Testing` | public | Oxford M.Sc. Dissertation |
| `DL_SpecialTopic` | `seanwhite674/Model-Merging` | public | Oxford M.Sc. Special Topic |
| `PINNs` | `seanwhite674/PINNs` | public | Oxford M.Sc. Case Study |
| `GPs-for-GR` | `seanwhite674/GPs-for-GR` | public | UCD B.Sc. Thesis |

## Website Structure (`my-portfolio`)

- `src/content/bio.md` — homepage / About page bio, research summary, Education snapshot, and sidebar avatar reference (`avatar.jpg`).
- `src/content/cv.md` — web `/cv` page timeline (experience, education, skills).
- `src/content/projects/` — markdown entries for each project page (`/projects/<slug>`).
- `src/content/teaching/` — teaching entries (`/teaching`).
- `src/config/pages.ts` — toggle sections (`publications`, `talks`, `blog`, etc.) on/off.
- `src/pages/cv/index.astro` — `/cv` page layout, Download PDF button, and multi-column Skills grid styling.
- `public/avatar.jpg` — sidebar profile photo (`480×480` square crop).
- `public/cv.pdf` — downloadable CV served at `/cv.pdf`.
- `public/docs/` — directly hosted PDFs served natively in-browser:
  - `optimal-chemical-testing-thesis.pdf`
  - `model-merging-report.pdf`
  - `pinns-failure-modes-report.pdf`
  - `gps-for-gr-thesis.pdf`
- `public/images/` — project hero images.

## Common Update Workflows

### Syncing the CV
1. Edit `../cv/cv.tex`.
2. Compile and copy the PDF into this site:
   ```bash
   cd ../cv && make sync && make clean
   ```
   *(Confirms `cv.pdf` is built and copied to `my-portfolio/public/cv.pdf`; verify it stays 1 page with `pdfinfo cv.pdf | grep Pages`.)*
3. Update `src/content/cv.md` if roles, education, funding, or skills changed.
4. Commit and push both `cv` and `my-portfolio`.

### Adding a Project or Hosted PDF
1. Copy the PDF into `public/docs/<name>.pdf` — it will open natively in-browser at `https://seanwhite674.github.io/docs/<name>.pdf`.
2. Add a hero image to `public/images/`.
3. Create `src/content/projects/<slug>.md` following an existing project file's frontmatter.
4. Link the hosted PDF URL from the project's GitHub `README.md` and from `../cv/cv.tex` (then run `make sync`).

### Turning On Publications / Talks / Blog
1. Set `isActive: true` for the section in `src/config/pages.ts`.
2. Add markdown files in `src/content/publications/`, `src/content/talks/`, or `src/content/posts/`.

### Preview, Build & Deploy
```bash
npm run dev    # local preview
npm run build  # verify static build before pushing
```
Pushing to `main` triggers GitHub Actions to deploy to GitHub Pages (~1 minute). If you overwrite an existing image filename (e.g. `public/avatar.jpg`), hard-refresh (`Cmd + Shift + R`) to clear browser cache.

## Conventions

- Keep `Thesis/` and `Paper/` folders untouched in the Oxford repos (Overleaf subtrees).
- Use honest labels: `thesis` / `report` for M.Sc. and B.Sc. write-ups; reserve `paper` / `preprint` for published or arXiv work.
- Refer to Oxford M.Sc. results as `Distinction`.
- Keep all public files strictly public-safe (no proprietary/client details or private data).
