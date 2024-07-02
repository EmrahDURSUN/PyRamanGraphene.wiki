# PyRamanGraphene

## Overview

PyRamanGraphene is a Python package designed for analyzing Raman spectra data, specifically tailored for graphene materials. This repository provides tools to read, normalize, fit peaks, and visualize Raman spectra, focusing on the D, G, and 2D peaks typical in graphene characterization.

## Features

- **Data Handling**: Efficiently read and parse Raman spectra data.
- **Normalization**: Normalize spectra based on the G-peak intensity.
- **Peak Fitting**: Fit 2D peaks using Pseudo-Voigt and Lorentzian models.
- **Visualization**: Plot average raw spectra alongside fitted spectra for comparison.
- **Baseline Correction**: Implements baseline correction methods inspired by techniques from [Data Science for Raman Spectroscopy - A Practical Example](https://github.com/nicocopez/Data-Science-for-Raman-spectroscopy-a-practical-example/blob/main/Workshop%20ML%20with%20Python%20-%20DS%20for%20Raman%20spectroscopy%20-%20An%20example%20by%20NCL.ipynb).
- **Protocol**: Follows fitting protocols as described in [International interlaboratory comparison of Raman spectroscopic analysis of CVD-grown graphene](https://doi.org/10.1088/2053-1583/ac6cf3) for consistent and reproducible analysis.

## Installation

To install PyRamanGraphene, clone the repository from GitHub:

```bash
git clone https://github.com/EmrahDURSUN/PyRamanGraphene.git
```bash
## Usage
### 1. Import Libraries

Ensure necessary libraries are imported:

```markdown
import os
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from lmfit.models import LorentzianModel, PseudoVoigtModel