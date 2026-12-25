# Translate Anywhere (Violentmonkey)

Translate selected text, a picture or a whole web page without leaving it. This is a userscript, so it runs in your browser through Violentmonkey.

## Install

1. Get [Violentmonkey](https://violentmonkey.github.io/) for your browser.
2. Open [translate-anywhere.user.js](https://raw.githubusercontent.com/ladishash/translate-anywhere-violentmonkey/main/translate-anywhere.user.js) and confirm the installation.

If you use a Chrome-based browser, Violentmonkey may first ask you to allow user scripts in its extension settings.

## Use

| Key | What it does |
|---|---|
| Alt+Q | Translates the text you selected. Clicking the "Translate" button next to it does the same |
| Alt+W | Translates the whole page, including embedded frames. Press it again to go back to the original |
| Alt+S | Translates a picture. Drag a box over it or just click it |
| Esc | Closes the translation |

You can do all of this from the Violentmonkey menu too. The settings are also there: the language to translate to (English by default), your API keys, and a switch for the "Translate" button.

### API keys

You don't need a key for selected text or whole pages, because those work through Google Translate. If you add a key from [Groq](https://console.groq.com/keys) or [Google Gemini](https://aistudio.google.com/apikey), an AI model translates your selected text instead, and it's better with slang and typos. For pictures you always need one of the two.

Add the key in the Violentmonkey menu. If you have both, the script tries Groq first and falls back to Gemini.

## Privacy

Nothing leaves your browser until you ask for a translation. When you do, the text or picture goes to whichever translator is used: Groq, Google Gemini or Google Translate. Whole pages always go to Google Translate. That includes text in embedded frames and whatever you scroll to while translation is on.

Your API keys are kept in Violentmonkey's storage, not in the script itself.

## Known limits

- Google sometimes refuses requests for a while. The rest of the page then stays untranslated, but the script keeps trying and picks up where it left off.
- It skips code blocks, text boxes and anything a site marks as "don't translate".
- Frames that don't have a web address of their own may stay untranslated.
- If a site makes a copy of text that's already translated, Alt+W can't turn that copy back. Reload the page to fix it.

## License

[MIT](LICENSE)
