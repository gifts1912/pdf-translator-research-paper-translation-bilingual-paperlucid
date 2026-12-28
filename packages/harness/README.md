# Research Paper & PDF Translator · PaperLucid (`dsh-pdf-translator-research-paper-translation-bilingual-paperlucid`)

Turn an English paper into a Chinese PDF with the layout, formulas, figures and tables in place, read both side by side, and have the method explained paragraph by paragraph.

To open it without a file, click “+” in the right sidebar and pick the **PaperLucid** card.

## How to use it

1. Open a PDF in DeepSeek Harness and click **Translate paper** above it, or ask in the chat to translate the paper.
2. Click **Translate**. The first use downloads the translation engine (about 270 MB, once).
3. Read side by side. Click a paragraph to mark it in both versions, copy it, or have it explained.
4. **Method** finds the method part and says in one sentence what each paragraph does. Terms and symbols come with the sentence and page of the paper that define them.
5. **Save bilingual PDF** or **Save Chinese PDF** puts the file next to the original.

You can import your own glossary (CSV, one `English,Chinese` pair per line).

## What it needs

- A Mac with Apple silicon, or 64-bit Windows 10 or 11, and about 1.5 GB of free disk space.
- DeepSeek signed in, or another model set up, in Harness. Usage counts towards your own account.
- Scanned PDFs without selectable text cannot be translated yet.
- References, authors and affiliations keep the original. Text inside figures does too, unless you choose to translate it.

## Price

The first 2 papers are free and complete; unfinished ones do not count. After that, one payment covers one year with no automatic renewal, for any number of papers.

## Privacy

The layout is parsed on your computer. The text goes to the model you are using. Papers and translations are stored in `~/.paperlucid`.

## The translation engine

Layout and translation run in a separate open-source program based on [BabelDOC](https://github.com/funstory-ai/BabelDOC), licensed under AGPL-3.0. Source code: <https://github.com/gifts1912/paperlucid-engine>. The plugin and the engine are two programs that only exchange files and JSON.
