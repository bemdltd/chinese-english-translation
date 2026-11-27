# Chinese-English Translator

A clean, text-only Chinese–English translator that teaches as it translates.

- Meaning-based translation in both directions (English ⇄ 中文), with auto-detection
- Pinyin under every Chinese character — in the translation, in the character cards, and under Chinese as you type
- Learn Characters section: pinyin, meaning in that sentence, and other common meanings for each character
- Handwritten font toggle (Klee One / LXGW WenKai) for Chinese characters
- **Saved / My Words page**: save words, phrases, and sentences you want to remember, with translation, pinyin, and a character breakdown. Only items you explicitly save are kept; normal translation history is never saved.

Translation by Google Translate, with MyMemory as fallback.

## Use

Open `index.html` in a browser (or deploy the folder as a static site, e.g. on Vercel). No build step, no server, no API key.

## Note on fonts

The handwritten font is served from 88 local `assets/lxgw/*.woff2` subsets in the full deployment package. Those binary font files are **not included in this GitHub push** (the GitHub snapshot push used here only supports text files), so this copy falls back to Google Klee One for the handwritten style. Add the `assets/lxgw/` folder via a web upload or a regular git push to get the full offline handwritten font.
