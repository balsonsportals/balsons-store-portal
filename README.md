# BALSONS Store Manager Portal

Standalone web portal for managing BALSONS heavy machinery erection tools, inventory, crew custody (issue/return), RFQ costing (INR), and HSE compliance gaps.

## Live Hosting (GitHub Pages)
1. Upload `index.html`, `README.md`, and `.nojekyll` to the root of a GitHub repository.
2. Open **Settings → Pages** in your repository.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Your portal will be live within 1–2 minutes at `https://<your-username>.github.io/<repo-name>/`.

## Data Persistence & Backup
- Edits, crew loans, and unit prices are saved automatically in your browser's `localStorage`.
- To move or share updated store records across devices, use **Backup JSON** and **Import JSON** on the Dashboard tab.
