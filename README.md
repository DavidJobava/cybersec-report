# Cybersecurity Challenges in Web Development

## Description
A short technical report exploring key cybersecurity challenges in modern web development.
The report covers common web application vulnerabilities such as Cross-Site Scripting (XSS)
and SQL Injection, discusses mitigation strategies, and examines a real-world security
incident to illustrate the importance of secure coding practices.

## Compilation
This document was compiled using `pdflatex` and `bibtex` on a local TeX Live installation.

To compile:
```bash
pdflatex report.tex
bibtex report
pdflatex report.tex
pdflatex report.tex
```

Alternatively, use `latexmk`:
```bash
latexmk -pdf report.tex
```

## Repository Structure
- `report.tex` — Main LaTeX source file
- `references.bib` — BibTeX bibliography file
- `report.pdf` — Compiled PDF output
- `git-log.txt` — Exported Git log
