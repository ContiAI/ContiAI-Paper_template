# ContiAI Tech-Research Whitepaper Template

This directory contains a full LaTeX project optimised for pdfLaTeX while delivering a Nature-inspired academic tone for ContiAI research outputs.

## Contents

- `main.tex` – primary document demonstrating the template features.
- `contiai-tech.sty` – ContiAI-branded styling package (colors, typography, environments).
- `contiai-nature.bst` – compressed numeric bibliography style aligned with Nature formatting cues.
- `references.bib` – sample bibliography entries covering articles, conference papers, tech reports and internal documents.
- `figures/sample-system-diagram.png` – example figure asset illustrating a systems view.
- `sections/writing-instructions.tex` – reusable writing checklist and guidance blocks.
- `ContiAI-logo.png` – logo asset referenced in the page header.

## Build Instructions

```bash
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

XeLaTeX or LuaLaTeX remain compatible if you want system fonts, but the default setup targets pdfLaTeX for maximum portability.

## Customisation Tips

1. Update `\TechTitle` arguments in `main.tex` for document metadata.
2. Replace the example figure with team-provided artwork, keeping the path under `figures/`.
3. Extend `references.bib` with your project citations; run `bibtex` to refresh.
4. Adjust color palette or typography in `contiai-tech.sty` to match evolving brand guidance.
