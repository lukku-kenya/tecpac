TECPAC WEBSITE (PWA) - NETLIFY DEPLOY
=====================================
1. Go to https://app.netlify.com/drop and drag this whole folder (or the zip) onto the page.
2. In Netlify: Site configuration > Domain management > Add a domain > tecpac.co.ke.
3. Point your domain at Netlify (see Netlify's domain panel for the current values):
   - Easiest: change tecpac.co.ke nameservers at your registrar to the Netlify DNS ones it shows you.
   - Or keep your DNS and add an A record for tecpac.co.ke and a CNAME for www pointing to your-site.netlify.app.
4. Wait for "HTTPS" to turn on (Netlify issues the certificate automatically). A PWA only installs over HTTPS.
5. Open https://tecpac.co.ke on a phone. Android Chrome shows an Install bar. iPhone: Share > Add to Home Screen.

FILES
  index.html              the whole site (8 pages, switched with #home, #mesh, #omnimedic, #tools, #solutions, #pricing, #about, #contact; tools deep-link as #tool-topology, #tool-sync, #tool-triage, #tool-power, #tool-telemetry, #tool-keys, #tool-packet, #tool-pilot)
  manifest.webmanifest    app name, icons, colours and home-screen shortcuts
  sw.js                   service worker: offline copy of the site
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon.png
  bg.mp4, poster.jpg, laptop.webp, radio.webp, field.webp, og.jpg
  _headers, robots.txt    caching and crawler settings

TO EDIT
  Contact details: in index.html search for  var CONTACT=  and fill in email, phone, whatsapp.
  Prices: search for  var TOOLS=  and  var SUITE= .
  Every time you change index.html and re-deploy, visitors get the new version the next time they are online.
  To force a full refresh of cached files, change VERSION in sw.js (for example tecpac-v2).
