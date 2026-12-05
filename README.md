# Unity Game Developer Portfolio

A simple dark portfolio starter for GitHub Pages. It includes:
- About section
- Small game-icon cards linking to separate game pages
- Dedicated playable-page placeholders for Unity WebGL builds
- Company/work experience section
- Contact links

## 1. Personalize the portfolio
Open `index.html` and replace:
- `YOUR NAME` / `Your Name`
- Intro and skills
- GitHub and LinkedIn URLs
- Game names, descriptions and icon images
- Company names, roles, dates, project links
- Contact email

Replace the sample SVG icons in `assets/games/` with your own square game icons (PNG or JPG). Update the image paths in `index.html`.

## 2. Add a Unity WebGL build
In Unity:
1. Switch the platform to **WebGL**.
2. Build the game.
3. In the exported build folder, locate the generated `Build` and `TemplateData` folders and the generated loader JavaScript file.
4. Copy the build output into the matching game folder, for example `games/game-one/`.

The exact exported filenames depend on your Unity version and build name. Open the generated Unity WebGL `index.html`, then copy its Unity loader script and initialization code into `games/game-one/index.html`. Keep the relative paths correct. The current game pages are placeholders, not running builds.

Repeat for `games/game-two/`. Each card already links to its own page.

## 3. Test locally
You should serve the folder through a local web server rather than opening HTML files directly. For example, with Python installed:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## 4. Publish with GitHub Pages
1. Create a GitHub repository, for example `my-game-portfolio`.
2. Upload the contents of this folder to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages URL to become available.

## Important notes about Unity WebGL on GitHub Pages
- GitHub Pages is static hosting; it can serve WebGL files but does not run Unity builds for you.
- Unity WebGL builds can be large. Check GitHub's current repository/file limits before committing large builds. For larger games, host the WebGL build on suitable static hosting/CDN and link/embed it from your portfolio.
- Configure Unity compression and server response headers appropriately. If you use Brotli or Gzip compression, make sure the host serves the correct `Content-Encoding` and MIME types. If this is difficult on GitHub Pages, test an uncompressed build or use a host that supports Unity's compression settings.
- WebGL support and performance vary by browser/device. Mobile browser play may need touch controls and careful optimization.
