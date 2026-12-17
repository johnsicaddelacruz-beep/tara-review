# Sir JC LEPT Suite • Option A: Batch Topic Files

Complete GitHub Pages website with student reviewer, Drills Maker, separate Admin Workspace, and **batch topic publishing**. Light/dark theme is retained.

## Deploy

1. Extract the project ZIP and upload its contents to your GitHub repository root on `main`.
2. In **Settings > Pages**, choose **GitHub Actions**.
3. The `.github/workflows/deploy.yml` workflow deploys the site. Remove any older duplicate Pages workflow such as `main.yml` if it also deploys the site.

## Batch topic publishing

1. Open `admin.html` and click **Load published topics**. This reads the existing topic index and all topic files, and also imports any older questions from `data/topics.json`.
2. Click **Upload TSV or topic JSON files** and select several files at once.
3. For each TSV, check the detected topic name and choose its category. Topic JSON packages from Drills Maker contain their own category/name.
4. Click **Add all to working library**. Existing topics remain, unless you explicitly confirm replacement of matching topics.
5. Click **Download complete topic ZIP**. This creates a ZIP with `data/topic-index.json` and separate `data/topics/<category>/<topic>.json` files.
6. **Extract** that ZIP on your computer. Upload the extracted **data/** folder contents to your GitHub repository, preserving folder paths. Commit to `main`.
7. After deployment, students can choose those topics on the homepage.

**Do not upload the batch ZIP as a single file to GitHub**. GitHub Pages does not unpack it. Upload its extracted contents. GitHub Pages cannot accept direct database writes, so a GitHub commit is still required.

### File structure

```text
index.html                      Student reviewer
admin.html                      Batch topic manager
admin-dashboard.html            Personal question bank
drills-maker.html               Full PPTX/PDF/PNG/video maker
assets/batch-admin.js           Batch import, merge, ZIP export
assets/student.js               Loads separate topic files
assets/core.js                  TSV parsing and common utilities
data/topic-catalog.json         38 topic names
data/topic-index.json           Published topic index
data/topics/<category>/<topic>.json  Individual published question banks
data/topics.json                Legacy database (kept for migration)
.github/workflows/deploy.yml    GitHub Pages workflow
```

## Limitations

- The topic manager is a public static page, **not authenticated**. Only GitHub repository write access controls publishing.
- The batch ZIP export uses JSZip loaded from a CDN, requiring internet access.
- Question banks start empty until published. No sample questions are invented in the public topic database.
- For migration, legacy `topics.json` is read and merged, but the new published files are independent. You do not need to edit `topics.json` again.
- Student progress stays in browser localStorage. The Drills Maker also uses external export libraries and MP4 encoding is not instantaneous.
