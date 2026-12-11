# FinePrint

**Upload any document. Know what it really says.**

FinePrint reads a document for you and gives back:

- **A brief**: what the document is, who it is between or for, and the one thing to know
- **Watch out for**: risks, hidden costs, penalties, one-sided terms and deadlines you could miss, ranked high, medium or low
- **Key points** and a table of **dates and numbers**
- **Ask the document**: ask questions in any language and get short answers that cite the exact passage they came from

Every point and answer carries a tag like `P4`. Click it and the passage lights up in yellow highlighter, so you can check the answer yourself.

**Try it live:** [Open FinePrint](https://claude.ai/artifact/RwbWTz9D9hkk7k3A4uCpe5)

On the shared link you can explore the sample brief, click citations, and upload and search your own documents. The AI features (new briefs, answers, photo reading, voice and read-aloud) are not available to visitors on a shared link, so the demo video shows them in action.

Built for the Claude Builder Project Challenge by R Shunmugam (Priya).

---

## Why

People sign rental agreements, job offers, insurance policies, loan papers and terms of service every day without reading them, because they are long and written in hard language. The important parts, like a deposit that is never returned, a penalty with no limit or an auto-renewal, are easy to miss. FinePrint finds those parts and shows you exactly where they are, in your own language. It works for any document, so it is useful in any country.

## What it accepts

| Input | How it is read |
|---|---|
| PDF | Text read in the browser with PDF.js |
| Scanned PDF (no text layer) | First 8 pages read by Claude from page images |
| Word (.docx) | Text read in the browser with Mammoth |
| Photo or screenshot (JPG, PNG, WebP, GIF) | Text read by Claude |
| Text, Markdown, HTML, CSV, RTF | Read directly |
| Pasted text | Read directly |

## How it works (RAG)

FinePrint uses retrieval-augmented generation (RAG), so answers come from the document and not from the model's general knowledge.

1. **Read**: the file is turned into plain text in the browser.
2. **Split**: the text is cut into numbered passages (`P1`, `P2`, …) of about 900 characters, keeping paragraphs together and remembering page numbers.
3. **Index**: a BM25 keyword index is built over the passages, in the browser. It handles any script, including Tamil and Hindi.
4. **Brief**: Claude reads the passages and returns a structured brief (summary, watch-outs, key points, dates and numbers, suggested questions), each item citing its passages. Long documents are briefed in parts and then merged.
5. **Answer**: for a question, the best-matching passages are found first. Claude also gets two tools, `search_document` and `read_passages`, so it can search again with different words (for example in the document's language when the question is in another one) before answering. It must cite a passage for every claim and say so when the document does not answer the question.
6. **Check**: each citation links back to its passage, which is highlighted on screen.

## Features

- Brief and answers in 14 languages, or in the document's own language
- Questions in any language, typed or spoken (voice input in Chrome, Edge and the Claude desktop app)
- Read aloud: a Listen button speaks the brief and each answer, in the chosen language
- Keyword search over the document that works even without AI
- Copy the brief as plain text to share
- A fictional sample lease preloaded, so you can see it working at once
- Works on phones: tapping a citation opens the passage at the bottom of the screen

## Cost and privacy

- **No API key, no server, no cost.** FinePrint runs as a Claude artifact and uses Claude through the page, on the viewer's own Claude account. The first use asks the viewer for permission.
- The document is read in the browser and sent only to Claude to make the brief and answers. FinePrint does not store documents anywhere.

## Limits

- The AI brief, answers and photo reading work only for the artifact owner in Claude. On a shared link, or when `index.html` is opened from this repo, FinePrint can still read, show and search documents.
- Voice input and read-aloud are available only to people in the artifact owner's Claude organization. Voice input also needs a Chromium browser (Chrome, Edge) or the Claude desktop app.
- One file at a time. Scanned PDFs are read up to 8 pages.
- Blurry photos and handwriting may be misread. Always check the cited passage.
- FinePrint explains what a document says. It is not legal, medical or financial advice.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: layout, styles and code in one file |
| `README.md` | This file |
| `CLAUDE.md` | Notes for Claude when working on this project |

## Run it

Open [FinePrint](https://claude.ai/artifact/RwbWTz9D9hkk7k3A4uCpe5) to try the sample. To look at the code or try the offline features, download `index.html` and open it in a browser.

## Built with

- [Claude](https://claude.ai): brief, answers and reading images, through the artifact `sample` capability
- [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174: reading PDFs
- [Mammoth](https://github.com/mwilliamson/mammoth.js) 1.6.0: reading Word files
- Fonts: Newsreader and Inter from Google Fonts
