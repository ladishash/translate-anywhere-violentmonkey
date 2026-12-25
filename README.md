# Translate Anywhere (Violentmonkey)

This userscript translates selected text, pictures and whole web pages without you leaving the page.

## Install

1. Install [Violentmonkey](https://violentmonkey.github.io/) in your browser.
2. Open [translate-anywhere.user.js](https://raw.githubusercontent.com/ladishash/translate-anywhere-violentmonkey/main/translate-anywhere.user.js) and confirm the installation.

In Chrome-based browsers, Violentmonkey may first ask you to allow user scripts in its extension settings.

## Use

| Key | What it does |
|---|---|
| Alt+Q | Translates the selected text. You can also click the "Translate" button next to it |
| Alt+W | Translates the whole page, embedded frames included. Press it again to get the original back |
| Alt+S | Translates a picture: drag a box over it, or click it |
| Esc | Closes the translation |

The same actions are in the Violentmonkey menu. That's also where you pick the language to translate to (English by default), add your API keys, and turn the "Translate" button on or off.

### API keys

Selected text and whole pages work without a key, through Google Translate. With a key from [Groq](https://console.groq.com/keys) or [Google Gemini](https://aistudio.google.com/apikey), selected text is translated by an AI model, which handles slang and typos better. Pictures always need one of the two.

Set your key in the Violentmonkey menu. If you add both, Groq is used first and Gemini is the backup.

## Privacy

Nothing is sent until you ask for a translation. The text or picture then goes to whichever translator is used (Groq, Google Gemini or Google Translate). Whole pages always go to Google Translate, along with text in embedded frames and anything you scroll to while translation is on.

Your API keys are saved in Violentmonkey's storage, not in the script.

## Known limits

- If Google refuses requests for a while, the rest of the page stays untranslated until it accepts them again. The script keeps retrying by itself.
- Code blocks, text boxes and parts a site marks as "don't translate" are left alone.
- Frames without a web address of their own may stay untranslated.
- If a site copies text that's already translated, Alt+W can't turn that copy back, so you have to reload the page.

## License

[MIT](LICENSE)
