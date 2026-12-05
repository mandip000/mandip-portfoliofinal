# Mandip Yadav — Portfolio

Static site: no build step. Everything is in `index.html`.

## Upload to GitHub (website only, no terminal)
1. Sign in at github.com and click **New repository**. Name it `mandip-portfolio-new` (or any name), set it to **Public**, and click **Create repository**.
2. On the new repo page click **uploading an existing file**.
3. Unzip this package, open the `mandip-portfolio` folder, select **everything inside it** (including the `assets` folder and the hidden `.nojekyll` file) and drag it into the browser. `index.html` must sit at the top level of the repo.
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, choose branch **main** and folder **/ (root)**, then **Save**.
6. Wait 1–2 minutes. Your site is live at `https://mandip000.github.io/<repo-name>/`.

## Upload with git (terminal)
```
cd mandip-portfolio
git init && git add . && git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/mandip000/mandip-portfolio-new.git
git push -u origin main
```
Then do step 5 above.

## Edit your info
Open `index.html`, find `const DATA=` near the bottom. Change email, phone, projects, stack, certificates and process there.

## Live demo links for projects
The site reads your public repos and matches them by name (aquarius, weather, emotion). A project’s LIVE DEMO opens the repo’s Website field or its GitHub Pages address. To set one manually, add `demo:"https://..."` to that project in `DATA`.

## Images
Project screenshots go in `assets/projects/` as `aquarius.jpg`, `weather.jpg`, `emotion.jpg`, `calculator.jpg`. Certificate PDFs are in `assets/certificates/`.

## Optional: Vercel
Import the repo at vercel.com/new. Framework: Other. No build command, output directory `.`.

## CV
Your CV is at `assets/cv/Mandip_Yadav_CV.pdf`. To update it, replace that file with the same name.

## Extra features
- Press 1–7 to jump between sections; Ctrl/Cmd + K opens search, which also switches the accent colour.
- On the live site the page is installable and works offline (`manifest.json`, `sw.js`).
