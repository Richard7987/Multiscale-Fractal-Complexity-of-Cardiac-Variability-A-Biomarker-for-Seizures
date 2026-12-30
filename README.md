# FractalApp

[![Tests](https://github.com/Richard7987/Multiscale-Fractal-Complexity-of-Cardiac-Variability-A-Biomarker-for-Seizures/actions/workflows/tests.yml/badge.svg)](https://github.com/Richard7987/Multiscale-Fractal-Complexity-of-Cardiac-Variability-A-Biomarker-for-Seizures/actions/workflows/tests.yml)
[![Release](https://img.shields.io/github/v/release/Richard7987/Multiscale-Fractal-Complexity-of-Cardiac-Variability-A-Biomarker-for-Seizures?sort=semver)](https://github.com/Richard7987/Multiscale-Fractal-Complexity-of-Cardiac-Variability-A-Biomarker-for-Seizures/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Fractal dimension of physiological time series (heart rate variability, gait) through the Chaos Game: each series is mapped onto a Sierpinski triangle (2D) and tetrahedron (3D), and the fractal dimension `D` is estimated by box-counting.

<p align="center">
  <img src="preview/fractal.gif" width="700" alt="Chaos Game construction of the Sierpinski triangle and tetrahedron from a control RR series">
</p>

## Download

Windows and Linux executables are attached to each [release](https://github.com/Richard7987/Multiscale-Fractal-Complexity-of-Cardiac-Variability-A-Biomarker-for-Seizures/releases/latest). No Python installation is needed.

The app analyses single recordings, whole folders (*Tools → Batch analysis*) and public gait datasets (*Tools → Convert dataset*), with example data included; *Help* explains each step. Windows may warn that the file is from an unknown publisher: choose *More info → Run anyway*.

## Run from source

Requires Python 3.9+ with Tkinter.

```bash
pip install -r requirements.txt
python src/interfaz2d3d.py
```

Open a series with **Browse**, then choose **Control**, **Patient** or **Random** under the triangle or tetrahedron. Example RR series are in `data/`.

Whole folders can also be analysed from the command line:

```bash
python src/fractal_batch.py data/controls data/epileptics -o results.csv
```

The [guide](docs/guide.md) covers the method, settings, statistics, input formats, batch options and tests.

## Credits

Original work by Alma Rocío Patiño-Chávez, Gael Aguirre-Cruz, Erik Leonardo Mateos-Salgado, Salvador Quiroz-González, Federico Menéndez-Conde Lara and Erika Elizabeth Rodríguez-Torres ([analisisenales](https://github.com/analisisenales/Multiscale-Fractal-Complexity-of-Cardiac-Variability-A-Biomarker-for-Seizures)). This fork is maintained separately. If you use it, please cite the article:

> Patiño-Chávez, A. R., Aguirre-Cruz, G., Mateos-Salgado, E. L., Quiroz-González, S., Menéndez-Conde, F., & Rodríguez-Torres, E. E. (2026). Fractal-HRV-analyzer: a multiscale software framework to analyze seizures via chaos game mapping. *Frontiers in Signal Processing*, 6, 1973149. https://doi.org/10.3389/frsip.2026.1973149

and the original software:

> analisisenales. (2026). *Multiscale-Fractal-Complexity-of-Cardiac-Variability-A-Biomarker-for-Seizures* (Version v1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24317321

MIT License.
