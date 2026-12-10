# SeqToolkit

**A lightweight, notebook-based toolkit for routine DNA and RNA sequence analysis.**

SeqToolkit provides a reproducible Google Colab/Jupyter workflow for inspecting nucleotide sequences in FASTA format. It combines sequence parsing and validation, basic sequence statistics, reverse-complement generation, DNA translation, codon usage analysis, interactive visualisation, and CSV export.

[![Notebook](https://img.shields.io/badge/Notebook-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](SeqToolkit_Colab_Interactive.ipynb)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Analysis](https://img.shields.io/badge/Analysis-DNA%20%7C%20RNA-168B83)](#features)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

SeqToolkit is designed as an accessible starting point for sequence-level exploratory analysis. The main deliverable is a self-contained notebook that can be opened in Google Colab without cloning or installing a Python package.

### Workflow

1. **FASTA input:** upload a FASTA file or use the included example sequences.
2. **Parsing and validation:** parse multi-record FASTA text, standardise sequence case and whitespace, and validate nucleotide symbols.
3. **Sequence statistics:** calculate sequence length, nucleotide counts, nucleotide frequencies, and GC percentage.
4. **Reverse complement:** generate the complementary sequence in reverse orientation.
5. **DNA translation:** translate DNA sequences in reading frames 0, 1, and 2 using the standard genetic code.
6. **Codon usage:** calculate codon counts and frequencies for a selected reading frame.
7. **Interactive visualisation:** explore nucleotide composition, local GC profiles, codon usage, and translated amino-acid composition using Matplotlib and interactive controls.
8. **Export:** save sequence-level metrics as a CSV file.

## Features

| Feature | Description |
|---|---|
| Multi-record FASTA parser | Reads multiple FASTA records from a text input or uploaded file |
| Sequence validation | Checks DNA/RNA alphabet consistency and reports unsupported symbols |
| Sequence statistics | Reports length, nucleotide counts, nucleotide frequencies, and GC percentage |
| Reverse complement | Generates reverse complements for DNA and RNA |
| DNA translation | Translates DNA in all three forward reading frames |
| Codon usage | Counts complete codons and calculates their relative frequencies |
| Interactive dashboard | Displays four linked Matplotlib visualisations with selectable record, reading frame, and GC window |
| CSV export | Exports sequence-level statistics for downstream analysis |

## Getting started

### Option 1: Run in Google Colab

1. Download `SeqToolkit_Colab_Interactive.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the notebook.
4. Run the cells from top to bottom.
5. When prompted, upload a FASTA file, or use the example FASTA records provided in the input cell.
6. Navigate to the interactive dashboard and select the sequence and analysis parameters.

Google Colab is the recommended environment because the notebook enables its custom widget manager for interactive controls.

### Option 2: Run locally

Use Python 3.10 or later. Create and activate a virtual environment, then install the notebook dependencies:

```bash
python -m venv .venv

# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Open `SeqToolkit_Colab_Interactive.ipynb` and execute the cells in order. The notebook includes a fallback for environments outside Google Colab. Interactive widget rendering may require enabling the Jupyter widget extension in the local environment.

## Input format

The input should be a standard FASTA file containing one or more records. For example:

```fasta
>sequence_1 Example DNA sequence
ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG
>sequence_2 Example RNA sequence
AUGGCCAUUGUAAUGGGCCGCUGAAAGGGUGCCCGAUAG
```

The parser expects a header line beginning with `>` followed by one or more lines of sequence data.

## Output

The notebook displays parsed record metadata, sequence statistics, nucleotide frequencies, reverse complements, translated sequences, and codon usage tables. The export step writes:

```text
seqtoolkit_sequence_metrics.csv
```

The CSV contains one row per input sequence, including sequence-level counts, GC percentage, and nucleotide frequency columns.

## Interactive dashboard

The dashboard contains four panels:

- **Nucleotide composition:** percentage of each nucleotide symbol.
- **Local GC profile:** GC percentage in consecutive windows along the sequence, with `N` excluded from each window's GC denominator.
- **Codon usage:** the most frequent complete codons in the selected DNA reading frame.
- **Translation composition:** amino-acid frequencies for the selected DNA reading frame. `*` represents a stop codon.

Changing the selected FASTA record, reading frame, or GC window size updates the plots.

## Methods and interpretation

### GC percentage

GC percentage is calculated as:

\[
GC\% = \frac{G+C}{A+C+G+T}\times 100
\]

For RNA, uracil (`U`) is used in place of thymine (`T`). Ambiguous `N` symbols are excluded from the denominator. The reported sequence length includes `N`.

### Translation

DNA translation uses the standard genetic code and the selected forward reading frame. Incomplete trailing codons are ignored. Codons containing unsupported ambiguity are represented as `X` by the translation function. This implementation does not perform start-codon detection, open-reading-frame selection, or reverse-strand translation.

### Codon usage

Codon counts include complete triplets from the selected reading frame. The current implementation reports observed codons in the input sequence. It does not perform codon adaptation index calculations or compare codon usage against a reference organism.

## Scope and limitations

- The accepted DNA alphabet is `A`, `C`, `G`, `T`, and `N`.
- The accepted RNA alphabet is `A`, `C`, `G`, `U`, and `N`.
- Full IUPAC ambiguity-code support is not implemented.
- A sequence containing both `T` and `U` is rejected.
- DNA translation uses the standard genetic code and forward frames only.
- The notebook is intended for routine exploratory analysis and teaching. It is not a replacement for specialised genome-analysis, annotation, or RNA-seq pipelines.
- Interpret sequence composition and codon usage in the context of sequence origin, length, coding status, and organism.

## Repository contents

```text
SeqToolkit/
├── .github/
│   └── workflows/
│       └── notebook-check.yml
├── examples/
│   └── example.fasta
├── SeqToolkit_Colab_Interactive.ipynb
├── CITATION.cff
├── LICENSE
├── README.md
├── requirements.txt
└── .gitignore
```

## Reproducibility

The notebook contains the analysis functions and visualisation code used in the workflow. The example FASTA file is provided for testing and demonstration. Run all notebook cells in order to reproduce the analysis.

## Citation

If you use or adapt SeqToolkit in research, teaching, or other work, please cite the repository. Citation metadata are provided in [`CITATION.cff`](CITATION.cff). Update the repository URL if you publish the project under a different name or account.

## Author

**Adhish Mazumder**

- GitHub: [@AdhishMazumder](https://github.com/AdhishMazumder)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=gkdwT58AAAAJ&hl=en)
- ResearchGate: [Profile](https://www.researchgate.net/profile/Adhish-Mazumder-2)

## License

This project is distributed under the MIT License. See [`LICENSE`](LICENSE).
