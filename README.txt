TAQVION CRM - PWA files
1. Open taqvion-crm-builder.html, pick your FORBEAT CRM file, click convert. Rename the downloaded taqvion-crm.html to index.html.
2. Put index.html in this folder next to manifest.webmanifest, sw.js and the icons.
3. Upload the whole folder to HTTPS hosting (Vercel, Netlify, GitHub Pages, Cloudflare Pages).
4. Open the site on your phone/PC: use "Install app" / "Add to Home Screen".
Note: PWAs only install over HTTPS (or localhost), not from a file:// path.
Data is stored in each browser's localStorage, so it is per device.
