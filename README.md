# Belle Meade Investor Relations Portal

A self-contained single-file web application serving as an LP (Limited Partner) investor relations portal for Belle Meade properties.

## File Structure

```
belle-meade-crm-export/
├── index.html          # The entire application — all HTML, CSS, and JavaScript in one file (216KB)
└── docs/               # Supporting documents referenced by the portal (112MB total)
    ├── BM0010-Apex-Assets-signed.pdf
    ├── BM0011-Abraham-Levy-signed.pdf
    ├── BM0013-Belle-Dev-signed.pdf
    ├── BM0014-Rubzta-LLC-signed.pdf
    ├── BM0015-RBI-Mortgages-signed.pdf
    ├── BM0016-Cappco-Ventures-signed.pdf
    ├── BM0017-123-IT-Services-signed.pdf
    ├── BM0022-Brainlust-signed.pdf
    ├── Belle-Meade-GP-LLC-OA-signed.pdf
    ├── Lauderdale-OA-signed.pdf
    ├── architecture/   # Architectural drawings (A-000 through A-302 PDFs)
    ├── landscape/      # Landscape plans
    └── lauderdale/     # Lauderdale property operating agreements and amendments
```

## How to Run Locally

Because this app references files in the `docs/` folder, you need a local web server (not just opening index.html directly in a browser, which may block local file access).

**Option 1 — Python (no install required on macOS):**
```bash
cd belle-meade-crm-export
python3 -m http.server 8080
```
Then open http://localhost:8080 in your browser.

**Option 2 — Node.js (if installed):**
```bash
npx serve belle-meade-crm-export
```

**Option 3 — VS Code Live Server:**
Open the folder in VS Code and click "Go Live" in the bottom status bar (requires the Live Server extension).

## How to Deploy to Netlify

### Option A — Drag and Drop (fastest)
1. Go to https://app.netlify.com
2. Log in and click **"Add new site" → "Deploy manually"**
3. Drag the entire `belle-meade-crm-export/` folder onto the deploy area
4. Netlify will publish it instantly and give you a URL

### Option B — Netlify CLI
```bash
npm install -g netlify-cli
netlify deploy --dir=belle-meade-crm-export --prod
```

### Option C — GitHub + Netlify (for ongoing updates)
1. Push this folder to a GitHub repo
2. In Netlify: **"Add new site" → "Import an existing project"**
3. Connect your GitHub repo — no build command needed, publish directory is `/` (root)

## Notes

- The app is entirely self-contained in `index.html` — no build step, no dependencies, no `package.json`
- The `docs/` folder contains LP operating agreements and property documents; keep these private
- Currently deployed at: https://belle-meade-crm.netlify.app/
- Git remote: https://github.com/noelpoler/belle-meade-crm.git
