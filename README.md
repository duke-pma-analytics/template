# [Project Title]

> **One-sentence summary of what this project does.**

*Duke-PMA Analytics — [duke-pma-analytics](https://github.com/duke-pma-analytics)*

---

## Overview

<!-- Describe the goal of this project in 2-3 sentences. What question does it answer? What approach does it take? -->

## Tasks

<!-- Which prediction tasks from pma-shared does this project address? Delete rows that don't apply. -->

| Task | Description | Status |
|------|-------------|--------|
| Next-Quartile Prediction | Predict p-factor quartile at T+1 | ☐ |
| Conversion | Predict Q1–Q3 → Q4 transition | ☐ |
| Persistence | Predict Q4 → Q4 persistence | ☐ |
| Agnostic | Predict Q4 at T+1 regardless of current quartile | ☐ |

## Results

<!-- Report results using the standard comparison table. Update as you go. -->

| Scenario | Your Model | Hill Questionnaire | Hill CBCL |
|----------|------------|--------------------|-----------|
| Conversion | — | 0.75 ± 0.01 | 0.84 ± 0.01 |
| Persistence | — | 0.69 ± 0.02 | 0.78 ± 0.01 |
| Agnostic | — | 0.80 ± 0.01 | 0.89 ± 0.01 |

## Setup

### Requirements

<!-- List what's needed to run this project. Examples below — adapt to your stack. -->

- Python 3.10+
- Access to ABCD Study data on the RCC cluster

### Installation

```bash
git clone https://github.com/duke-pma-analytics/[your-repo].git
cd [your-repo]

# Create environment (conda example — use whatever works for you)
conda env create -f environment.yml
conda activate [env-name]

# If using a Python package
pip install -e .
```

### Data

<!-- Where does the data live? How does someone access it? -->

Data is stored on the RCC cluster at:
```
/data/posnersinghcollab/abcd/
```

## Usage

<!-- How does someone run your code? Include the main command(s). -->

```bash
# Example
python -m [package_name]
```

## Project Structure

<!-- Update this tree to match your actual layout. Delete what you don't use. -->

```
.
├── README.md
├── src/               # Source code
├── scripts/           # Shell scripts, SLURM jobs
├── notebooks/         # Exploratory analysis (numbered: 01_, 02_, ...)
├── configs/           # Configuration files
├── docs/              # Notes, figures, write-ups
└── tests/             # Tests
```

## Team

<!-- Who is working on this? -->

| Name | Role | Contact |
|------|------|---------|
| | | |

## Citation

```bibtex
@article{hill2025prediction,
  title={Prediction of mental health risk in adolescents},
  author={Hill, Elliot D and Kashyap, Pratik and Raffanello, Elizabeth and
          Wang, Yun and Moffitt, Terrie E and Caspi, Avshalom and
          Engelhard, Matthew and Posner, Jonathan},
  journal={Nature Medicine},
  year={2025},
  doi={10.1038/s41591-025-03560-7}
}
```
