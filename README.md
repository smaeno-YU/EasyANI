# EasyANI
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/smaeno-YU/EasyANI/blob/main/EasyANI.ipynb)

A user-friendly, browser-based tool for average nucleotide identity (ANI) analysis and visualization.

No local installation. No command-line experience required.

## Overview

EasyANI is a Google Colab-based workflow designed to make genome-based comparative analysis accessible to researchers without command-line experience.

EasyANI uses pyANI-plus to perform all-vs-all ANI comparisons and automatically generates ANI matrices, heatmaps, and histograms.

No local software installation or programming experience is required.

## Features

- Free-to-use workflow on Google Colab
- No command-line operations required
- FastANI and ANIb analysis options
- All-vs-all genome comparisons
- FASTA and compressed file support
- ANI and query coverage matrices
- Customizable ANI heatmaps
- Customizable ANI distribution histograms
- PDF and PNG figure export
- Tab-separated numerical data
- Downloadable ZIP archive of analysis results

## How to use

1. Open EasyANI in Google Colab.
2. Run Cell 1 to set up the environment.
3. Run Cell 2 to upload genome FASTA files.
4. Select an ANI method and run Cell 3.
5. Adjust visualization settings and run Cell 4.
6. Run Cell 5 to download the results.

## ANI visualization

The ANI heatmap preserves the original directional ANI values.

For histogram visualization, the arithmetic mean of the two directional ANI values is calculated for each unique genome pair. Self-comparisons and pairs with missing directional values are excluded.

Original directional ANI values are retained in the output files.

## Input files

Supported file formats:

- `.fasta`
- `.fna`
- `.fa`
- `.fas`
- Gzip-compressed FASTA files
- ZIP archives containing genome FASTA files

## Output files

EasyANI provides:

- ANI matrix (%)
- Query coverage matrix (%)
- Pairwise ANI values
- ANI heatmap (PNG and PDF)
- ANI histogram (PNG and PDF)
- Histogram frequency table
- Analysis and visualization summaries
- Original pyANI-plus output files
- Software version information

## Computational resources

All computations are performed using Google Colab resources rather than the user's local computer.

Runtime depends on the number and size of genomes, the selected ANI method, and available computational resources.

## Development status

Version 0.1.0 — Initial release.

Both FastANI and ANIb workflows have been successfully tested on Google Colab. Performance benchmarking with larger genome datasets is ongoing.

The maximum number of genomes that can be analyzed depends on the selected ANI method, genome sizes, and available Google Colab computational resources.

## Acknowledgments

EasyANI provides a user-friendly interface built around existing bioinformatics software.

- pyANI-plus
- FastANI
- NCBI BLAST+
- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab

Users should cite the original publications for the software and ANI methods used in their analyses.

## License

EasyANI is released under the MIT License.

Third-party software is subject to its respective licenses.

## Citation

A manuscript describing EasyANI is currently in preparation. Citation information will be provided here once the manuscript becomes publicly available.

When using EasyANI, please also cite the original publications describing pyANI-plus and the selected ANI method (FastANI or ANIb).

