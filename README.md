# BALSONS Store Manager Portal (with Google Sheets Dual Sync)

Standalone BALSONS-branded web portal for heavy machinery erection tools inventory, crew custody (issue/return), RFQ costing (INR), and HSE compliance gaps — wired for two-way (dual) sync with Google Sheets.

## 1. Host on GitHub Pages
1. Upload `index.html`, `.nojekyll`, and `README.md` to the root of your GitHub repository.
2. Go to **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**.

## 2. Wire Up Google Sheets Two-Way Sync (2 Minutes)
1. Open your Google Sheet: **BALSONS Store Manager — Master Tools Sync (Dec 2026)**.
2. Click **Extensions → Apps Script**, replace the default code with `google-apps-script/Code.gs` (also copyable inside the portal's **Sheet Sync** button), and click **Save**.
3. Click **Deploy → New deployment → Web app**:
   - **Execute as:** Me
   - **Who has access:** Anyone
4. Copy the generated Web App URL (`https://script.google.com/macros/s/.../exec`).
5. Open your portal, click **Sheet Sync** in the top bar, paste the URL, and click **Push Portal → Sheet** once to populate all 261 tools and 9 HSE gaps.
6. From then on, **Auto-Push** sends every portal edit to the Sheet, **onEdit** stamps timestamps on Sheet edits, and **Dual Sync / Auto-Pull** merges changes from both sides cleanly.
