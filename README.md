# Custom Character Tokenizer

A small, hand-written **character-level tokenizer** with an interactive web UI. Type text and see its token IDs update as you type, paste token IDs and get the text back, and browse the full 74-token vocabulary. Built with React 19 and Vite 7, with no tokenizer libraries: the whole tokenizer is one JavaScript class.

**Live demo:** [adityajollyy.github.io/Custom-Tokenizer](https://AdityaJollyy.github.io/Custom-Tokenizer/)

---

## Features

- **Text → tokens, live.** The token IDs, character count and token count update on every keystroke.
- **Tokens → text, live.** Enter comma-separated IDs (for example `0,55,26,33,33,36,1`) and the decoded text appears straight away.
- **BOS/EOS toggle.** Turn the `<BOS>` (0) and `<EOS>` (1) special tokens on or off for encoding.
- **Quick samples.** One-click sample texts (`Hello World!`, `AI Tokenizer`, `123 Test!`, `How are you?`) and example token lists to decode.
- **Copy buttons.** Copy the whole token list or the decoded text to the clipboard.
- **Vocabulary browser.** A second page that lists every token with:
  - search by character or ID
  - a filter by type (special, lowercase, uppercase, numbers, punctuation, space)
  - counts for each type and a colour legend
  - click any token to copy its ID

## How it works

```mermaid
flowchart LR
    A["Text<br/>Hello!"] -->|"encode()"| B["Look up each character<br/>in charToId"]
    B --> C["Skip characters not in<br/>the vocabulary"]
    C --> D["Wrap with BOS / EOS<br/>(optional)"]
    D --> E["[0, 55, 26, 33, 33, 36, 5, 1]"]
    E -->|"decode()"| F["Map IDs with idToChar,<br/>drop BOS / EOS and unknown IDs"]
    F --> G["Hello!"]
```

- **Encoding** goes through the text one character at a time and looks each one up in a fixed `charToId` map. Characters that are not in the vocabulary (accented letters, emoji, `@`, `#` and so on) are **skipped**, not replaced with an "unknown" token.
- **Decoding** maps each ID back with `idToChar`, removes `<BOS>`/`<EOS>`, and ignores IDs outside 0–73.
- There is no training step and no merging of characters into subwords (unlike BPE or WordPiece). One character is always one token, which makes it easy to see exactly what tokenization does.

## Vocabulary (74 tokens)

| IDs | Tokens |
| --- | --- |
| 0 | `<BOS>` (beginning of sequence) |
| 1 | `<EOS>` (end of sequence) |
| 2 | space |
| 3–11 | `.` `,` `!` `?` `:` `;` `-` `'` `"` |
| 12–21 | `0`–`9` |
| 22–47 | `a`–`z` |
| 48–73 | `A`–`Z` |

## Using the tokenizer in code

The class lives in `src/Tokenizer.jsx` and is the file's default export.

```javascript
import CustomTokenizer from './Tokenizer';

const tokenizer = new CustomTokenizer();

tokenizer.encode('Hello!');          // [0, 55, 26, 33, 33, 36, 5, 1]
tokenizer.encode('Hi!', false);      // [55, 30, 5]   (no BOS/EOS)
tokenizer.encode('café');            // [0, 24, 22, 27, 1]   ("é" is skipped)

tokenizer.decode([0, 55, 26, 33, 33, 36, 1]);  // "Hello"
tokenizer.getVocabSize();            // 74

tokenizer.getSupportedChars();       // every supported character except BOS/EOS, sorted
tokenizer.getTokenBreakdown('Hi 2'); // [{ char: 'H', id: 55, type: 'letter' }, ..., { char: '2', id: 14, type: 'number' }]

tokenizer.charToId;                  // character → ID map
tokenizer.idToChar;                  // ID → character map
```

## Tech stack

| Part | Tools |
| --- | --- |
| UI | React 19, plain CSS |
| Build and dev server | Vite 7 |
| Linting | ESLint 9 with the React Hooks and React Refresh plugins |
| Hosting | GitHub Pages via the `gh-pages` package |

## Project structure

```text
Custom-Tokenizer/
├── index.html              # HTML entry point
├── vite.config.js          # Vite config (base path /Custom-Tokenizer for GitHub Pages)
├── eslint.config.js
├── package.json            # Scripts, plus the GitHub Pages homepage URL
├── public/
│   └── react-icon.svg      # Favicon
└── src/
    ├── main.jsx            # Mounts <App />
    ├── App.jsx             # Main page: encode and decode panels
    ├── App.css             # Styles for both pages
    ├── Tokenizer.jsx       # CustomTokenizer class (the tokenizer itself)
    ├── Vocabulary.jsx      # Vocabulary browser page
    ├── App_new.jsx         # Earlier layout, not used by main.jsx
    ├── App_new.css         # Styles for App_new.jsx, not used
    └── assets/
        └── react.svg
```

## Getting started

You need Node.js and npm.

```bash
git clone https://github.com/AdityaJollyy/Custom-Tokenizer.git
cd Custom-Tokenizer
npm install
npm run dev
```

Vite serves the app under the GitHub Pages base path, so open **http://localhost:5173/Custom-Tokenizer/** (not just `localhost:5173`).

### Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Build to `dist/` |
| `npm run preview` | Serve the built `dist/` locally |
| `npm run lint` | Run ESLint |
| `npm run deploy` | Build, then publish `dist/` to the `gh-pages` branch |

### Deploying your own copy

`npm run deploy` publishes to GitHub Pages using the `homepage` in `package.json` and the `base` in `vite.config.js`. For a fork, change both to your own username and repo name first.

## Limitations

- Only the 72 characters in the table (plus BOS/EOS) are supported. Anything else is silently dropped, so `decode(encode(text))` can differ from `text`.
- There is no `<UNK>` (unknown) or `<PAD>` token.
- One character is one token, so token sequences are as long as the text. This is for learning and experimenting, not for training real language models.
