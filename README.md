# Mandip Yadav — Portfolio

A static website. There is no build step: open `index.html` or upload the files as they are.

## Upload to GitHub (website only)
1. Unzip this package. Open the `mandip-portfolio` folder and select **everything inside it** (including the `assets` folder and the hidden `.nojekyll` file).
2. On your repository page choose **Add file → Upload files**, drag everything in, and click **Commit changes**. `index.html` must sit at the top level of the repository, not inside a folder.
3. Go to **Settings → Pages**. Set Source to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. After 1–2 minutes your site is live at `https://mandip000.github.io/<repository-name>/`. Hard-refresh with Ctrl + Shift + R.

## Edit your information
Open `index.html` and find `const DATA=` and the `Object.assign(DATA,{projects:[` block. Change projects, links, stack and contact details there.

## Project live links
Each project has a `demo:"https://..."` value. Live demos are set for VisionGuard Enforcement and WeatherInsight.

## Images
Project images are in `assets/projects/` and `assets/img/`. Replace a file with one of the same name to update it. Your CV is `assets/cv/Mandip_Yadav_CV.pdf`.

## Shortcuts
Press 1–7 to jump between sections. Ctrl/Cmd + K opens search.
