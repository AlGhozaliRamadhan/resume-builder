# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, opencode, Cursor, Copilot) working in this repository.

## What this repository is

A LaTeX resume workspace. There is no package manager, no test suite, and no build pipeline. The `.tex` source is the source of truth for the text; the PDF is a build artifact generated from it.

The repository publishes a template, not a filled-in CV. On the author's machine it may also contain private folders that are listed in `.gitignore` and must stay private.

## Layout

- `cv/resume-template.tex` - the ATS-friendly template (Jake Gutierrez / sb2nov lineage, MIT). Public.
- `cv/*.pdf` - compiled output. Never edit a PDF; edit the `.tex` and rebuild.
- `README.md` - how to build and use the template.
- `AGENTS.md` - this file.
- Private folders (`about_me/`, `my_information/`, `Certificate/`, `companies/`, `github/`, `resume/`) - local-only research, raw facts, and certificate scans. They are gitignored. Never copy their contents into tracked files, and never weaken `.gitignore`.

## Building

**Overleaf (reference build).** Upload the `.tex`, set the compiler to **pdfLaTeX**, compile, download the PDF.

**Local pdfLaTeX.**

```
pdflatex resume-template.tex
```

**XeTeX / tectonic.** The preamble carries guards:

```latex
\ifdefined\pdfglyphtounicode\else\def\pdfglyphtounicode#1#2{}\fi
\input{glyphtounicode}
...
\ifdefined\pdfgentounicode\pdfgentounicode=1\fi
```

These are no-ops under pdfLaTeX and keep the file buildable under XeTeX. Keep the guards: removing them breaks one of the two engines.

Run LaTeX twice if the layout shifts on the first pass. Delete `.aux` / `.log` files when done; they are gitignored.

## Verify the PDF

The PDF must stay ATS-parsable. After every build, extract the text and check it:

```python
import pymupdf
doc = pymupdf.open("resume-template.pdf")
print("".join(page.get_text() for page in doc))
```

The extraction should show real words, not `(cid:123)` placeholders. If it does not, something in the preamble was changed.

This tool reads images but not PDFs directly: render pages to PNG with `doc[i].get_pixmap(dpi=110).save("page.png")` and read the image.

## Editing rules

- **Never invent a fact.** Do not add employers, dates, degrees, metrics, awards, or skills the person has not confirmed. If a field is unknown, leave a clear placeholder or ask. A resume that fails verification is worse than a short one.
- Keep the content in **ASCII**. Smart quotes, en/em dashes, and other Unicode punctuation survive PDF but can garble ATS parsing.
- Escape LaTeX specials: `&` -> `\&`, `%` -> `\%`, plus `#`, `$`, `_`, `{`, `}`. Use `` `` `` and `''` for quotes, never Unicode curly quotes.
- Use the template's macros; do not hand-roll layout:
  - `\resumeItem{...}` - one bullet
  - `\resumeSubheading{Org}{Location}{Role}{Dates}` - four args
  - `\resumeSubSubheading{Role}{Dates}` - two args
  - `\resumeProjectHeading{Name | Stack}{Dates}` - two args
  - `\resumeSubItem{...}`, `\resumeSubHeadingListStart/End`, `\resumeItemListStart/End`
- Do not change `\documentclass[letterpaper,11pt]{article}`, the single-column layout, `\pdfgentounicode`, or `\input{glyphtounicode}`. They are load-bearing for ATS compatibility.
- Do not add a photo, date of birth, marital status, full street address, or a "References available on request" line. Modern ATS CVs do not use them.

## Layout traps

- `\resumeSubheading` places args **2 and 4** in a fixed right-hand column of a `tabular*`. Long text there silently runs off the page. Keep location and dates short; if a label cannot be shortened, use a flat `itemize` entry instead.
- A `\resumeItem` whose text nearly fills one line can emit a stray blank line, because the macro's `#1 \vspace{-2pt}` leaves a breakpoint at the end. Shorten that bullet.
- Moving a bullet between sections often changes pagination. Recheck page count after edits and re-extract the text.

## Typical workflow

1. Copy `cv/resume-template.tex` to `cv/<name>.tex`.
2. Ask for or collect the person's real details; leave unknown fields as placeholders.
3. Fill the sections; keep bullets to one line each and start with a verb.
4. Compile with pdfLaTeX (or Overleaf).
5. Extract the PDF text and confirm it is clean.
6. Report which facts are unconfirmed and what still needs a placeholder.

## Privacy

Personal data - phone numbers, home addresses, dates of birth, ID/certificate numbers, scans of identity documents - must never be committed. `.gitignore` is the enforced boundary. If a task requires publishing a filled CV, remove or confirm every personal field first and check `git status` before committing.
