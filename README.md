# Minimal editor with new-notes counter

A single-page text editor. The top bar shows:

`New notes: 36 (24 here + 12 in Anki)`

- **here** = paragraphs in the text box (blocks separated by a blank line)
- **in Anki** = new notes matching `"deck:Japanese Youtube" is:new`, read live from Anki

Text is saved in your browser's localStorage (per device and per browser, never uploaded).

## Deploy on GitHub Pages

1. Create a repository and upload `index.html` (and this README) to the root of the `main` branch.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Your editor will be live at `https://<username>.github.io/<repository>/`.

## Connect Anki

The page talks to Anki on your own computer through the [AnkiConnect](https://ankiweb.net/shared/info/2055492159) add-on (code `2055492159`).

1. Install AnkiConnect and restart Anki.
2. Open **Tools → Add-ons → AnkiConnect → Config** and add your Pages origin (no path, no trailing slash):

   ```json
   "webCorsOriginList": [
     "http://localhost",
     "https://<username>.github.io"
   ]
   ```

3. Restart Anki and keep it open while you write.
4. If your browser asks for permission to access local devices or the local network, allow it.

If Anki is closed or not reachable, the counter shows `(24 here + Anki offline)` and the total is just the paragraph count.

Browser notes: Chrome, Edge and Firefox allow an HTTPS page to call `127.0.0.1`. Safari blocks it, so use another browser (or run the file locally) if you use Safari.

## Customize

At the top of the script in `index.html`:

```js
var ANKI_URL = "http://127.0.0.1:8765";
var ANKI_QUERY = '"deck:Japanese Youtube" is:new';
var ANKI_REFRESH_MS = 60000;
```

The count uses `findNotes` (notes). Switch to `findCards` in `refreshAnki()` to count cards instead.
