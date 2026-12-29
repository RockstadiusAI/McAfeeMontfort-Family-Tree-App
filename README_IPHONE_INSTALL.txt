McAfee & Montfort Family Tree — iPhone Web App (PWA) Setup
==========================================================

Your family tree data inside index.html is AES-256-GCM encrypted with your
access password, so it is safe to host on a static web host.

Fastest Setup (2 minutes, free, no Mac or coding needed):
1. Unzip this folder on your computer.
2. Go to https://app.netlify.com/drop (or Cloudflare Pages / GitHub Pages)
   and drag-and-drop the unzipped folder to get your private HTTPS link.
3. Open that link in Safari on your iPhone, tap the Share button
   (square with an up-arrow), and tap "Add to Home Screen".

That's it! It launches full-screen from your Home Screen with its custom
heritage tree icon and works offline once opened.

Updating later:
Whenever a new HTML tree version is generated, replace index.html in your
hosted folder and re-upload — your iPhone app will pick up the update
automatically the next time you open it online.
