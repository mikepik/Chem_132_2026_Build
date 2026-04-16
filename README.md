# Chemistry 132 Lab Manual 2026

This repository contains the LaTeX source files and resources for the Fall 2026 Chemistry 132 (Accelerated General Chemistry Laboratory) Manual.

## Overview

The Chemistry 132 Lab Manual is a comprehensive guide for the one-semester accelerated general chemistry laboratory course. It includes lab procedures, pre-lab assignments, safety guidelines, and appendices for students and instructors.

## Directory Structure

```
├── 2026_132Master.tex          # Main master document
├── IntroPages132/              # Chemistry 132 specific introduction pages
├── IntroPagesShared/           # Shared introduction pages
├── IntroPagesTA/               # TA-specific introduction pages
├── LabNotebook/                # Lab notebook template and instructions
├── Experiments/
│   ├── netIonicEquations/
│   ├── Q1/                     # Qualitative Analysis Lab 1
│   ├── CrystalSynthesis/
│   ├── Q3/
│   ├── Q1-3/
│   ├── VinegarTitration/
│   ├── IonExchange/
│   ├── AtomicAbsorption/
│   ├── percentWater/
│   ├── KMnO4-colorimetric/
│   └── crystalViolet/
├── Appendices/
│   ├── Appendix_I/
│   ├── Appendix_II/
│   └── Appendix_III/
├── RoomLayout.pdf              # Lab room layout
└── periodicTable.pdf           # Periodic table reference
```

## Building the PDF

To compile the manual:

```bash
pdflatex -interaction=nonstopmode 2026_132Master.tex
pdflatex -interaction=nonstopmode 2026_132Master.tex  # Run twice for cross-references
```

Or use your preferred LaTeX IDE (TeXShop, TeXnicCenter, Overleaf, etc.)

### Requirements

- LaTeX distribution (MiKTeX, TeX Live, or MacTeX)
- The following LaTeX packages (typically included in standard distributions):
  - subfiles
  - xcolor
  - hyperref
  - mhchem
  - and others as specified in the preamble

## Features

- **Dynamic Date Generation**: Lab schedule dates are automatically calculated from a single start date
- **Multiple Manual Modes**: Support for Student, TA, and Instructor versions
- **Professional Formatting**: Two-sided printing support with fancy headers/footers
- **Cross-referencing**: Automatic table of contents and cross-reference management

## Customization

To adapt this manual for your course:

1. Edit the semester settings in `2026_132Master.tex`:
   - `\semesterYear{2026}`
   - `\semesterDate{Fall 2026}`
   - `\setdate{2026}{08}{25}` (first Tuesday of lab)

2. Toggle manual types:
   - Student Manual: Both toggles false
   - TA Manual: `\toggletrue{TAManual}`
   - Instructor Manual: `\toggletrue{InstructorManual}`

## License

[Add your license information here]

## Contact

For questions or contributions, please contact the Chemistry Department.

---

**Last Updated:** Fall 2026
