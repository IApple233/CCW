# CoCode-World Project Page

**Shared 3D Proxy Representation for Multi-Player World Models**

- **Project Page**: https://iapple233.github.io/CCW/
- **Paper (arXiv)**: https://arxiv.org/abs/2611.15602
- **Code**: https://github.com/IApple233/CoCode-World
- **Model Weights**: https://huggingface.co/iapple1/CoCode-World-Model
- **Dataset**: https://huggingface.co/datasets/iapple1/CoCode-World-Data

The page includes the full demonstration video, 33 short generalization examples, and 18 complete 60-second two-player sequences. Each example supports synchronized player views and interactive generated/3D-proxy comparisons.

## Local preview

Node.js 18 or later is required. There are no package dependencies to install.

```sh
npm run dev
```

Open http://localhost:4173. Use `npm run dev -- --port 8080` to choose another port. The local server supports byte-range requests for video seeking.

## Check and build

```sh
npm run check
npm run build
```

`dist/` contains the complete static website. All runtime asset paths are relative, so the site works under the `/CCW/` repository path. Selecting a case starts both player views together; the comparison slider reveals the 3D proxy over the generated view. The service worker caches 1 MiB video chunks (up to 160 chunks) and shares requests across both player views.

## Publishing

The GitHub Pages workflow validates (`npm run check`) and builds (`npm run build`) changes pushed to `main`. The repository root contains the complete static site, including `.nojekyll`.

## Structure

- `index.html`: publication title, links, cover, demo, short-gallery, and long-gallery sections.
- `assets/style.css`: responsive site theme and gallery layout.
- `assets/app.js`: on-demand playback for individual cases and synchronized generated/proxy comparison.
- `assets/gallery-layout.js`: paginates short galleries into complete three-column rows.
- `assets/gallery.json`: 51 curated examples, captions, and media paths.
- `service-worker.js`: on-demand video range caching.
- `assets/media-sizes.json`: byte lengths and content revisions used for range responses; regenerate with `node scripts/media-manifest.mjs` after changing video files.
- `MEDIA.md`: media encoding overview.
