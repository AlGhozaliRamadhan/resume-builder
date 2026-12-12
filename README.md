# resume-builder

A small LaTeX resume workspace you can hand to another person: an ATS-friendly resume template plus an AI-agent playbook that keeps generated CVs honest.

## What is inside

| Path | What it is |
|---|---|
| `cv/resume-template.tex` | ATS-friendly single-column resume template, based on Jake Gutierrez's resume (MIT). |
| `AGENTS.md` | Instructions for AI coding agents: build commands, layout traps, ATS rules, anti-fabrication rules. |
| `LICENSE` | MIT license for the template. |
| `.gitignore` | Keeps private material (scans, fact files, filled CVs) out of the repository. |

## Quick start

**Overleaf (easiest).** Create a project, upload `cv/resume-template.tex`, set the compiler to **pdfLaTeX**, compile, download the PDF.

**Local pdfLaTeX.**

```bash
cd cv
pdflatex resume-template.tex
```

**XeTeX or tectonic (offline alternative).**

```bash
cd cv
tectonic -X compile resume-template.tex
```

The preamble has small guards so the same file builds under both pdfLaTeX and XeTeX. Keep them.

## Using it with an AI agent

`AGENTS.md` is written for agents such as Claude Code, Codex, opencode, or Cursor. Point the agent at the repository and ask it to fill the template. The file tells it to:

- never invent employment dates, degrees, metrics, or awards;
- keep the document ASCII and ATS-parsable;
- preserve the Unicode preamble;
- avoid layout traps that push text off the page;
- check the extracted PDF text after every build.

If you use a different agent, the same rules apply; the file is plain Markdown on purpose.

## Publishing your own CV

The template is a starting point, not a finished document. When your CV is ready:

1. Save it as `cv/your-name.tex`.
2. Confirm every claim is true and every date matches your records.
3. Compile and check the PDF text extraction.
4. Only then add the CV to git.

`cv/*.private.*`, `*.private.md`, and the private research folders are ignored by `.gitignore`. Keep that file intact; it is the boundary between the published template and personal material.

## Credits

Template by [Jake Gutierrez](https://github.com/jakegut/resume), based on [sb2nov/resume](https://github.com/sb2nov/resume). Distributed under the MIT license; see `LICENSE`.

## License

MIT. See `LICENSE`.
