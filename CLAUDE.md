# CLAUDE.md

Guidance for Claude when working on FinePrint.

## Project

FinePrint is a single-page document assistant published as a Claude artifact. A user uploads a document and gets a brief (summary, watch-outs, key points, dates and numbers) plus Q&A, with every claim citing a numbered passage. It is an entry for the Claude Builder Project Challenge, which is worldwide, so keep it general-purpose and not tied to one country.

The owner is a beginner. Explain changes in plain words and guide setup steps one at a time.

## Hard rules

- **Free to run.** No API keys, no servers, no paid services. AI comes only from the artifact runtime: `await window.claude.use("sample")`.
- **One file.** Everything lives in `index.html` (HTML, CSS, JS). External scripts only from cdnjs.cloudflare.com or unpkg.com, pinned to exact versions, loaded on demand.
- **The page must work without AI.** If `claude.use("sample")` resolves to `null` or is refused, the page still reads, shows and searches documents and says that written answers need Claude.
- **Answers come only from the document** and cite passages as `[P#]`. When the document does not answer a question, say so. Never give legal, medical or financial advice.
- **Treat document text and Claude's output as text, never markup.** Use `textContent` or the `esc()` helper before building HTML.

## Artifact capabilities (declared on the artifact)

- `sample` with `images: true`: brief, answers, reading photos and scanned PDFs
- `dictation`: voice input for the question box and the document search

A new capability must be declared on the artifact before code that uses it is published.

## Code map (inside the main `<script>` in index.html)

| Part | What it does |
|---|---|
| `SAMPLE_P`, `SAMPLE_B`, `SAMPLE_QA` | Fictional sample lease, its pre-written brief and one Q&A, shown on first load |
| `tok`, `buildIndex`, `search` | BM25 keyword index over passages; Unicode-aware (`\p{L}\p{M}\p{N}`) so Indic scripts work |
| `chunk(pages)` | Splits text into passages of about 900 characters, keeping page numbers |
| `loadLib`, `readPdf`, `transcribe`, `loadFile` | File reading: PDF.js, Mammoth for .docx, Claude for images and scanned PDFs |
| `openDoc` | Builds passages and the index, resets state, then calls `makeBrief` |
| `briefPrompt`, `askJSON`, `cleanBrief`, `makeBrief` | Builds the brief; documents over 90,000 characters are briefed in parts, then merged |
| `ask` | Q&A with tools `search_document` and `read_passages`; streams the answer with `onText` |
| `md`, `renderBrief`, `renderQA`, `renderDoc` | Rendering; `md` turns `[P#]` into citation buttons |
| `showPassage` | Highlights a cited passage (bottom sheet on screens 900px wide or less) |
| Voice input block | `dictation` capability wired to the two mic buttons |

The language menu is saved in `localStorage` under the key `docbrief-lang`. Keep that key so saved choices still load.

## Brief JSON shape

```json
{
  "title": "", "doc_type": "", "summary": "",
  "watch_outs": [{"level": "high|medium|low", "point": "", "why": "", "refs": ["P3"]}],
  "key_points": [{"point": "", "refs": ["P1"]}],
  "dates_numbers": [{"label": "", "value": "", "refs": ["P2"]}],
  "suggested_questions": [""]
}
```

`cleanBrief` drops refs that do not match a real passage id. Keep that check.

## Design

A printed page someone has already read for you: yellow highlighter (`--hl`) for key points and active citations, red pen (`--red`) for warnings, blue (`--blue`) for citation tags. Newsreader for titles, Inter for text. Light and dark themes both come from `light-dark()` tokens in `:root`. The layout must work from 360px wide up, beside the chat at about 700px, and full screen.

## Checking a change

1. Extract the main script and run `node --check` on it.
2. Load the sample, click a citation, ask a suggested question.
3. Upload a text PDF, a .docx and a photo.
4. Ask a question the document cannot answer and confirm it says so.
