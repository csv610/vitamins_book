# Vitamins and Minerals

**A practical guide to nutrients, food, and health**

This repository contains the source for a LaTeX book about vitamins, minerals, food, and health. It is designed as a general educational reference, with material on nutrient requirements, deficiency and excess, supplements, interactions, life stages, food planning, and evidence appraisal.

## Reader note

This book is for general education. It does not diagnose or treat medical conditions and is not a substitute for individualized advice from a qualified health professional. Nutrient needs depend on factors such as age, pregnancy, medical conditions, medicines, diet, and laboratory findings. A recommended dietary allowance is a population reference value, not a personal prescription. The book's references include authoritative resources; consult their current editions for up-to-date guidance.

## Contents

The book is organized into chapters covering:

1. Nutrient foundations
2. Fat-soluble vitamins
3. Water-soluble vitamins
4. Major minerals
5. Trace minerals
6. Life-stage nutrition
7. Deficiency and excess
8. Supplements and interactions
9. Food planning
10. Common health questions
11. Safety and recommendations
12. Synthesis and metabolism
13. History and modern perspectives
14. Reference tables and examination review
15. Selected references and further reading
16. Glossary and abbreviations

Each chapter is written to stand on its own, with its own scope, definitions, safety context, and references. Recommendations are educational and should be checked against current local guidance.

## Build the PDF

You need a LaTeX distribution with the standard packages used by the source. TeX Live and MacTeX are common options. From the repository root, run:

```sh
pdflatex vitamins.tex
pdflatex vitamins.tex
```

The second pass updates cross-references and the table of contents. The generated book is `vitamins.pdf`. If you use `latexmk`, you can build it with:

```sh
latexmk -pdf vitamins.tex
```

## Repository layout

```text
vitamins.tex                        Main document and chapter order
chapters/                           Chapter and reference source files
```

Build artifacts such as the PDF, auxiliary files, logs, and generated output are not intended as source files; the repository's `.gitignore` excludes common LaTeX artifacts and the `output/` directory.

## Contributing

Edit the relevant file in `chapters/` and keep citations and safety context with health-related claims. The main document includes chapters in `vitamins.tex`, so update that file when adding or reordering a chapter. Before sharing a change, build the PDF and check the rendered pages for layout issues.
