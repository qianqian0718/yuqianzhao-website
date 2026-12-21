# Yuqian Zhao — Personal Academic Website (`yuqianzhao.com`)

Pure static HTML + CSS website with self-hosted fonts (`Merriweather` & `Lato`) and zero external dependencies — fast and reliable both globally and in Mainland China.

## Quick Customization Checklist

1. **Add your portrait photo**: Save your headshot as `assets/img/photo.jpg` (recommended aspect ratio 4:5, e.g. 800x1000px). It will automatically replace the placeholder.
2. **Add your CV PDF**: Save your PDF resume as `assets/files/Yuqian_Zhao_CV.pdf` so the "Download PDF" button on `cv.html` works immediately.
3. **Add paper PDFs / links**: When a working paper draft or slides are ready, drop the PDF into `assets/files/` and uncomment the `.paper-actions` block in `index.html` and `research.html`.
4. **Pick your favorite muted pink**: Open `index.html` locally in your browser and use the bottom-right preview switcher (`干枯玫瑰粉` / `烟熏豆沙粉` / `暖裸豆沙粉`). Once you choose, tell me (or copy the chosen preset into `:root` in `assets/css/style.css`). The preview switcher automatically hides itself once deployed to `yuqianzhao.com`.

## Deploying to Netlify (Recommended for China + Global Access)

1. Create a GitHub repository (can be **Private**) and upload everything inside this `yuqianzhao-website/` folder.
2. Sign in to [Netlify](https://app.netlify.com/) with GitHub → **Add new site** → **Import an existing project** → select your repository → **Deploy**.
3. In Netlify **Domain management** → **Add a domain** → enter `yuqianzhao.com`, then add the DNS records at your domain registrar (Cloudflare Registrar or Porkbun).
