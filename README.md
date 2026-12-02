# Chinese-English Translator

Chinese–English translator that translates meaning in context, not word by word, in both directions. Shows pinyin under every Chinese character, character meanings, and a Saved / My Words page for words, phrases and sentences you explicitly save.

Translation by Google Translate, with MyMemory as fallback.

## How to use

Open `index.html` — no build step, no server needed. Or deploy the repo to Vercel (Framework Preset: Other, no build command, root `./`) or GitHub Pages (deploy from branch `main`, root folder, or via the included GitHub Actions workflow).

## Fonts

The handwritten Chinese font is LXGW WenKai Bold (derived from Klee One, extended with simplified characters such as 问 and 项). All 88 font subsets are embedded as base64 data URIs in `fonts/f01.css` … `fonts/f11.css`, so the exact handwriting works with no extra files. The older `app.js` and `fonts.css` files in this repo are no longer used by `index.html`.
