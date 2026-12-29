# fullzndlabs.com

The Full Znd Labs website: plain HTML and CSS, served by GitHub Pages. Pushing to `main` publishes it.

- `index.html`: fullzndlabs.com
- `paddockstudio/`: fullzndlabs.com/paddockstudio
- `paddockstudio/feedback/`: where the app and the site send feedback. Change `FORM` there to move it.

The download buttons look up the newest release of `fullzndlabs/paddockstudio`, so a release needs no
change here. Don't turn on Pages in that repo: it would take over `/paddockstudio`.

To preview: `python3 -m http.server 8000`, then open http://localhost:8000
