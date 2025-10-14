# QCBH — Stellar Collapse Manuscript

A single-file LaTeX manuscript (book-style) for undergraduate-to-advanced coverage of stellar collapse and compact objects. The primary source is `booklet.tex`; bibliography is in `refs.bib`. The compiled output is `booklet.pdf`.

## Requirements
- TeX Live 2024+ (recommended: 2025)
- biber (for biblatex)
- Optional: latexmk (for one-command builds), makeglossaries/makeindex (if glossary/index are enabled)

## Quick Build
```bash
pdflatex -interaction=nonstopmode booklet.tex
biber booklet
pdflatex -interaction=nonstopmode booklet.tex
pdflatex -interaction=nonstopmode booklet.tex
```
This resolves cross-references and the bibliography.

## Continuous Build (optional)
```bash
latexmk -pdf -interaction=nonstopmode booklet.tex
```
Clean artifacts:
```bash
latexmk -C
```

## Project Structure
- `booklet.tex`: main manuscript (chapters, appendices, pedagogical boxes)
- `refs.bib`: BibLaTeX database
- `booklet.pdf`: compiled output (not tracked by default)

## Editing Conventions
- Cross-references: use `\label{...}` and `\cref{...}` (cleveref).
- Units: use siunitx, e.g. `\SI{1.4}{M_\odot}` or `\SI{10}{km}`.
- Common symbols/macros: `\Msun`, `\Rsun`, `\Lsun`, `\rhonuc`, `\kB`, `\hbarc`, `\ellP`, `\mP`, `\tP`.
- Pedagogy: use `GradBox` for graduate-depth notes; `ConceptCheck` for short checks.
- Bibliography: add entries to `refs.bib`, cite with `\cite{key}`, then rebuild (pdflatex → biber → pdflatex ×2).
- Figures: prefer vector (PDF/SVG→PDF) or high-quality PNG/WebP. Include with `\includegraphics[width=...]` and descriptive filenames.

## Troubleshooting
- “Empty bibliography” or missing citations: run `biber booklet`, then rerun `pdflatex` twice.
- “Undefined references”: rerun LaTeX (and biber if citation-related).
- Math-mode or brace errors: ensure inline math uses `$...$` and environments are closed.

## License
TBD. Please do not redistribute without permission.
