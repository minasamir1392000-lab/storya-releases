STORYA PHONE APP (PWA)
1) Upload this whole "web" folder to a static host. Easiest: https://app.netlify.com/drop (drag the folder), or Cloudflare Pages.
2) Open the link on the phone.
   iPhone (Safari): Share > Add to Home Screen.   Android (Chrome): menu > Install app.
3) Same login as the desktop app. Admin first, then employees, then clients (clients only see their own page).
When a new version comes: run "node build-web.js" and upload the folder again.
