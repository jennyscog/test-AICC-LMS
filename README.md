# AICC URL Test Video (SFW) – Oracle Learning Cloud

This repo contains **safe-for-work** AICC-compatible test content:
- `index.html` launches an HTML5 video and sends AICC HACP completion (`PutParam` + `ExitAU`) when the video ends.
- `aicc_url_test.mp4` is a 10-second silent test video.
- `course.crs`, `course.au`, `course.des`, `course.cst` are a **minimal AICC interchange file set** (1 AU).

## Option A — Use as an **AICC URL** in Oracle Learning Cloud (recommended for your use case)

1. **Publish to a public, HTTPS URL** (GitHub Pages is easiest; see below).
2. In Oracle Learning, add content as an **AICC URL** and paste the URL to `index.html`.

> Oracle Learning supports adding an **AICC URL** as content for self-paced learning. (See Oracle documentation.)

## Option B — Upload as a traditional AICC package (if your LMS supports AICC upload)

ZIP the entire folder contents and upload/import as AICC content in your LMS.
(Some LMS require the four AICC files to share the same base filename — here they're all `course.*`.)

---

## Hosting on GitHub Pages (public repo)

1. Create a new public GitHub repo, e.g. `aicc-url-test`.
2. Copy all files in this folder into the repo root and commit.
3. In GitHub: **Settings → Pages**
   - Source: `Deploy from a branch`
   - Branch: `main` (or `master`) and folder `/ (root)`
4. Wait for Pages to publish, then your URL will look like:
   `https://<org-or-user>.github.io/aicc-url-test/index.html`

### Notes / gotchas
- Oracle (and many LMSs) will append `aicc_sid` and `aicc_url` query parameters when launching.
- This page uses **hidden iframe form POSTs** for AICC HACP calls to avoid browser CORS restrictions.
- If your environment uses allowlists, you may need to whitelist the GitHub Pages domain.

## Files
- `index.html` – launcher + AICC tracking
- `aicc_url_test.mp4` – test video
- `course.crs/.au/.des/.cst` – minimal AICC interchange files (optional)
