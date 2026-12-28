# Software Ecosystem of the Woodworking Industry — Volumes I–III Training Hub

Ready-to-host static site for **GitHub Pages**. One landing page links the complete narrated courses for Volume I, Volume II, and Volume III.

Files in this folder:

- `index.html` — series hub
- `volume-1.html` — Volume I course
- `volume-2.html` — Volume II course
- `volume-3.html` — Volume III course
- `.nojekyll` — tells GitHub Pages to serve the files as they are
- `README.md` — these instructions

Each course file is under GitHub’s 25 MB web upload limit.

## Publish a new repository

1. Go to [github.com/new](https://github.com/new), enter a repository name (for example, `se-woodworking-training`), choose **Public** (or **Private** if your GitHub plan includes private Pages), and click **Create repository**.
2. Click **uploading an existing file**, drag and drop `index.html`, `volume-1.html`, `volume-2.html`, `volume-3.html`, `.nojekyll`, and `README.md` from this unzipped folder into the upload box, and click **Commit changes**.
3. Open **Settings** → **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **main** and **/ (root)**, and click **Save**.
4. Wait about a minute and refresh the Pages settings page. Your live link (`https://<your-username>.github.io/<repo-name>/`) appears at the top.

## Update an existing repository

1. Open the repository and click **Add file** → **Upload files**.
2. Drag in the same files: `index.html`, `volume-1.html`, `volume-2.html`, `volume-3.html`, `.nojekyll`, and `README.md`.
3. Click **Commit changes**. GitHub replaces the earlier copies, and the same Pages link stays live.

Learner progress and certificates save automatically in each learner’s browser.
