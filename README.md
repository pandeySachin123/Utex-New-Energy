# UTEX New Energy – Plant & Process Dashboard

`index.html` is the dashboard; it opens the four existing tools. The four tool files are unchanged copies of the originals. All files sit together in this one folder (no sub-folders).

## Publish on GitHub Pages
1. Create a repository and upload the `docs` folder as it is.
2. Settings → Pages → Source: *Deploy from a branch* → branch `main`, folder `/docs` → Save.
3. Open `https://<your-username>.github.io/<repo-name>/`.

## Notes
- Use GitHub Pages (or `python3 -m http.server` inside this folder) rather than double-clicking `index.html`.
- The tools load three.js, GSAP, Tailwind and Google Fonts from CDNs, so an internet connection is needed.
- To add a tool, put its file next to `index.html` and add one line to the `APPS` list in `index.html`.
