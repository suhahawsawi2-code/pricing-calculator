# حاسبة تسعير المشغولات اليدوية

حاسبة تسعير عربية (RTL) لصانعات ولصانعي حقائب اللؤلؤ، الكروشيه، والخرز. تحسب تكلفة الإنتاج، أجر اليد العاملة، رسوم المنصات، والسعر المقترح للتجزئة والجملة — مع مخطط دائري للتوزيع النسبي وتصدير للصورة.

Single-file build: everything (HTML + Tailwind via CDN + Chart.js + html2canvas) lives in **`index.html`**. No build step, no `node_modules`, no bundler required.

## Run locally

Just open the file in a browser:

```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it (recommended, avoids any `file://` quirks with fonts/CDNs):

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploy to GitHub Pages (static, no build)

1. Create a new repo (or use an existing one) and push this folder's contents to the `main` branch, with `index.html` at the **repository root** (or inside a `/docs` folder — see step 3).

   ```bash
   git init
   git add index.html README.md
   git commit -m "Add handmade bag pricing calculator"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)` (or `/docs` if you placed it there), then **Save**.
5. Wait 1–2 minutes. Your calculator will be live at:

   ```
   https://<your-username>.github.io/<your-repo>/
   ```

That's it — since there's no build step, GitHub Pages serves the static `index.html` directly.

## Optional: `gh-pages` script (if you later wrap this in a Vite/React project)

If you migrate this into a Vite-based React app instead of the static file, add to `package.json`:

```json
{
  "scripts": {
    "predeploy": "vite build",
    "deploy": "gh-pages -d dist"
  },
  "devDependencies": {
    "gh-pages": "^6.1.1"
  }
}
```

Then:

```bash
npm install --save-dev gh-pages
npm run deploy
```

And set **Settings → Pages → Source** to the `gh-pages` branch.

## Notes

- All calculations run client-side; nothing is sent to a server.
- The latest pricing inputs are saved automatically to the browser's `localStorage` (key: `bagPricingCalculator_v1`), scoped to the device/browser.
- "تصدير ملخص التسعير" renders the price-tag summary card to a downloadable PNG using `html2canvas`. The print button (🖨) offers a plain-CSS print/PDF fallback.
