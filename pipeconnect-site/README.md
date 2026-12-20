# PipeConnect

Wholesale pipe ordering portal: one wholesaler (admin) and up to 6 vendors.
Pure HTML, CSS and JavaScript. No build step, no dependencies.

## Deploy on GitHub Pages
1. Create a repository and upload **everything in this folder** (keep the folder structure; `index.html` must be at the repository root). Include the hidden files `.nojekyll` and `.github/`.
2. Repository **Settings > Pages > Build and deployment > Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save.
   (Or choose **GitHub Actions** as the source to use the included workflow.)
3. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`.

All file paths are relative, so it works under a repository sub-path.

## Run locally
    python3 -m http.server 8000     # open http://localhost:8000
(Open it over http, not by double-clicking the file: the login uses the browser's crypto API.)

## Demo logins
admin / admin123, vendor1 / pipe@101, vendor2 / pipe@102, vendor3 / pipe@103 (face still pending).
Change the admin password in `js/config.js`. Reset demo data: run `localDB.reset()` in the browser console.
Hide the demo logins on the login screen: set `DEMO_HINT=false` in `js/config.js`.

## Structure
    index.html            page shell
    404.html              not-found page
    manifest.webmanifest  install-as-app settings
    .nojekyll             tells GitHub Pages to serve files as they are
    css/style.css         all styling (light and dark mode)
    js/config.js          admin ID and password hash
    js/db.js              browser database (localStorage)
    js/seed.js            demo data, loaded on first visit
    js/app.js             the application
    assets/img/           logo, favicons, app icons
    .github/workflows/    optional Pages deploy workflow

## Important limits
- Data is stored in each visitor's own browser (localStorage). Admin and vendors on different devices do not see each other's data. This is a working prototype and demo, not a shared multi-user system.
- Logins, passwords and selfies are checked in the browser, so this is not secure for real business data. Anyone can view the source.
- "Face verification" is a selfie the admin reviews by eye. Payments are UPI references the admin confirms.
- For real use, replace `js/db.js` with a hosted backend (Supabase or AWS) and move login and roles to the server. See the `pipeconnect/` project for the database and security design.
