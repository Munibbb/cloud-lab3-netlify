# cloud-lab3-netlify (Netlify demo)

## Files included
- `index.html` — main page (open in browser to preview)
- `style.css` — small stylesheet
- `README.md` — this file with step-by-step instructions

---

## Option A — (easiest) Upload via GitHub website (no Git installed)
1. Go to https://github.com and sign in (or create an account).
2. Click the **+** (top-right) → **New repository**.
   - Repository name: `cloud-lab3-netlify` (or any name)
   - Public repository (so Netlify can access it easily)
   - Click **Create repository**.
3. On the repo page, click **Add file → Upload files**.
4. Drag & drop the files from this folder (`index.html`, `style.css`, `README.md`) and click **Commit changes**.
5. Your files are now in GitHub. Proceed to Netlify steps below.

---

## Option B — Using Git (recommended if comfortable)
Open a terminal (PowerShell on Windows, Terminal on Mac/Linux) and run these commands inside the folder you unzipped:

```bash
# Move into the project folder
cd path/to/cloud-lab3-netlify

# Initialize Git and push to GitHub (replace <your-repo-url>)
git init
git add .
git commit -m "Initial commit - Lab 03 Netlify demo"
git branch -M main
git remote add origin https://github.com/<your-username>/cloud-lab3-netlify.git
git push -u origin main
```

> If you prefer using SSH, replace the HTTPS remote with your SSH remote URL.

---

## Deploy to Netlify (step-by-step)
1. Go to https://app.netlify.com and log in (use GitHub for easier linking).
2. On the Netlify dashboard click **Add new site → Import from Git**.
3. Choose **GitHub** and authorize Netlify (allow access to your new repo).
4. Select the repository `cloud-lab3-netlify`.
5. Build settings:
   - **Build command:** (leave empty)
   - **Publish directory:** (leave empty for simple static site) or enter `/` or `.`
6. Click **Deploy site**. Wait a minute — Netlify will show **Published** when done.
7. Click **Site settings → Change site name** to set a custom name like `munib-lab3` (optional).
8. Open the public URL (e.g. `https://munib-lab3.netlify.app`) and take a screenshot.

---

## Screenshots you need for your lab report
Take and save these screenshots (suggested file names):
1. `odoo_dashboard.png` — Odoo dashboard showing Sales & Inventory (Task 1 proof)
2. `odoo_products.png` — Products list in Odoo
3. `odoo_receipt.png` — Inbound receipt validated
4. `odoo_delivery.png` — Delivery order validated
5. `sales_order.png` — Confirmed sales order
6. `netlify_dashboard.png` — Netlify dashboard showing "Published"
7. `live_site.png` — Browser open with your live site (index.html)

Tips: Use `PrtSc` (Windows) or `Cmd+Shift+4` (Mac) to capture. Put all screenshots into a folder called `screenshots` and include them in your report document.

---

## Troubleshooting
- **Site shows 404 or blank:**
  - Ensure an `index.html` exists in the repository root.
  - Confirm Netlify is connected to the correct repository branch (main).
- **Build fails:**
  - For a simple static site, you should not need a build command. Make sure the publish directory is correct.
- **Netlify can't access repo:**
  - Check GitHub permissions when authorizing Netlify. Grant access to the repo or make the repo public.

---

If you want, I can also generate a Word (.docx) lab-report template with placeholders so you only need to paste screenshots and fill your name/student ID.

Good luck! — follow the README and paste screenshots into your report.
